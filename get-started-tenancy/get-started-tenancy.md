# Get Started in Your OCI Tenancy

## Introduction

Open an Autonomous AI Database in your Oracle Cloud Infrastructure (OCI) tenancy. You will use its Database Actions SQL worksheet for all three labs.

Estimated Time: 15 minutes, plus database provisioning time if you create an instance

### Objectives

- Open or create a nonproduction Autonomous AI Database running Oracle AI Database 26ai.
- Run a query in Database Actions to confirm the schema you will use for the labs.

### Prerequisites

- Access to an OCI tenancy and a compartment where you can use or create an Autonomous AI Database.
- A web browser for the OCI Console and Database Actions.

## Task 1: Sign in to OCI and choose your workshop database

1. Sign in to the [OCI Console](https://cloud.oracle.com/). To reuse a database, select its region. To create an Always Free database, select the home region for your tenancy.

    To create a database, your OCI account needs permission to provision an Autonomous AI Database in the target compartment. See [OCI IAM policies for Autonomous AI Database](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/autonomous-database-iam-policies.html). If you already have a Database Actions URL and login for a 26ai database, go to Task 3.

2. Open the navigation menu, choose **Oracle AI Database**, then choose **Autonomous AI Database**.

    ![OCI navigation menu with Autonomous AI Database highlighted](images/navigate-to-autonomous-ai-database.png)

3. Select the compartment where you plan to work. If you already have a nonproduction Autonomous AI Database running **26ai**, open it and confirm its lifecycle state is **Available**.

4. On a new database dedicated to the workshop, use `ADMIN`. When reusing a database, we recommend a clean schema for the workshop objects.

    Ask `ADMIN` to enable **Web Access** for the schema user in Database Actions. `ADMIN` grants `CREATE SESSION`, `CREATE TABLE`, `CREATE VIEW`, and `CREATE NOTIFICATION DIRECTIVE`. `ADMIN` also sets `DATA` as the default tablespace and assigns the quota there. We recommend an unlimited quota on `DATA` where permitted. A 2 GB quota should be sufficient for a schema that holds only workshop objects. See [Create and Manage Users on Autonomous AI Database](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/manage-users-create.html).

5. If your database is ready, go to Task 3. To provision a workshop database, continue to Task 2.

## Task 2: Create your Autonomous AI Database

1. On the **Autonomous AI Database** page, select **Create Autonomous AI Database**. Confirm the **Compartment** for the new database.

    ![Create Autonomous AI Database button on the database list](images/open-atp-create.jpg)

2. Enter a **Display name**, such as `Trusted-Data-APIs-Workshop`. Enter a unique **Database name**, such as `TrustedDataAPIs`. Start the database name with a letter and use only letters and numbers.

    ![ATP creation form showing Trusted-Data-APIs-Workshop as the display name and TrustedDataAPIs as the database name](images/enter-atp-database-names.jpg)

3. Under **Workload type**, select **Transaction Processing**.

    ![Transaction Processing selected under Workload type](images/select-atp-workload.jpg)

4. Under **Database configuration**, select **Always Free** if available. An Always Free instance is sufficient for the workshop. In **Choose database version**, select **26ai**.

    ![ATP configuration with Always Free on and 26ai selected](images/configure-atp-26ai.jpg)

    For a paid database, keep **Always Free** off and select **26ai**. Review the compute, storage, and estimated cost before creating the instance.

5. Under **Administrator credentials creation**, set and confirm the password for `ADMIN`. Save it securely. You will use this database password when signing in to Database Actions as `ADMIN`.

    ![Administrator credentials form showing the ADMIN username and two empty password fields](images/set-atp-admin-credentials.jpg)

6. A new **Always Free** instance is the simplest setup when available and your tenancy permits public access. For that setup, select **Secure access from everywhere** under **Network access**. The workshop uses Database Actions and requires no custom access control list (ACL).

    If your tenancy requires restricted access, use an approved network option. Check that your browser can reach Database Actions from an allowed network.

    ![Secure access from everywhere selected under Network access](images/choose-atp-network.jpg)

7. Review your selections and select **Create**. Wait for the lifecycle state to reach **Available**, then keep the database details page open.

    ![Create button at the bottom of the ATP creation form](images/submit-atp-create.jpg)

    For setup choices, see [Provision an Autonomous AI Database Instance](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/autonomous-provision.html).

## Task 3: Open the Database Actions SQL worksheet

1. On the database details page, choose **Database Actions**, then **SQL**. If prompted, sign in with your database username and password.

    ![Database details page with the SQL option under Database Actions](images/open-database-actions-sql.jpg)

    For another schema, open the Database Actions URL from your administrator. Sign in and select **SQL**.

2. Paste the following query into the worksheet and select **Run Script** (F5). In **Script Output**, confirm that `CURRENT_SCHEMA` shows the schema you plan to use for all three labs, such as `ADMIN`.

    ```sql
    <copy>
    SELECT SYS_CONTEXT('USERENV', 'CURRENT_SCHEMA') AS current_schema
    FROM dual;
    </copy>
    ```

3. Keep the worksheet open for Lab 1. For each lab step, replace the worksheet contents with the SQL block for that step. Use **Run Script** for the blocks and read the results in **Script Output** or **DBMS Output**.

## Learn More

- [Open Database Actions](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/connect-database-actions.html)
- [Use the SQL worksheet](https://docs.oracle.com/en/database/oracle/sql-developer-web/sdwad/sql-page.html)

## Acknowledgements

* **Author** - Gael Palomino
* **Contributors** - Hermann Baer
* **Last Updated By/Date** - Gael Palomino, December 2026
