An SQL storage can be added to **SPADE** using the controller, allowing provenance records to be sent to a relational database. The configuration is loaded from `cfg/spade.storage.<database>.config`. An entry from the file can be overridden by passing `<key>=<value>` as an argument when adding the storage in the controller. If the username or password are not defined, the string literal `null` should be used.

### H2 ###

**SPADE** includes the [H2](https://www.h2database.com) embedded SQL library. The following command can be used in the **SPADE** controller to store provenance in an H2 SQL database:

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

To use **SPADE** with [PostgreSQL 13](https://www.postgresql.org), the database must be installed, started, and configured. These steps can be effected by running:

```
bin/storage/PostgreSQL/manage-service.sh install
```
When this is done, a database `spadedb` is created by user `spade`.

To store provenance in a PostgreSQL database `spade_pg`, modify the value for the key `database` in `cfg/spade.storage.PostgreSQL.config`. `bin/storage/PostgreSQL/manage-service.sh install` will create the database with this name. The database `spade_pg` can then be specified in the **SPADE** controller with:

```
-> add storage PostgreSQL database=spade_pg
Adding storage PostgreSQL... done
```

#### Configuration File ####

Note that the username and password are not provided when adding the storage in the **SPADE** controller. They are automatically loaded from the configuration file `cfg/spade.storage.PostgreSQL.config`. This is the default version of the file:

```
driver=org.postgresql.Driver
protocol=jdbc:postgresql
host=localhost
port=5432
database=spadedb
username=spade
password=12345
buffer=1000
# WARNING: Enabling reset can delete existing provenance data at startup.
# Before starting SPADE, check cfg/spade.client.Control.config. A saved
# reset option in an add storage command can override this setting.
reset=false
secondaryIndexes=false
fetch=100
```

The following command will cause **SPADE** to stop sending provenance records to the PostgreSQL database:

```
-> remove storage PostgreSQL
Shutting down storage PostgreSQL... done
```

---

### Quickstep ###

To use **SPADE** with [Quickstep](https://quickstep.cs.wisc.edu), the database server must be installed and running. This can be effected with:

```
bin/manage-quickstep.sh install
```
After Quickstep is installed, the database can be started in the background with:

```
bin/manage-quickstep.sh start --path /tmp/quickstep-database
```

The command above creates the directory `/tmp/quickstep-database` if it does not exist and starts the server on port `3000`, by default. If the directory `/tmp/quickstep-database` already exists, it must a directory that was previously created by Quickstep.

To store provenance in a Quickstep database, use this in the **SPADE** controller:

```
-> add storage Quickstep
Adding storage Quickstep... done
```

This will connect the **SPADE** Kernel to the Quickstep database specified in the configuration file `cfg/spade.storage.Quickstep.config`. In particular, the database needs to be running on the host `serverIP` at port `serverPort` specified.

Reset is disabled by default. Before starting **SPADE**, check `cfg/spade.client.Control.config`. A saved `add storage` command with `reset=true` can override the default and delete existing provenance data.

The following command will cause **SPADE** to stop sending provenance records to the Quickstep database:

```
-> remove storage Quickstep
Shutting down storage Quickstep... done
```
