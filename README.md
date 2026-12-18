# Vehicle Plate Management System

A C# desktop and SQL Server project for tracking vehicles, owners and traffic violations. This repository contains the desktop version. The separate Flutter implementation is outside this repository. The database scripts show how vehicle and owner information fit together.

## Read the data model first

1. Open the [entity relationship diagram](ERD.pdf) to see the relationships between records.
2. Compare the diagram with the [SQL Server schema](Scripts%20for%20SQL%20SERVER/Create%20database.sql).
3. Review the [sample inserts](Scripts%20for%20SQL%20SERVER/Insert%20into%20queries.sql) and [query exercises](Scripts%20for%20SQL%20SERVER/Required%20Queries.sql).
4. Explore the [Visual Studio solution](GUI%20Program/GUI%20for%20Database%20Management/tataetos.sln).

## Try a reporting question

Which vehicles have a seatbelt violation, who owns them, and where did the violation occur? Find the seatbelt query in the exercises. Trace the keys back to the diagram and check what happens when one vehicle has two violations. A report of violations can legitimately repeat a vehicle. A count of distinct vehicles needs to account for that.

## Local testing

Use an isolated SQL Server development instance with synthetic records. Inspect the database name and paths before creating the schema. Run individual read queries first. The exercise file also contains inserts, updates and deletes that change the sample data.
