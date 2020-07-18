### Activating support for querying ###

**SPADE** allows stored provenance to be queried with a command line client. Support for this can be activated in the **SPADE** Kernel using the controller:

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

Help for the query client can be printed using the command:

```
help [ all | control | constraint | graph | env ] 
```

The SPADE storage that is to be queried can be specified using the command:

```
set storage <storage class name>
```

Alternatively, a default can set in `cfg/spade.client.CommandLine.config`.

To query the configured Postgres relational database: 
```
set storage PostgreSQL
```

To query the configured Neo4j graph database:
```
set storage Neo4j
```

Querying can then commence using the commands described [here](https://github.com/ashish-gehani/SPADE/blob/master/src/spade/query/quickgrail/README.md).

Use `exit` to leave the query client.

When the query client is started it reads the query commands in the file `cfg/spade.client.CommandLine.config` and tries to execute them first. Also, when the query client is properly exited the current query environment state is saved to the file `cfg/spade.client.CommandLine.config`, by overwriting it, in the form of query commands so that state is automatically restored when query client is started again. Query environment state involves the storage, environment variables, and etc. when query client is exited.

---

### Specifying query constraints ###

_Constraints_ are used to define the properties of vertices and edges that are retrieved during querying. Each constraint has the form:
```
<constraint_name> = [ not ] "<key>" <comparison_operator> '<value>' [ and|or [ not ] "<key>" <comparison_operator> '<value>' ]*
```
where `<constraint_name>` is a label that allows the constraint to be referenced in queries and must start with `%`; `<key>` specifies an annotation name; `<comparison_operator>` defines the relationship that must hold with the specified `<value>`. The operators supported are `==`, `!=`, `>`, `<`, `>=`, `<=`, and `like` (for pattern matching).

For example, this constraint will match graph elements that contain a `pid` annotation with a value of `1`.

```
-> %init_process = "pid" == '1'
```

This constraint will match elements that contain the annotation `name` and a value that ends with `fox`:

```
-> %name_ends_with_fox = "name" like '%fox'
```

This constraint matches elements that have an annotation `event id` with a value in the numeric range that starts at `1000` and ends at `2000`:

```
-> %events_1k_to_2k = "event id" >= '1000' and "event id" <= '2000'
```

Currently defined constraints can be viewed with:

```
-> list constraints
```

The expression that a constraint is currently bound to can seen with:
```
-> dump <constraint_name>
```

For example, the constraint `%init_process` (defined above) can be seen with:
```
-> dump %init_process
(pid == 1)
```

---

### Environment variables ###

These are predefined variables which can be used in place of certain parameters for other query commands. At the moment, there are only two environment variables supported: a) `maxDepth`, and b) `limit`.

All supported environment variables can be listed using the command:

```
list env
```

If the parameter `maxDepth` for path and lineage queries is not defined then the environment variable `maxDepth` is looked up to get the value for that parameter.

If the parameter `limit` for limit query is not defined then the environment variable `limit` is looked up to get the value for that parameter.

The environment variables can be set, unset, and printed using the commands:

```
-> env set maxDepth 10   # Setting the value 10 for the variable maxDepth
OK

-> env set limit 20      # Setting the value 20 for the variable limit
OK

-> env unset maxDepth    # Removes the value 10 (set above) for the variable maxDepth
OK

-> env print limit       # Prints the value 20 for the variable limit
20

-> env print maxDepth    # Prints UNSET because the value for maxDepth was unset above
UNSET
```
---

### Finding vertices or edges ###

The `getVertex` and `getEdge` functions find all the provenance vertices or edges, respectively, in a particular graph that have specific properties. The properties are framed as an expression that can be evaluated by the underlying storage(s). If a constraint is not specified, all vertices or edges in the graph will be returned.

For example, this will find vertices that have an annotation with key `type` and value `Process`:

```
-> %only_processes = "type" == 'Process'
-> $all_processes = $base.getVertex(%only_processes)
```

`$base` is a special variable that represents the entire graph.

To retrieve at most `10` such vertices, use:

```
-> $ten_processes = $all_processes.limit(10)
```

---

### Finding parents or children ###

`getNeighbor` finds the immediate ancestors or descendants of a set of vertices in a given graph. It takes two arguments:

  * a graph variable/expression that defines a set of initial vertices, and
  * `ancestors` to find parents, or `descendants` to find children.

For example, to find all the processes (and threads) created by `firefox` in the global `$base` graph:

```
-> %firefox_constraint = "name" == 'firefox'
-> $firefox_vertices = $base.getVertex(%firefox_constraint)
-> $firefox_children = $base.getNeighbor($firefox_vertices, 'descendants')
```

---

### Finding all paths between vertices ###

`getPath` finds all paths between vertices. It take variable number of arguments:
  * first argument must be a graph variable/expression specifying the set of source vertices,
  * second argument must be a graph variable/expression to specify the set of destination vertices,
  * the maximum length of a path from the vertices in the first argument to the second argument, and
  * optionally, second and third argument repeated `n` number of times with a different set of vertices and different maximum length of paths.

For example, all paths of length at most `7` from vertices with `firefox` (as the value of their `name` key) to the vertices with `/etc/passwd` (as the value of their `path` key):

```
-> %source_constraint = "name" == 'firefox'
-> $sources = $base.getVertex(%source_constraint)
-> %destination_constraint = "path" == '/etc/passwd'
-> $destinations = $base.getVertex(%destination_constraint)
-> $paths = $base.getPath($sources, $destinations, 7)
```

Another example to show the usage of variable arguments is given below:

```
-> $paths = $base.getPath($first, $second, 10, $third, 11, $fourth)
```

In the example above, a path is found (if any) between the vertices in `$first`, and `$fourth` graphs through the vertices in `$second`, and `$third` graphs. Specifically, a path from `$first` to `$second` of maximum length `10` then a path from `$second` to `$third` of maximum length `11` and then `$third` to `$fourth` where maximum length is taken from the environment variable `maxDepth`.

---

### Retrieving lineage ###

`getLineage` finds the ancestors or descendants of given vertices. It takes three arguments:

  * a graph variable/expression specifying the sources of the lineage.
  * an optional natural number specifying the maximum number of levels that should be retrieved. If not specified then the environment variable `maxDepth` is used.
  * (any prefix of) either `ancestors`, `descendants` or `both`. It indicates the direction of traversal.

For example, this query will find `5` levels of descendants, starting from the vertices with `firefox` as their `name`:

```
-> %firefox_constraint = "name" == 'firefox'
-> $initial_vertices = $base.getVertex(%firefox_constraint)
-> $lineage = $base.getLineage($initial_vertices, 5, 'ancestors')
```

---

### Exporting results ###

Each query response is displayed in the client. To export one to a file, run this command before issuing the query:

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