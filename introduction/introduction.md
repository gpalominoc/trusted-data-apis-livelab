# Trusted Data APIs with JSON Relational Duality Views

## Introduction

Applications and AI agents work with business objects such as orders and products. Each client needs particular fields and actions. When clients assemble these objects themselves, a change to the tables can force changes in multiple applications.

In Oracle’s Deep Trust AI Architecture, Trusted Data APIs sit at the Data Access layer. They give clients a defined way to read and change business objects. In this workshop, you’ll use JSON Relational Duality Views to shape those objects over existing relational tables.

Estimated Workshop Time: 60 minutes for the three labs, plus 15 minutes for tenancy setup and any database provisioning time

### How Duality Views support a Trusted Data API

- **Shape the data for each client.** A Duality View can assemble an order and its items as one JSON document. A second view can expose different fields over the same rows.
- **Control changes and track what commits.** Write annotations define which operations a view accepts. Constraints and validation directives enforce rules on those writes. An ETag lets a client detect a stale version, and notifications give downstream systems a record of committed changes.
- **Keep a stable document as tables evolve.** A view maps a document field to its source. If the source moves, update the mapping and keep the same JSON path.

### Objectives

- Build two JSON document interfaces over one relational model.
- Test which item edits succeed and which rules reject a write.
- Verify the versions a notification directive records and replay a write with a stale ETag.
- Migrate the source of a JSON field and retest reads and writes.

### Workshop Flow

1. **Get Started in Your OCI Tenancy** (15 minutes plus provisioning). Open the Database Actions SQL worksheet and check your database account.
2. **Lab 1: Where is my order going?** (20 minutes). Turn a query that assembles an order into two views for different clients.
3. **Lab 2: Can the agent change the items on an order?** (25 minutes). Add and remove lines, change a quantity, and see what reaches fulfillment.
4. **Lab 3: Can the catalog change without breaking the agent?** (15 minutes). Move the product-name lookup to translations and verify the order still works for the agent.

### Prerequisites

- Access to an Oracle Cloud Infrastructure (OCI) compartment where you can use or create an Autonomous AI Database.
- A nonproduction Autonomous AI Database running Oracle AI Database 26ai.
- A browser and a database account with access to Database Actions. The account needs privileges and tablespace quota for the workshop objects.
- Support for validation and notification directives. Lab 2 needs `ENABLE_GOLDENGATE_REPLICATION` set to `TRUE` for notifications.
- A basic understanding of SQL and JSON.

Begin with **Get Started in Your OCI Tenancy**.

## Learn More

The [JSON Relational Duality Developer’s Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/jsnvu/index.html) covers the document model, write annotations, and directives.

## Acknowledgements

* **Author** - Gael Palomino
* **Contributors** - Hermann Baer
* **Last Updated By/Date** - Gael Palomino, December 2026
