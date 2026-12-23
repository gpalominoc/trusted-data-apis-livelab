# Where is my order going?

## Introduction

Acme Corporation is furnishing a new office. Its buyer has ordered two office chairs and calls the supplier about purchase order 23781.

“Where are my chairs going, and what else is on that order?”

The support rep needs the shipping city and the list of items. Build the tables behind the order, answer the buyer with SQL, then turn that answer into a reusable order document.

Estimated Time: 20 minutes

### Objectives

- Create and populate a relational schema for orders, order lines, and products.
- Build a customer service document with a relational join, then put that mapping in a Duality View.
- Create a second view for pricing questions and see how a view can limit which fields each client reads.

## Task 1: Build the data behind the order

1. Return to the Database Actions SQL worksheet from **Get Started in Your OCI Tenancy**. Paste this block and select **Run Script** (F5) to create the three tables. Orders own their lines, and each line references a catalog product. The line keeps the agreed price from the sale.

    ```sql
    <copy>
    CREATE TABLE orders (
      order_id       NUMBER PRIMARY KEY,
      status         VARCHAR2(12) NOT NULL CHECK (status IN ('DRAFT', 'SUBMITTED', 'SHIPPED')),
      created_at     DATE NOT NULL,
      customer_name  VARCHAR2(100) NOT NULL,
      ship_city      VARCHAR2(100) NOT NULL,
      internal_notes VARCHAR2(200)
    );

    CREATE TABLE products (
      product_id   VARCHAR2(30) PRIMARY KEY,
      product_name VARCHAR2(100) NOT NULL,
      list_price   NUMBER(10,2) NOT NULL CHECK (list_price >= 0)
    );

    CREATE TABLE order_lines (
      order_line_id NUMBER PRIMARY KEY,
      order_id      NUMBER NOT NULL REFERENCES orders (order_id),
      product_id    VARCHAR2(30) NOT NULL REFERENCES products (product_id),
      quantity      NUMBER NOT NULL CHECK (quantity > 0 AND quantity = TRUNC(quantity)),
      unit_price    NUMBER(10,2) NOT NULL CHECK (unit_price >= 0)
    );
    </copy>
    ```

2. Populate the order book. Acme’s submitted order has two chairs. The draft order has two different products, and the shipped order gives you an example of a closed order.

    ```sql
    <copy>
    INSERT ALL
      INTO products VALUES ('OFFICE-CHAIR', 'Office Chair', 175)
      INTO products VALUES ('STANDING-DESK', 'Standing Desk', 525)
      INTO products VALUES ('DESK-LAMP', 'Desk Lamp', 60)
    SELECT 1 FROM dual;

    INSERT ALL
      INTO orders VALUES (23781, 'SUBMITTED', DATE '2026-11-12',
                          'Acme Corporation', 'Redwood City', 'Credit under review')
      INTO orders VALUES (23782, 'DRAFT', DATE '2026-11-12',
                          'Juniper Studio', 'Oakland', NULL)
      INTO orders VALUES (23783, 'SHIPPED', DATE '2026-11-11',
                          'Cedar Design', 'San Jose', NULL)
    SELECT 1 FROM dual;

    INSERT ALL
      INTO order_lines VALUES (1, 23781, 'OFFICE-CHAIR', 2, 150)
      INTO order_lines VALUES (2, 23782, 'STANDING-DESK', 1, 500)
      INTO order_lines VALUES (3, 23782, 'DESK-LAMP', 2, 55)
      INTO order_lines VALUES (4, 23783, 'OFFICE-CHAIR', 2, 155)
    SELECT 1 FROM dual;

    </copy>
    ```

## Task 2: Answer customer service with a SQL query

