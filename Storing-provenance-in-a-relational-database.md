An SQL storage can be added to **SPADE** using the controller, allowing provenance records to be sent to a relational database. The configuration arguments are loaded from `cfg/spade.storage.<database>.config`, or could be overriden through the command line in the form of space-separated key-value pair. If the username or password are not defined, the string literal `null` should be used.

### H2 ###

**SPADE** includes the H2 embedded SQL library. The following command can be used in the **SPADE** controller to store provenance in an H2 SQL database:

```
-> add storage H2 database=/tmp/sql/spade.sql_db databasePassword=null
Adding storage H2... done
```

This will create `/tmp/spade.sql_db` in the filesystem if it does not exist, or use the existing database if it has previously been created. The username for connecting to this database will be loaded from the config file, and no password will be used.

The following command will cause **SPADE** to stop sending provenance records to the H2 database:

```
-> remove storage H2
Shutting down storage H2... done
```

---

### PostgreSQL ###

To use **SPADE** with PostgresSQL, the database must be installed and running. This could be done by executing the script `bin/installPostgres`. After successful execution of this script, PostgreSQL is installed and started, and a database `spadedb` is created by the user `spade`. The following command can be used in the **SPADE** controller to store provenance in a PostrgreSQL database:

```
-> add storage PostgreSQL database=spade_pg
Adding storage PostgreSQL... done
```
This will create a database `spade_pg` if it does not exist, or use the existing database if it has previously been created. 

#### Configuration File ####
Notice that the username and password are not provided through the command line here. They are automatically loaded from the configuration file `cfg/spade.storage.PostgreSQL.config` which looks like this:
```
databaseDriver = org.postgresql.Driver
databaseURLPrefix = jdbc:postgresql://localhost:5432/
database = spadedb
databaseUsername = spade
databasePassword = 12345
reportingEnabled = false
bulkUpload = true
setPrimaryKey = false
buildSecondaryIndexes = false
globalTxSize = 1000
```
You can override the parameters in the config file by providing arguments from the command line. The default configuration uses bulk copying, assuming that the database is local with an authorized account for access. To use a remote database, change `bulkUpload` to `false`. In case bulk copying is disabled, the insert operations are batched into transactions of size `globalTxSize`. For data insertions to take effect immediately, set `globalTxSize` to `1`.

The following command will cause **SPADE** to stop sending provenance records to the PostgreSQL database:

```
-> remove storage PostgreSQL
Shutting down storage PostgreSQL... done
```