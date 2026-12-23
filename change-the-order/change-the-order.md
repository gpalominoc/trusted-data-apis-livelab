# Can the agent change the items on an order?

## Introduction

“Can you add a desk lamp to my order?”

Acme is still on the call. The support rep turns back to the purchasing agent, which can already read order 23781. Duality Views are read-only by default. To let the agent make changes, you choose which tables and fields the view can write. Acme wants to add and remove items and adjust quantities. The agreed price on an existing line should stay fixed.

Estimated Time: 25 minutes

### Objectives

- Enable item inserts and deletes and allow updates to quantity on existing lines.
- Enforce the relational quantity rule and the order-status rule.
- Read committed changes for fulfillment and reject an update based on a stale version.

## Task 1: Try the change through the read-only view

1. In the Database Actions SQL worksheet, ask the agent to change Acme’s quantity. The view from Lab 1 uses the default `NOINSERT`, `NODELETE`, and `NOUPDATE` annotations. Expect `ORA-42690`.

    ```sql
    <copy>
    UPDATE purchase_order_dv d
    SET data = JSON_TRANSFORM(data, SET '$.items[0].quantity' = 3)
    WHERE d.data."_id".number() = 23781;
    </copy>
    ```

    **Result**

    ```text
    ORA-42690: Cannot update JSON Relational Duality View 'PURCHASE_ORDER_DV': View
    is read-only.
    ```

    The document includes the quantity. To make that field editable, add `WITH UPDATE` to its mapping in the view.

## Task 2: Decide which item changes the view allows

1. Replace the agent view. Put `WITH INSERT DELETE` on `ORDER_LINES` so the agent can add and remove items on an existing order. Put `WITH UPDATE` on the `quantity` field so the agent can adjust it on an existing item. A hidden line calculation feeds the order total.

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
              'productName' : p.product_name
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

2. Read the order before changing it. Note the starting quantity for the fulfillment comparison. Line 1 is the only line item and contains two chairs. It appears at array index 0.

    ```sql
    <copy>
    SELECT JSON_SERIALIZE(data PRETTY)
    FROM purchase_order_dv d
    WHERE d.data."_id".number() = 23781;
    </copy>
    ```

    **Result**

    ```json
    {
      "_id" : 23781,
      "_metadata" :
      {
        "etag" : "1B28F00A46A31B8F02920ED0947F7DE6",
        "asof" : "00002ED6BAB55DEF"
      },
      "status" : "SUBMITTED",
      "createdAt" : "2026-11-12T00:00:00",
      "items" :
      [
        {
          "_id" : 1,
          "quantity" : 2,
          "unitPrice" : 150,
          "productId" : "OFFICE-CHAIR",
          "productName" : "Office Chair"
        }
      ],
      "total" : 300
    }
    ```

    The intermediate `lineTotal` stays hidden.

3. Try changing the agreed price to the catalog price. `unitPrice` still uses the `NOUPDATE` default, so the view should reject the change with `ORA-40940`.

    ```sql
    <copy>
    UPDATE purchase_order_dv d
    SET data = JSON_TRANSFORM(data, SET '$.items[0].unitPrice' = 175)
    WHERE d.data."_id".number() = 23781;
    </copy>
    ```

    **Result**

    ```text
    ORA-40940: Cannot update field 'unitPrice' corresponding to column 'UNIT_PRICE'
    of table 'ORDER_LINES' in JSON Relational Duality View 'PURCHASE_ORDER_DV':
    Missing UPDATE annotation or NOUPDATE annotation specified.
    ```

4. Try setting the quantity to zero. Quantity is writable, but the table constraint should reject zero with `ORA-02290` in the error stack.

    ```sql
    <copy>
    UPDATE purchase_order_dv d
    SET data = JSON_TRANSFORM(data, SET '$.items[0].quantity' = 0)
    WHERE d.data."_id".number() = 23781;
    </copy>
    ```

    **Result**

    Oracle returned `ORA-42692` with `ORA-02290` in the error stack for the order-line quantity check.

    The view decides *which field* can change. The table constraint checks *what value* the table can store. Next you need to decide *when* an order is still editable.

## Task 3: Keep shipped orders closed

