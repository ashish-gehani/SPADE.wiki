A SQL storage can be added to **SPADE** using the controller, allowing provenance records to be sent to a relational database. Note that 3 arguments must be provided when adding the storage: _\<database path\>_, _\<username\>_, and _\<password\>_. When adding the storage using the controller, these arguments are separated by spaces. If the username or password are not defined, the string literal `null` should be used. A relative path will result in a database stored in **SPADE**'s `db` subdirectory.

### H2 ###

**SPADE** includes the H2 embedded SQL library. The following command can be used in the **SPADE** controller to store provenance in an H2 SQL database:

```
-> add storage H2 /tmp/sql/spade.sql_db sa null
Adding storage H2... done
```

This will create `/tmp/sql/spade.sql_db` in the filesystem if it does not exist, or use the existing database if it has previously been created. The username for connecting to this database will be `sa` and no password will be used.

The following command will cause **SPADE** to stop sending provenance records to the H2 database:

```
-> remove storage H2
Shutting down storage H2... done
```

---

### PostgreSQL ###

To use **SPADE** with PostgresSQL, the database must be installed and running. This could be done by executing the script `bin/installPostgres`. After successful execution of this script, PostgreSQL is installed and started, and a database `spadedb` is created by the user `spade`. The following command can be used in the **SPADE** controller to store provenance in a PostrgreSQL database:

```
-> add storage PostgreSQL spade_pg john_doe 12345
Adding storage PostgreSQL... done
```
This will create a database at `db/spade_pg` in the **SPADE** directory if it does not exist, or use the existing database if it has previously been created. The username and password for connecting to this database will be `john_doe` and `12345`.

The following command will cause **SPADE** to stop sending provenance records to the PostgreSQL database:

```
-> remove storage PostgreSQL
Shutting down storage PostgreSQL... done
```