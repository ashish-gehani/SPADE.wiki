Storage in the [Neo4j](https://neo4j.com/neo4j-graph-database/) graph database can be activated using the **SPADE** controller. The default configuration arguments are loaded from `cfg/spade.storage.Neo4j.config` and could be overriden in the form of key-value pairs through the command line. `neo4jDataDirectory` is the filesystem location relative to which the value of `database` is resolved. The database is created if it does not exist, or where it is to be retrieved from if it has previously been created. Here is an example below:

```
-> add storage Neo4j neo4jDataDirectory=lib/neo4j-community-3.4.4/data database=spade.graph_db
Adding storage Neo4j... done
```

The command above would create the database at the filesystem location `lib/neo4j-community-3.4.4/data/databases/spade.graph_db` according to Neo4j (version 3.4.4) convention.

---

Storage can be added and removed while the **SPADE** server is running. For example, this will cause the server to stop sending provenance records to the Neo4j database:

```
-> remove storage Neo4j
Shutting down storage Neo4j... done
```