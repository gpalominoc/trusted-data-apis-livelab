# Can the catalog change without breaking the agent?

## Introduction

Fulfillment knows to pack Acme’s third chair. Now the supplier is preparing a Spanish-language storefront. The catalog team wants to list the same chair as “Silla de oficina” for Spanish-speaking buyers.

`PRODUCTS` stores one name per product. Overwriting “Office Chair” would change what the English storefront and existing order readers see. The catalog needs to store both names for the same product ID. The purchasing agent still expects the English name at `items[0].productName` on order 23781.

Estimated Time: 15 minutes

### Objectives

- Add and backfill a translation table.
- Remap the existing `productName` field to the English translation.
- Run the same agent query before and after the migration to verify the JSON field paths and values.
- Confirm that the agent now gets the name from the translation row.
- Test that the evolved view still accepts item edits and rejects a shipped-order edit.

## Task 1: Record what the agent sees today

1. Run the agent’s order query in Database Actions before changing the catalog. It reads the product name, quantity, agreed unit price, and total from the JSON document. Keep the result for comparison in Task 3.

    ```sql
    <copy>
    SELECT JSON_VALUE(data, '$.items[0].productName') AS product_name,
           JSON_VALUE(data, '$.items[0].quantity' RETURNING NUMBER) AS quantity,
           JSON_VALUE(data, '$.items[0].unitPrice' RETURNING NUMBER) AS unit_price,
           JSON_VALUE(data, '$.total' RETURNING NUMBER) AS total
    FROM purchase_order_dv d
    WHERE d.data."_id".number() = 23781;
    </copy>
    ```

    **Result**

    | PRODUCT_NAME | QUANTITY | UNIT_PRICE | TOTAL |
    | --- | --- | --- | --- |
    | Office Chair | 3 | 150 | 450 |

    Customer service still gets names from `PRODUCTS.PRODUCT_NAME`. Move the agent’s lookup first so support can keep using its existing view during the rollout.

## Task 2: Move the agent's product-name lookup

1. Create a translation table keyed by product ID and language code. Copy the existing names into English rows, then add the Spanish name for the chair. Query the chair to see both names under the same product ID.

    ```sql
    <copy>
    CREATE TABLE product_translations (
      product_id    VARCHAR2(30) REFERENCES products (product_id),
      language_code VARCHAR2(5),
      product_name  VARCHAR2(100) NOT NULL,
      PRIMARY KEY (product_id, language_code)
    );

    INSERT INTO product_translations (product_id, language_code, product_name)
    SELECT product_id, 'en', product_name FROM products;

    INSERT INTO product_translations (product_id, language_code, product_name)
    VALUES ('OFFICE-CHAIR', 'es', 'Silla de oficina');

    SELECT product_id, language_code, product_name
    FROM product_translations
    WHERE product_id = 'OFFICE-CHAIR'
    ORDER BY language_code;
    </copy>
    ```

    **Result**

    ```text
    Table PRODUCT_TRANSLATIONS created.
    3 rows inserted.
    1 row inserted.
    ```

    | PRODUCT_ID | LANGUAGE_CODE | PRODUCT_NAME |
    | --- | --- | --- |
    | OFFICE-CHAIR | en | Office Chair |
    | OFFICE-CHAIR | es | Silla de oficina |

