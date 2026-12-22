# Get Started in Your OCI Tenancy

## Introduction

Open an Autonomous AI Database in your Oracle Cloud Infrastructure (OCI) tenancy. You will use its Database Actions SQL worksheet for all three labs.

Estimated Time: 15 minutes, plus database provisioning time if you create an instance

### Objectives

- Open or create a nonproduction Autonomous AI Database running Oracle AI Database 26ai.
- Open the SQL worksheet in Database Actions and verify your account and database version.

### Prerequisites

- Access to an OCI tenancy and a compartment where you can use or create an Autonomous AI Database.
- A web browser and a database account that can use Database Actions and create tables, views, and directives. If you provision a database for the workshop, use the `ADMIN` account from database creation.

## Task 1: Open or create your Autonomous AI Database

1. Sign in to [Oracle Cloud Infrastructure](https://cloud.oracle.com/) and select your region. Open the navigation menu, choose **Oracle AI Database**, then choose **Autonomous AI Database**.

    ![OCI navigation menu with Autonomous AI Database highlighted](images/navigate-to-autonomous-ai-database.png)

2. Select the compartment where you plan to work. If you already have a nonproduction Autonomous AI Database running **26ai**, open it and check that its state is **Available**. Then continue to Task 2.

3. To create a database, select **Create Autonomous AI Database**. Enter a display name and database name. Choose **Transaction Processing** for the workload and **26ai** for the database version.

    To create an **Always Free** database, select that option in your tenancy’s home region. If you use a paid instance, review the cost and limits before creating it.

    ![Database configuration showing the Always Free toggle and 26ai as the database version](images/select-database-version.jpg)

4. Set the database password for `ADMIN`. Choose network access that lets your browser reach Database Actions under your tenancy’s network rules. Then create the database and wait for **Available**.

    For setup choices, see [Provision an Autonomous AI Database Instance](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/autonomous-provision.html).

## Task 2: Open the Database Actions SQL worksheet

1. On the database details page, choose **Database Actions**, then **SQL**. If prompted, sign in with the database account you will use for the labs.

    ![Database details page with the SQL option under Database Actions](images/open-database-actions-sql.jpg)

2. Paste the following queries into the worksheet and select **Run Script** (F5). Check the **Script Output** pane for your database user and Oracle AI Database 26ai.

    ```sql
    <copy>
    SELECT USER AS connected_user FROM dual;
    SELECT banner_full FROM v$version;
    </copy>
    ```

3. If you are reusing an account, check whether it already has any of the workshop objects. An empty result means you can use the names in the labs. If you see a match, use another existing account or a nonproduction database where those names are available.

    ```sql
    <copy>
    SELECT object_name, object_type
    FROM user_objects
    WHERE object_name IN ('ORDERS', 'ORDER_LINES', 'PRODUCTS',
                          'PURCHASE_DETAIL_DV', 'PURCHASE_ORDER_DV',
                          'PRODUCT_TRANSLATIONS', 'ORDER_EVENTS', 'ORDER_CHANGES_V')
    ORDER BY object_name;
    </copy>
    ```

4. Keep the worksheet open for Lab 1. For each lab step, replace the worksheet contents with the SQL block for that step. Use **Run Script** for the blocks and read the results in **Script Output** or **DBMS Output**.

## Learn More

- [Open Database Actions](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/connect-database-actions.html)
- [Use the SQL worksheet](https://docs.oracle.com/en/database/oracle/sql-developer-web/sdwad/sql-page.html)

## Acknowledgements

* **Author** - Gael Palomino
* **Contributors** - Hermann Baer
* **Last Updated By/Date** - Gael Palomino, December 2026
