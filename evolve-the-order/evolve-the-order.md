# Can the catalog change without breaking the agent?

## Introduction

Fulfillment has its third chair. Now a new market needs to see “Silla de oficina” in the catalog. Today there is room for one name on each product. The database team needs names in two languages. The purchasing agent still expects to find “Office Chair” in the same place on order 23781.

Estimated Time: 15 minutes

### Objectives

- Add and backfill a translation table.
- Remap the existing `productName` field to the English translation.
- Verify that the agent still reads the same order fields and that the name comes from the translation row.
- Test that the evolved view still accepts item edits and rejects a shipped-order edit.

## Task 1: Record what the agent sees today

1. Run the read that the agent uses. Save the four values for comparison after the view changes.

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

    Expect Office Chair, 3, 150, and 450.

    The support query from Lab 1 reads `PRODUCTS.PRODUCT_NAME` directly. The agent reads `items[0].productName` from the order view. You’ll switch the agent’s data source first and keep the old column available to the support query.

## Task 2: Move the agent's product-name lookup

1. Add one row per product and language. Backfill English before you switch the view, then add the Spanish name.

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
    </copy>
    ```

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

## Task 3: Read the order through the same contract

1. Run the query from Task 1 again. Check that `items[0].productName` is still Office Chair and the quantity, unit price, and total still read 3, 150, and 450.

2. Use **Run Script** for the whole block. It temporarily changes the English translation, reads both names, and rolls back in the same worksheet run.

    ```sql
    <copy>
    DECLARE
      agent_name   VARCHAR2(100);
      support_name VARCHAR2(100);
    BEGIN
      DBMS_OUTPUT.ENABLE;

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

    The agent should briefly see Office Chair (translation), while support still sees Office Chair. The agent kept its field name and path even though its view now reads a different table.

## Task 4: Check that the old rules still apply

1. Replay the lamp edit without changing Acme’s committed order. The caller still sends a product, quantity, and agreed price. Use the English translation row to fill in the name and hidden keys for the new item.

    ```sql
    <copy>
    DECLARE
      lamp_item    JSON;
      added_total  NUMBER;
      undone_total NUMBER;
    BEGIN
      DBMS_OUTPUT.ENABLE;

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

    The output should show **$505** with the lamp and **$450** after removal. The two key fields help resolve the translation row during the insert. They stay hidden in the document the agent reads.

2. Check that the agent can still change a quantity on the submitted order. Use **Run Script** to try four chairs, read the total, and roll back in one worksheet run.

    ```sql
    <copy>
    DECLARE
      order_total NUMBER;
    BEGIN
      DBMS_OUTPUT.ENABLE;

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

    The test write should show 600. The rollback returns the committed order to three chairs at $450.

3. Repeat the same kind of request for the shipped order. The directive should still reject the edit with `ORA-43591`.

    ```sql
    <copy>
    UPDATE purchase_order_dv d
    SET data = JSON_TRANSFORM(data, SET '$.items[0].quantity' = 3)
    WHERE d.data."_id".number() = 23783;
    </copy>
    ```

    The customer asked for one more chair. The agent worked with an order. The database checked the change, and fulfillment saw what to pack. When the catalog gained another language, the same order document still served the agent.

## Acknowledgements

* **Author** - Gael Palomino
* **Contributors** - Hermann Baer
* **Last Updated By/Date** - Gael Palomino, December 2026