2. Replace the agent view. The product ID still comes from `PRODUCTS`. The name now comes from the English row in `PRODUCT_TRANSLATIONS`. Follow the two nested `UNNEST` clauses to see how both values land in the same item.

    ```sql
    <copy>
    CREATE OR REPLACE JSON RELATIONAL DUALITY VIEW purchase_order_dv AS
    SELECT JSON {
      '_id' : o.order_id,
      'status' : o.status,
      'createdAt' : o.created_at,
      'items' : [
        SELECT JSON {
          '_id' : l.order_line_id,
          'quantity' : l.quantity WITH UPDATE,
          'unitPrice' : l.unit_price,
          'lineTotal' : GENERATED USING (l.quantity * l.unit_price) HIDDEN,
          UNNEST (
            SELECT JSON {
              'productId' : p.product_id,
              UNNEST (
                SELECT JSON {
                  'productName' : t.product_name,
                  'translationProductId' : t.product_id HIDDEN,
                  'translationLanguage' : t.language_code HIDDEN
                }
                FROM product_translations t
                WHERE t.product_id = p.product_id
                  AND t.language_code = 'en' WITH CHECK OPTION
              )
            }
            FROM products p
            WHERE p.product_id = l.product_id
          )
        }
        FROM order_lines l WITH INSERT DELETE
        WHERE l.order_id = o.order_id
      ],
      'total' : GENERATED USING PATH '$.items[*].lineTotal.sum()'
    }
    FROM orders o;
    </copy>
    ```

    **Result**

    ```text
    View PURCHASE_ORDER_DV created.
    ```

    The translation becomes a mapped part of the Duality View. The composite key identifies the translation row. `HIDDEN` keeps its key fields out of the document, and `UNNEST` keeps `productName` at the existing path.

    During this stage, the original column still serves the customer service view and any legacy readers.

3. Reapply the order-status directive after replacing the view. In Task 4, you will test that the directive still rejects writes to shipped orders.

    ```sql
    <copy>
    CREATE OR REPLACE DIRECTIVE allow_order_edits
    FOR purchase_order_dv
    VALIDATE ON UPDATE BEFORE OBJECT
    NOVALIDATE ENABLE
    USING JSON_VALUE(old.data, '$.status') IN ('DRAFT', 'SUBMITTED');
    </copy>
    ```

    **Result**

    ```text
    Directive ALLOW_ORDER_EDITS created.
    ```

## Task 3: Read the order through the same contract

1. Run the same agent query again. Use the same view, order ID, and JSON paths as in Task 1.

    ```sql
    <copy>
    SELECT JSON_VALUE(data, '$.items[0].productName') AS product_name,
           JSON_VALUE(data, '$.items[0].quantity' RETURNING NUMBER) AS quantity,
           JSON_VALUE(data, '$.items[0].unitPrice' RETURNING NUMBER) AS unit_price,
           JSON_VALUE(data, '$.total' RETURNING NUMBER) AS total
    FROM purchase_order_dv d
    WHERE d.data."_id".number() = 23781;
    </copy>
    ```

    **Result**

    | PRODUCT_NAME | QUANTITY | UNIT_PRICE | TOTAL |
    | --- | --- | --- | --- |
    | Office Chair | 3 | 150 | 450 |

    Compare the result with Task 1. The agent still finds all four values at the JSON paths it already uses. Its `productName` now comes from the English translation row.

2. Confirm where the name comes from. Use **Run Script** for the whole block. It temporarily changes the English translation, reads both names, and rolls back in the same worksheet run.

    ```sql
    <copy>
    SET SERVEROUTPUT ON
    DECLARE
      agent_name   VARCHAR2(100);
      support_name VARCHAR2(100);
    BEGIN
      UPDATE product_translations
      SET product_name = 'Office Chair (translation)'
      WHERE product_id = 'OFFICE-CHAIR' AND language_code = 'en';

      SELECT JSON_VALUE(a.data, '$.items[0].productName'),
             JSON_VALUE(s.data, '$.items[0].productName')
      INTO agent_name, support_name
      FROM purchase_order_dv a
      CROSS JOIN purchase_detail_dv s
      WHERE a.data."_id".number() = 23781
        AND s.data."_id".number() = 23781;

      ROLLBACK;
      DBMS_OUTPUT.PUT_LINE('Agent: ' || agent_name);
      DBMS_OUTPUT.PUT_LINE('Customer service: ' || support_name);
    END;
    /
    </copy>
    ```

    **Result**

    ```text
    Agent: Office Chair (translation)
    Customer service: Office Chair
    PL/SQL procedure successfully completed.
    ```

    The agent reads the changed name through the existing JSON path. Support keeps using the original catalog name.