1. Add the order-status directive. `old.data` gives the directive the stored status before applying the write. The directive allows updates to draft and submitted orders.

    ```sql
    <copy>
    CREATE DIRECTIVE allow_order_edits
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

2. Ask to change the number of chairs on the shipped order from Lab 1. This time both the field and value are eligible. Expect the directive to reject the update with `ORA-43591` because order 23783 already shipped.

    ```sql
    <copy>
    UPDATE purchase_order_dv d
    SET data = JSON_TRANSFORM(data, SET '$.items[0].quantity' = 3)
    WHERE d.data."_id".number() = 23783;
    </copy>
    ```

    **Result**

    Oracle returned `ORA-43591` for the `ALLOW_ORDER_EDITS` directive.

## Task 4: Set up the fulfillment change feed

1. Fulfillment has already seen the two-chair order. Install a notification directive before the next edit so fulfillment can see the versions that follow. Adding or removing an item changes the existing order document, so track `UPDATE`.

    ```sql
    <copy>
    -- Creating a notification directive requires ENABLE_GOLDENGATE_REPLICATION = TRUE.
    CREATE DIRECTIVE purchase_order_changes
    FOR purchase_order_dv
    NOTIFY ON UPDATE
    USING NOTIFICATION TABLE order_events
          NOTIFICATION VIEW order_changes_v
    RETENTION 1 DAYS;
    </copy>
    ```

    **Result**

    ```text
    Directive PURCHASE_ORDER_CHANGES created.
    ```

    For the database setting, privilege, and storage requirements, see [Oracle’s guide to creating notification directives](https://docs.oracle.com/en/database/oracle/oracle-database/26/jsnvu/creating-notification-directives.html).

## Task 5: Make the changes Acme asks for

1. Add one desk lamp at Acme’s agreed price of $55. `APPEND` adds a new object to `items`. The `INSERT` annotation lets the view create the line with its initial price. The view reads the product name from the catalog.

    ```sql
    <copy>
    UPDATE purchase_order_dv d
    SET data = JSON_TRANSFORM(
      data,
      APPEND '$.items' =
        JSON('{"_id":5,"productId":"DESK-LAMP","quantity":1,"unitPrice":55}')
    )
    WHERE d.data."_id".number() = 23781;

    SELECT JSON_SERIALIZE(d.data PRETTY) AS order_with_lamp
    FROM purchase_order_dv d
    WHERE d.data."_id".number() = 23781;
    </copy>
    ```

    **Result**

    ```text
    1 row updated.
    ```

    ```json
    {
      "_id" : 23781,
      "_metadata" :
      {
        "etag" : "3C6F8E511CD90775CB432FB7B1F8B84C",
        "asof" : "00002ED6BABB4AAC"
      },
      "status" : "SUBMITTED",
      "createdAt" : "2026-11-12T00:00:00",
      "items" :
      [
        {
          "_id" : 1,
          "quantity" : 2,
          "unitPrice" : 150,
          "productId" : "OFFICE-CHAIR",
          "productName" : "Office Chair"
        },
        {
          "_id" : 5,
          "quantity" : 1,
          "unitPrice" : 55,
          "productId" : "DESK-LAMP",
          "productName" : "Desk Lamp"
        }
      ],
      "total" : 355
    }
    ```

    The order should show two chairs and one lamp for **$355**. A deployed service would supply the agreed price for the new line.

2. The buyer changes their mind. “Take the lamp off the order. We need another chair instead.” Remove line 5 by its ID. The `DELETE` annotation lets the view remove that line.

    ```sql
    <copy>
    UPDATE purchase_order_dv d
    SET data = JSON_TRANSFORM(data, REMOVE '$.items[*]?(@._id == 5)')
    WHERE d.data."_id".number() = 23781;

    SELECT JSON_SERIALIZE(d.data PRETTY) AS order_without_lamp
    FROM purchase_order_dv d
    WHERE d.data."_id".number() = 23781;
    </copy>
    ```

    **Result**

    ```text
    1 row updated.
    ```

    ```json
    {
      "_id" : 23781,
      "_metadata" :
      {
        "etag" : "1B28F00A46A31B8F02920ED0947F7DE6",
        "asof" : "00002ED6BABBA876"
      },
      "status" : "SUBMITTED",
      "createdAt" : "2026-11-12T00:00:00",
      "items" :
      [
        {
          "_id" : 1,
          "quantity" : 2,
          "unitPrice" : 150,
          "productId" : "OFFICE-CHAIR",
          "productName" : "Office Chair"
        }
      ],
      "total" : 300
    }
    ```

3. Change the quantity on the remaining chair line from two to three. This time, the `WITH UPDATE` annotation on `quantity` lets the change through. Database Actions commits the update when the run succeeds.

    ```sql
    <copy>
    UPDATE purchase_order_dv d
    SET data = JSON_TRANSFORM(data, SET '$.items[0].quantity' = 3)
    WHERE d.data."_id".number() = 23781;

    </copy>
    ```

    **Result**

    ```text
    1 row updated.
    ```

    The update should affect one order. All three edits use SQL `UPDATE` because each one changes the existing order document. The service needs `UPDATE` privilege on the view. The view annotations determine whether the resulting item insert, delete, or quantity change can go through.

    In a deployed application, a quantity operation could carry the order ID, line ID, and quantity shown below.

    ```http
    PUT /orders/23781/items/1/quantity
    Content-Type: application/json
    If-Match: "<etag from the order read>"

    {"quantity": 3}
    ```

    This is an example custom ORDS contract. The handler would resolve the line by ID and carry the version into the write. You’ll exercise that version check after reading the fulfillment feed.

4. Read the committed document and compare it with the two chairs you saw in Task 2. Fulfillment can use the difference to decide what to pack.

    ```sql
    <copy>
    SELECT JSON_VALUE(data, '$.items[0].quantity' RETURNING NUMBER) AS after_qty,
           JSON_VALUE(data, '$.total' RETURNING NUMBER) AS order_total
    FROM purchase_order_dv d
    WHERE d.data."_id".number() = 23781;
    </copy>
    ```

    **Result**

    | AFTER_QTY | ORDER_TOTAL |
    | --- | --- |
    | 3 | 450 |

    Fulfillment sees two become three, a delta of one. The customer sees $450. The warehouse now needs to pack one more chair.

5. Read the customer service view again. Confirm that support also sees three chairs, along with the original shipping city. Both views still use the same order lines.

    ```sql
    <copy>
    SELECT JSON_SERIALIZE(d.data PRETTY) AS updated_service_order
    FROM purchase_detail_dv d
    WHERE d.data."_id".number() = 23781;
    </copy>
    ```

    **Result**

    ```json
    {
      "_id" : 23781,
      "_metadata" :
      {
        "etag" : "0564A052E93A914DE3E3A12940676190",
        "asof" : "00002ED6BABBFA4D"
      },
      "status" : "SUBMITTED",
      "customerName" : "Acme Corporation",
      "shippingCity" : "Redwood City",
      "items" :
      [
        {
          "_id" : 1,
          "quantity" : 3,
          "productName" : "Office Chair"
        }
      ]
    }
    ```

## Task 6: Follow the committed changes to fulfillment

1. Read the notification view. Each edit in Task 5 ran separately. Find the $355 version with the lamp, the $300 version after its removal, and the $450 version with three chairs.

    ```sql
    <copy>
    SELECT commit_scn, JSON_SERIALIZE(data PRETTY) AS order_document
    FROM order_changes_v
    WHERE JSON_VALUE(data, '$._id' RETURNING NUMBER) = 23781
    ORDER BY commit_scn;
    </copy>
    ```

    **Result**

    The table shows the recorded commit SCNs and the relevant values from each returned `ORDER_DOCUMENT`. Your commit SCNs will differ.

    | COMMIT_SCN | Chair quantity | Lamp quantity | Order total |
    | --- | --- | --- | --- |
    | 51499790734902 | 2 | 1 | 355 |
    | 51499790750296 | 2 | Absent | 300 |
    | 51499790755052 | 3 | Absent | 450 |

    The warehouse sees the latest committed version and packs three chairs. It can compare the documents by line ID to see which line disappeared and which quantity changed.

## Task 7: Replay an order that changed while the agent was thinking

1. Rewind to the moment the agent saw two chairs. What if the customer changed the order on the website before the agent saved its version? Use **Run Script** to run the whole replay. The website sets the count to four. The agent tries to save three using the earlier ETag. The block rolls back the temporary changes.

    ```sql
    <copy>
    SET SERVEROUTPUT ON
    DECLARE
      agent_snapshot JSON;
      agent_request  JSON;
      replay_qty     NUMBER;
      stale_etag     EXCEPTION;
      PRAGMA EXCEPTION_INIT(stale_etag, -42699);
    BEGIN
      SAVEPOINT before_replay;

      UPDATE purchase_order_dv d
      SET data = JSON_TRANSFORM(data, SET '$.items[0].quantity' = 2)
      WHERE d.data."_id".number() = 23781;

      SELECT d.data INTO agent_snapshot
      FROM purchase_order_dv d
      WHERE d.data."_id".number() = 23781;

      UPDATE purchase_order_dv d
      SET data = JSON_TRANSFORM(data, SET '$.items[0].quantity' = 4)
      WHERE d.data."_id".number() = 23781;

      SELECT JSON_TRANSFORM(agent_snapshot, SET '$.items[0].quantity' = 3)
      INTO agent_request
      FROM dual;

      BEGIN
        UPDATE purchase_order_dv d
        SET data = agent_request
        WHERE d.data."_id".number() = 23781;
        RAISE_APPLICATION_ERROR(-20001, 'The stale request unexpectedly succeeded.');
      EXCEPTION
        WHEN stale_etag THEN
          DBMS_OUTPUT.PUT_LINE('The earlier version was rejected (ORA-42699).');
      END;

      SELECT JSON_VALUE(d.data, '$.items[0].quantity' RETURNING NUMBER)
      INTO replay_qty
      FROM purchase_order_dv d
      WHERE d.data."_id".number() = 23781;

      DBMS_OUTPUT.PUT_LINE('Quantity after the rejected request: ' || replay_qty);
      ROLLBACK TO before_replay;
    EXCEPTION
      WHEN OTHERS THEN
        ROLLBACK TO before_replay;
        RAISE;
    END;
    /
    </copy>
    ```

    **Result**

    ```text
    The earlier version was rejected (ORA-42699).
    Quantity after the rejected request: 4
    PL/SQL procedure successfully completed.
    ```

    Check the worksheet output for `ORA-42699` and a replay quantity of four. The website changed the count while the agent still had its earlier copy. The full-document write carries the ETag from that copy.

2. Read order 23781 once more. The replay rolls back to the committed order of three chairs. If the website commits a change, the agent needs a fresh read before deciding what to do.

    ```sql
    <copy>
    SELECT JSON_VALUE(d.data, '$.items[0].quantity' RETURNING NUMBER) AS quantity,
           JSON_VALUE(d.data, '$._metadata.etag') AS etag
    FROM purchase_order_dv d
    WHERE d.data."_id".number() = 23781;
    </copy>
    ```

    **Result**

    | QUANTITY | ETAG |
    | --- | --- |
    | 3 | 460223D592FD53794C05BA043C35EC31 |

3. Run the notification query from Task 6 again. Check whether the replay produced any new committed versions.

    ```sql
    <copy>
    SELECT commit_scn, JSON_SERIALIZE(data PRETTY) AS order_document
    FROM order_changes_v
    WHERE JSON_VALUE(data, '$._id' RETURNING NUMBER) = 23781
    ORDER BY commit_scn;
    </copy>
    ```

    **Result**

    The query returned the same three commit SCNs from Task 6. This run recorded `51499790734902`, `51499790750296`, and `51499790755052`.

4. Close the lab feed. This drops the notification view and its lab history. The purchase order remains available for Lab 3.

    ```sql
    <copy>
    DROP DIRECTIVE purchase_order_changes;
    </copy>
    ```

    **Result**

    ```text
    Directive PURCHASE_ORDER_CHANGES dropped.
    ```

## Learn More

* [Controlling writes with Duality View annotations](https://docs.oracle.com/en/database/oracle/oracle-database/26/jsnvu/annotations-no-update-no-insert-no-delete-allow-disallow-updating-operations.html)
* [Creating notification directives](https://docs.oracle.com/en/database/oracle/oracle-database/26/jsnvu/creating-notification-directives.html)
* [Using optimistic concurrency control with Duality Views](https://docs.oracle.com/en/database/oracle/oracle-database/26/jsnvu/using-optimistic-concurrency-control-duality-views.html)

## Acknowledgements

* **Author** - Gael Palomino
* **Contributors** - Hermann Baer
* **Last Updated By/Date** - Gael Palomino, December 2026
