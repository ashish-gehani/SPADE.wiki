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

The `getNeighbor` function find the immediate descendants or ancestors of vertices in a given graph with respect to a subject graph. The expression provided as the first argument defines starting vertices, whose parents or children will be retrieved. An example that gets all the processes that were created by the `firefox` process i.e. the `descendants` of a vertex whose `name` is `firefox`:

```
-> %firefox_constraint = "name" == 'firefox'
-> $firefox_vertices = $base.getVertex(%firefox_constraint)
-> $firefox_children_vertices = $base.getNeighbor($firefox_vertices, 'descendants')
```

---

### Finding all paths between vertices ###

The `getPath` function lets the user find all paths between two vertices. 
  * The first argument is the expression specifying the source of the path.
  * The second argument is the expression specifying the destination of the path.
  * The third argument specifies the maximum length of path.

For example, this will find all paths of length at most `7` from vertex with `firefox` as its `name` to the vertex with `/etc/passwd` as its `path`:

```
-> %source_constraint = "name" == 'firefox'
-> %destination_constraint = "path" == '/etc/passwd'
-> $source_vertices = $base.getVertex(%source_constraint)
-> $destination_vertices = $base.getVertex(%destination_constraint)
-> $paths = $base.getPath($source_vertices, $destination_vertices, 7)
```

---

### Retrieving lineage ###

The `getLineage` function finds the ancestors or descendants of given vertices. 

  * The first argument is the expression specifying the source of the lineage.
  * The second argument specifies the maximum number of levels of the graph that should be returned.
  * The third argument is (any prefix of) either `ancestors`, `descendants` or `both`, used to indicate the direction of traversal.

For example, this query will find `5` levels of descendants, starting from the vertex with `firefox` as its `name`:

```
-> %root_constraint = "name" == 'firefox'
-> $root_vertices = $base.getVertex(%root_constraint)
-> $lineage = $base.getLineage($root_vertices, 5, 'ancestors')
```

---

### Exporting results ###

The result of all queries are displayed in the client. However, the result any query can be exported to a file by first executing the following command:

```
-> export > /tmp/will_write_result_of_next_command_here
```

A graph can also be exported in [Graphviz](http://www.graphviz.org/) DOT format. For example:

```
-> %test_constraint = "name" == 'galileo'
-> $test_vertices = $base.getVertex(%test_constraint)
-> export > /tmp/galileo.dot
-> visualize force $test_vertices
Output exported to file /tmp/galileo.dot
```

---

  * [[An illustration of the use of the query command.|Example illustrating provenance querying]]