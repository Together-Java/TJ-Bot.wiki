## Common Issues

- [Checksum Mismatch](#checksum-mismatch)
  - [Why this happens](#checksum-mismatch)
  - [Fixing Checksum Mismatch (Local Only)](#fixing-checksum-mismatch-local-only)


## Rule of Thumb

Once a Flyway migration has been applied:
- Do not edit the SQL file
- Create a new migration instead

## Checksum Mismatch

### Checksum mismatch error in logs

![image](https://github.com/Together-Java/TJ-Bot/assets/61616007/e01d6cc7-8399-4e4c-8da1-b6b43ef05195)

> TL;DR
Flyway migrations are immutable once applied. If you modify an already-applied SQL script during local development, Flyway will fail with a checksum mismatch. This guide explains why that happens and how to safely reset your **local DB state**.

Flyway thinks you have changed the existing migration files, why?

When the application is launched for the first time, Flyway applies all migration files and stores their checksums in
`flyway_schema_history`.

On every subsequent launch, Flyway recalculates the checksum for each migration file and compares it with the stored value
to ensure that already-applied migrations have not changed.

If you modify an applied migration file and run the application again, Flyway detects the mismatch and fails fast with a
checksum error.

### flyway_schema_history table after successful migration
![image](https://github.com/Together-Java/TJ-Bot/assets/61616007/f47961ce-452f-4a5c-a650-fed924ad4f2f)


Now under normal circumstances, once changes are made to production environment you would have to add a new SQL script for any new changes.

During local development, requirements can change frequently.  
If a migration has not yet been **merged or deployed**, it is reasonable to update the same migration file instead of creating
multiple incremental migrations on a single branch.


### Initially applied migration file

<img width="777" height="181" alt="image" src="https://github.com/user-attachments/assets/83bb27d8-52e5-4c65-9e22-cb220f564ed4" />

### Newly added changes in same migration file

<img width="918" height="282" alt="image" src="https://github.com/user-attachments/assets/85a0b165-8807-43db-80ab-dfabb14a75d3" />


## Fixing Checksum Mismatch (Local Only)

> Important  
> The steps in this guide are **ONLY for local development**.  
> Never delete entries from `flyway_schema_history` in production databases.

* change directory to your application folder from root of project

    `cd /application/`

* you should see the database file
    <img width="1313" height="62" alt="image" src="https://github.com/user-attachments/assets/44086a62-0d51-4628-9fa9-7308f4561d1f" />

* use sqlite3 to open interactive shell
    `sqlite3 <database_file_name>.db`

* check flyway_schema table

    `SELECT * FROM flyway_schema_history`

* Drop the problematic schema(script that you added during local development)

    `DELETE FROM flyway_schema_history WHERE version = <VERSION_NUMBER_OF_APPLIED_SCHEMA>`


> NOTE  
> At this point, Flyway no longer knows that the migration was applied, but the database schema still reflects those changes.
> You must manually drop any tables or columns introduced by that migration to fully revert the database state.


After this, Flyway will treat the migration as new and apply it again using the updated SQL.