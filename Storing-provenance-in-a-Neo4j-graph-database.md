Storage in the Neo4j graph database can be activated using the **SPADE** controller. A single argument must be provided which is the path in the filesystem where the database is to be created. The database will not be created again if it already exists at the given path. If the path is absolute, it should start with a `/` and will be treated literally. However, if its a relative path, it will be treated relative to the `db` directory in **SPADE** root directory.
The following example illustrates the creation of Neo4j storage:

```
-> add storage Neo4j spade.neo4j
Adding storage Neo4j... done
```

Here, the effective path will become `SPADE_ROOT/db/spade.neo4j`.

---

Storage can be added and removed while the **SPADE** server is running. For example, this will cause the server to stop sending provenance records to the Neo4j database:

```
-> remove storage Neo4j
Shutting down storage Neo4j... done
```