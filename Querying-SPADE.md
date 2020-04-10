### Activating support for querying ###

**SPADE** supports querying provenance with a command line client. Support for this can be activated in the **SPADE** Kernel using the controller:

```
-> add analyzer CommandLine
Adding analyzer CommandLine... done
```

---

### Starting the query client ###

**SPADE** supports several types of queries. They are invoked using the query client, which is started with the following command (from within the `SPADE/bin` directory):

```
spade query
```

The following will appear:

```
SPADE 3.0 Query Client
->
```

Before you start querying, you have to specify the underlying SPADE storage to consult. Use the following command:
```
set storage <storage class name>
```
The storage can also be set by writing the storage class name to the file `cfg/spade.client.CommandLine.config`. This file is read when query client is started to set the storage automatically.

For example, 
```
set storage PostgreSQL
```
Doing the above also writes the storage class name to the file `cfg/spade.client.CommandLine.config`.

Now you can starting sending queries, using the following commands inside the query client:
```
Available commands:
	functions:
		GetVertex(expression [, limit])
		GetEdge(expression [, limit])
		GetChildren(expression [, limit])
		GetParents(expression [, limit])
		GetLineage(expression, maxDepth, direction)
		GetPaths(expression, maxLength)
	expression:
		<constraint_name> [<boolean_operator> <constraint_name> ...]
	constraint creation:
		<constraint_name> : <key> <comparison_operator> <value>
	comparison operators:
		= | > | < | >= | <=
	boolean operators:	
		AND | OR	
	direction:	
		a[ncestors] | d[escendants]
	export > <path_to_file_for_next_query>	
	list constraints
	exit

```

---

### Specifying query constraints ###

_Constraints_ are used to define the properties of vertices and edges that are retrieved during querying. Each constraint has the form:
```
<constraint_name> = [ not ] "<key>" <comparison_operator> '<value>' [ and|or [ not ] "<key>" <comparison_operator> '<value>' ]*
```
where `<constraint_name>` is a label that allows the constraint to be referenced in queries and must be prefixed by `%`; `<key>` specifies an an annotation key; `<comparison_operator>` defines the relationship that must hold between the specified `<value>` and the value of any annotation with a matching `<key>`. The comparison operators allowed are `==`, `!=`, `>`, `<`, `>=`, `<=`, and `like`.

For example, this constraint will limit vertices and edges to ones with annotation `"pid" == '1'`:

```
-> %init_process = "pid" == '1'
```

Other examples:

```
-> %name_ends_with_constraint = "name" like '%fox' # To get all names which end with fox
-> %event_id_constraint = "event id" >= '1000' and "event id" <= '2000' # To get all events between 1000 and 2000
```

All constraints can be viewed using the following command:

```
-> list predicate
```

A single constraint can be viewed using the following command:
```
-> dump <constraint_name>
```
---

### Finding vertices or edges ###

The `getVertex` and `getEdge` functions find all the provenance vertices or edges, respectively, in the subject graph that have specific properties. The properties are framed as an expression that can be evaluated by the underlying storage(s). If no constraint is specified then all vertices or edges are returned in the subject graph.

For example, to find at most `10` vertices that have an annotation with key `type` and value `Process`, use the following:

```
-> %type_constraint = "type" == 'Process'
-> $all_processes = $base.getVertex(%type_constraint)
-> $ten_processes = $all_processes.limit(10)
```

---

### Finding children or parents ###

The `GetChildren` and `GetParents` functions find the immediate descendants or ancestors, respectively, of a given vertex. The expression provided as an argument defines starting vertex, whose parents or children will be retrieved. For `GetChildren`, a constraint for annotation `parentVertexHash` must be provided; for `GetParents`, the constraint must specify the annotation `childVertexHash`. For example:

```
-> child_constraint : parentVertexHash = 9fd2e948b31d0d0cb41259da548deaed
-> GetChildren(child_constraint)
Time taken for query: 13 ms
```

To limit the number of elements returned, an optional second argument can be provided. In this example, the number of parents is limited to `10`:

```
-> parent_constraint : childVertexHash = 259de4dae9a54d831d0d0cb29ed418bf
-> GetParents(parent_constraint, 10)
Time taken for query: 21 ms
```

---

### Finding all paths between vertices ###

The `GetPaths` function lets the user find all paths between two vertices. 
  * The first argument is the expression specifying the source and destination vertices of the path. It should 
    contain two constraints joined together by an `AND`. The first should have an annotation key `sourceVertexHash` and the
    second should have key `destinationVertexHash`. The annotation values should be the source or destination vertex
    identifiers, respectively.
  * The second argument specifies the maximum length of path.

For example, this will find all paths of length at most `7` from vertex with hash `d2b05ce7777609433f9590717b7cbdf4` to the vertex with hash `4b05c776095b7cbdf477e3390717d2f9`:

```
-> source_constraint : sourceVertexHash = d2b05ce7777609433f9590717b7cbdf4
-> destination_constraint : destinationVertexHash = 4b05c776095b7cbdf477e3390717d2f9
-> GetPaths(source_constraint AND destination_constraint, 7)
Time taken for query: 219 ms
```

---

### Retrieving lineage ###

The `GetLineage` function finds the ancestors or descendants of a specific vertex. 

  * The first argument is the `hash` of the starting vertex for the query.
  * The second argument specifies the maximum number of levels of the graph that should be returned.
  * The third argument is (any prefix of) either `ancestors` or `descendants`, used to indicate the direction of traversal.

For example, this query will find `5` levels of descendants, starting from the vertex with hash `79b957b0c706c4b7df457e390731d2f7`:

```
-> root_constraint : hash = 79b957b0c706c4b7df457e390731d2f7
-> GetLineage(root_constraint, 5, d)
Time taken for query: 458 ms
```

---

### Exporting results ###

The result of a query is displayed in the client. However, it can also be exported in [Graphviz](http://www.graphviz.org/) DOT format. The `export` command specifies the file in which to store the result of the next query. For example:

```
-> export > /tmp/galileo_lineage.dot
-> test_constraint : hash = bbb2000cc6dd443ff155e99937777777
-> GetLineage(test_constraint, 3, a)
Output exported to file /tmp/galileo_lineage.dot
```

---

  * [[An illustration of the use of the query command.|Example illustrating provenance querying]]