## Task 4: Check that the old rules still apply

1. Replay the lamp edit without changing Acme’s committed order. The caller still sends a product, quantity, and agreed price. Use the English translation row to fill in the name and hidden keys for the new item.

    ```sql
    <copy>
    SET SERVEROUTPUT ON
    DECLARE
      lamp_item    JSON;
      added_total  NUMBER;
      undone_total NUMBER;
    BEGIN
      SELECT JSON_OBJECT('_id' VALUE 5,
                         'productId' VALUE t.product_id,
                         'productName' VALUE t.product_name,
                         'translationProductId' VALUE t.product_id,
                         'translationLanguage' VALUE t.language_code,
                         'quantity' VALUE 1,
                         'unitPrice' VALUE 55 RETURNING JSON)
      INTO lamp_item
      FROM product_translations t
      WHERE t.product_id = 'DESK-LAMP' AND t.language_code = 'en';

      UPDATE purchase_order_dv d
      SET data = JSON_TRANSFORM(data, APPEND '$.items' = lamp_item)
      WHERE d.data."_id".number() = 23781;

      SELECT JSON_VALUE(d.data, '$.total' RETURNING NUMBER)
      INTO added_total
      FROM purchase_order_dv d
      WHERE d.data."_id".number() = 23781;

      UPDATE purchase_order_dv d
      SET data = JSON_TRANSFORM(data, REMOVE '$.items[*]?(@._id == 5)')
      WHERE d.data."_id".number() = 23781;

      SELECT JSON_VALUE(d.data, '$.total' RETURNING NUMBER)
      INTO undone_total
      FROM purchase_order_dv d
      WHERE d.data."_id".number() = 23781;

      ROLLBACK;
      DBMS_OUTPUT.PUT_LINE('With the lamp: ' || added_total);
      DBMS_OUTPUT.PUT_LINE('After removing the lamp: ' || undone_total);
    END;
    /
    </copy>
    ```

    **Result**

    ```text
    With the lamp: 505
    After removing the lamp: 450
    PL/SQL procedure successfully completed.
    ```

    The output should show **$505** with the lamp and **$450** after removal. The two key fields help resolve the translation row during the insert. They stay hidden in the document the agent reads.

2. Check that the agent can still change a quantity on the submitted order. Use **Run Script** to try four chairs, read the total, and roll back in one worksheet run.

    ```sql
    <copy>
    SET SERVEROUTPUT ON
    DECLARE
      order_total NUMBER;
    BEGIN
      UPDATE purchase_order_dv d
      SET data = JSON_TRANSFORM(data, SET '$.items[0].quantity' = 4)
      WHERE d.data."_id".number() = 23781;

      SELECT JSON_VALUE(d.data, '$.total' RETURNING NUMBER)
      INTO order_total
      FROM purchase_order_dv d
      WHERE d.data."_id".number() = 23781;

      ROLLBACK;
      DBMS_OUTPUT.PUT_LINE('Total for four chairs: ' || order_total);
    END;
    /
    </copy>
    ```

    **Result**

    ```text
    Total for four chairs: 600
    PL/SQL procedure successfully completed.
    ```

    The rollback leaves the committed order at three chairs for $450.

3. Repeat the same kind of request for the shipped order. The directive should still reject the edit with `ORA-43591`.

    ```sql
    <copy>
    UPDATE purchase_order_dv d
    SET data = JSON_TRANSFORM(data, SET '$.items[0].quantity' = 3)
    WHERE d.data."_id".number() = 23783;
    </copy>
    ```

    **Result**

    Oracle returned `ORA-43591` for the `ALLOW_ORDER_EDITS` directive.

    The customer asked for one more chair. The agent worked with an order. The database checked the change, and fulfillment saw what to pack. When the catalog gained another language, the same order document still served the agent.

## Acknowledgements

* **Author** - Gael Palomino
* **Contributors** - Hermann Baer
* **Last Updated By/Date** - Gael Palomino, December 2026
