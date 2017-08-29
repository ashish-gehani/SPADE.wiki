**SPADE** supports querying via a command line client. The client has a corresponding `analyzer` module in the server called `CommandLine analyzer`, who is responsible for taking queries and providing responses back to the client. In order to start off querying, you first need to add the `analyzer` from the control client using these commands:

```
spade control
add analyzer CommandLine
``` 

**SPADE** supports several types of queries. They are invoked using the query client, which we can now start with the following command:

```
spade query
```

The following will appear:

```
SPADE 3.0 Query Client

Available commands:
	available functions:
		GetVertex(expression [, limit])
		GetEdge(expression [, limit])
		GetChildren(expression [, limit])
		GetParents(expression [, limit])
		GetLineage(expression, maxDepth, direction)
		GetPaths(expression, maxLength)
	expression:
		<constraint_name> [<boolean_operator> <constraint_name> ...]
	constraint creation:
		<constraint_name> = <key> <arithmetic_operator> <value>
	arithmetic operators:	
		= | > | < | >= | <=
	boolean operators:	
		AND | OR	
	direction:	
		a[ncestors] | d[escendants]
	export > <path_to_file_for_next_query>	
	list constraints
	exit
->
```

---

### Creating Constraints ###

Constraints are used to specify different properties of vertices and edges that filter out rows during querying. The general form of creating a constraint looks like this:
```
<constraint_name> = <key> <arithmetic_operator> <value>
```
Where <constraint_name> is the name of constraint you will use for reference while querying, `<key>` is the annotation on a vertex or edge and `<value>` is its corresponding value. The arithmetic operators allowed are five: `= | > | < | >= | <=`.

For example, to find only those vertices or edges with annotation `date = 02-15-1564`, we create a constraint like this:

```
-> constraint1 = date = 02-15-1564
```

Following are some more examples of constraint creation, using various annotations and arithmetic operators:

```
-> c2 = type = Process
-> time_const = avg_time > 1000
-> x = version <= 5
```

Constraints are stored in the system for the lifetime of the client and can be reused in different queries. You can use the `list constraints` command to view all of them. A combination of these constraints is framed as an expression that can be evaluated by the underlying storage(s). Each expression contains one or more constraints, joined together by boolean operators, `AND` or `OR`.


### Finding provenance vertices/edges ###

The `GetVertex` and `GetEdge` functions finds all the provenance vertices/edges that have specific properties. The properties are framed as an expression that can be evaluated by the underlying storage(s). A second optional argument to these functions is `limit`, which limits the number of records in the result.

For example, to query for all vertices that have the annotation `type` equals to `Process`, we use the following commands:

```
-> type_const = type = Process
-> GetVertex(type_const, 1)
Time taken for query: 158 ms
Result: <result here>
````
---

### Finding children and parents ###

The `GetChildren` and `GetParents` functions find the descendants and ancestors up to a distance of one from a given vertex. The expression given as argument to these functions finds the starting vertex whose parents or children are to be searched. For `GetChildren`, it must contain the constraint for annotation `parentVertexHash`, and for `GetParents` it should have `childVertexHash`. Following is an example:

```
-> child_const = parentVertexHash = 9fd2e948b31d0d0cb41259da548deaed
-> GetChildren(child_const)
Time taken for query: 13 ms
Result: <result here>

-> parent_const = childVertexHash = 259de4dae9a54d831d0d0cb29ed418bf
-> GetParents(parent_const, 10)
Time taken for query: 21 ms
Result: <result here>
```

---

### Finding paths between vertices ###

The `GetPaths` function lets the user find all paths between two vertices. 
  * The first argument is the expression specifying source and destination vertices of the path. It should 
    contain two constraints joined together by an `AND`. The first should be `sourceVertexHash` and second 
    should be `destinationVertexHash`, both being the source and the destination vertex identifiers.
  * The second argument specifies the maximum length of path.

The following example illustrates the usage:

```
-> const1 = sourceVertexHash = d2b05ce7777609433f9590717b7cbdf4
-> const2 = destinationVertexHash = 4b05c776095b7cbdf477e3390717d2f9
-> GetPaths(const1 AND const2, 7)
Time taken for query: 219 ms
Result: <result here>
```

---

### Retrieving lineage ###

The `GetLineage` function finds the ancestors or descendants of a specific provenance vertex. 

  * The first argument is the `hash` of the starting or root vertex for the query.
  * The second argument specifies the maximum number of levels of the graph that should be returned.
  * The third argument is (any prefix of) either `ancestors` or `descendants` to indicate whether to return the 
    upstream or downstream subgraph.

The following example illustrates the usage:

```
-> root_const = hash = 79b957b0c706c4b7df457e390731d2f7
-> GetLineage(root_const, 5, d)
Time taken for query: 458 ms
Result: <result here>
```

---


### Exporting results of queries ###

By default, result of a query is printed on the terminal. For storage and analysis purposes, query results can be exported to files in DOT format which can be rendered as images using [Graphviz](http://www.graphviz.org/). The `export` command is used to specify the file path to store the result of the next query:

```
-> export > /tmp/galileo_lineage.dot
-> test_constraint = hash = bbb2000cc6dd443ff155e99937777777
-> GetLineage(test_constraint, 3, a)
Output exported to file /tmp/galileo_lineage.dot
```

---
---

  * [[An illustration of the use of the query command.|Example illustrating provenance querying]]