1. Write the query the support application would need today. Join the three tables, group by the order, and assemble the item array. Start with the order the customer asked about.

    ```sql
    <copy>
    SELECT JSON_SERIALIZE(
      JSON_OBJECT(
        '_id' VALUE o.order_id,
        'status' VALUE o.status,
        'customerName' VALUE o.customer_name,
        'shippingCity' VALUE o.ship_city,
        'items' VALUE JSON_ARRAYAGG(
          JSON_OBJECT(
            '_id' VALUE l.order_line_id,
            'productName' VALUE p.product_name,
            'quantity' VALUE l.quantity
          ) ORDER BY l.order_line_id RETURNING JSON
        )
        RETURNING JSON
      ) PRETTY
    ) AS order_answer
    FROM orders o
    JOIN order_lines l ON l.order_id = o.order_id
    JOIN products p ON p.product_id = l.product_id
    WHERE o.order_id = 23781
    GROUP BY o.order_id, o.status, o.customer_name, o.ship_city;
    </copy>
    ```

    The query tells support that Acme’s submitted order has two office chairs going to Redwood City. Now imagine the chat assistant and the order history page both need that answer. Where should the joins and the JSON shape live?

    There’s also an access question. Running the join directly requires access to all three tables. Support needs the shipping city and items, while the order table also holds a note about Acme’s credit review. How can support get just the fields it needs?

## Task 3: Give customer service a reusable order document

1. Define the order once as a JSON Relational Duality View. The outer query identifies the order. The nested query follows its lines, and the product lookup supplies the display name.

    ```sql
    <copy>
    CREATE JSON RELATIONAL DUALITY VIEW purchase_detail_dv AS
    SELECT JSON {
      '_id' : o.order_id,
      'status' : o.status,
      'customerName' : o.customer_name,
      'shippingCity' : o.ship_city,
      'items' : [
        SELECT JSON {
          '_id' : l.order_line_id,
          'quantity' : l.quantity,
          UNNEST (
            SELECT JSON {'productName' : p.product_name}
            FROM products p
            WHERE p.product_id = l.product_id
          )
        }
        FROM order_lines l
        WHERE l.order_id = o.order_id
      ]
    }
    FROM orders o;
    </copy>
    ```

2. Retrieve Acme’s order through the view. Then use the same query for the draft order.

    ```sql
    <copy>
    SELECT JSON_SERIALIZE(d.data PRETTY) AS order_answer
    FROM purchase_detail_dv d
    WHERE d.data."_id".number() IN (23781, 23782);
    </copy>
    ```

    Acme’s document should show the same customer, city, and chair line as the first query. The draft order should contain the desk and lamp in its item array. Each caller now asks for an order document by ID. The view handles the joins and assembles the JSON.

    In an application, grant the support account read access to `purchase_detail_dv`. The view owner supplies access to the underlying tables, so the support account needs no grants on those tables. The fields you map into the view determine what support can read through it.

## Task 4: Answer Acme’s follow-up about price

Acme’s buyer has a follow-up. “If we add one more chair, what will it cost at the price we agreed to?”

The supplier uses an AI purchasing agent to answer buyers’ questions about existing orders. The support document already shows the chair and its quantity. To answer this question, the agent also needs the product ID and the agreed unit price on the order line.

1. Build a second Duality View over the same rows. Give the agent the item details it needs to answer the price question. Keep the view read-only for now.

    ```sql
    <copy>
    CREATE JSON RELATIONAL DUALITY VIEW purchase_order_dv AS
    SELECT JSON {
      '_id' : o.order_id,
      'status' : o.status,
      'createdAt' : o.created_at,
      'items' : [
        SELECT JSON {
          '_id' : l.order_line_id,
          'quantity' : l.quantity,
          'unitPrice' : l.unit_price,
          UNNEST (
            SELECT JSON {
              'productId' : p.product_id,
              'productName' : p.product_name
            }
            FROM products p
            WHERE p.product_id = l.product_id
          )
        }
        FROM order_lines l
        WHERE l.order_id = o.order_id
      ]
    }
    FROM orders o;
    </copy>
    ```

2. Read order 23781 through the agent view. Compare it with the service response.

    ```sql
    <copy>
    SELECT JSON_SERIALIZE(d.data PRETTY) AS purchasing_order
    FROM purchase_order_dv d
    WHERE d.data."_id".number() = 23781;
    </copy>
    ```

    Both views describe two chairs on line 1. The support response includes the shipping city. The agent response includes the agreed price of $150. The catalog’s $175 list price and the internal note stay outside both documents. You can give each account access to its own view over the same data.

    The agent can answer the price question. Now the customer wants it to make the change.

## Learn More

* [Database privileges for Duality Views](https://docs.oracle.com/en/database/oracle/oracle-database/26/jsnvu/database-privileges-needed-duality-view-updating-operations.html)

## Acknowledgements

* **Author** - Gael Palomino
* **Contributors** - Hermann Baer
* **Last Updated By/Date** - Gael Palomino, December 2026
