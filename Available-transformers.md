**SPADE** includes a set of transformers to rewrite the responses of provenance queries. They are described below.

---

### NoAnnotations

This transformer is used to remove any annotation either on a vertex or on an edge. The transformer can be used in the following three ways:

```
-> add transformer NoAnnotations 1 annotation1,annotation2,annotation3
Adding transformer NoAnnotations... done
```

```
-> add transformer NoAnnotations 1 /tmp/one_annotation_per_line.txt
Adding transformer NoAnnotations... done
```

```
-> add transformer NoAnnotations 1
Adding transformer NoAnnotations... done
```

The last example doesn't take any arguments and reads the annotations specified in the `cfg/spade.transformer.NoAnnotations.config` file.

---

### BeforeAfterHorizon

Given a descendant lineage graph for vertex X, this transformer removes all the edges and vertices which happened before the vertex X. And same for an ancestor lineage graph on vertex except that in this case it removes all edges and vertices which happened after the vertex X. So, the queried vertex is the horizon and anything after it or before it is removed depending on the type of the lineage. This transformer can be used as follow:

```
-> add transformer BeforeAfterHorizon 1 event id
adding transformer BeforeAfterHorizon... done
```

In the example above `event id` is the name of the annotation used to order events.

---

### NoVersions

When a file is repeatedly written by a process, a corresponding number of artifact vertices (with different `version` numbers) appear in the provenance graph. This transformer combines all versions of the file into a single one and removes the `version` annotation.

---

### MergeIO

When a process repeatedly reads (or writes, respectively) a file, a corresponding number of edges are created. In the context of dependency analysis, a single edge suffices. This transformer merges all read (or write, respectively) edges into a single one representing the flow of data from (or to, respectively) the file.

---

### SimpleForks

When a child process (after a __fork__ or __clone__ call) is replaced by another process (via an __execve__ call), the intermediate process is eliminated from the graph. In particular, "parent ---fork/clone---> intermediate ---execve---> child" is replaced by "parent ---fork/clone---> child".

---

### Blacklist

In some cases, it may be preferable to eliminate some of the file artifacts from the provenance graph. For example, particular files, extensions, or subtrees in the filesystem may be deemed of no interest. In such cases, a blacklist can be specified in the **SPADE** configuration `cfg/spade.transformer.Blacklist.config`. Any artifact with a filename that matches the expression will be removed from the graph (along with all incident edges).

---

### NoEphemeralWrites

If a file is only modified by a single process and never read by any other process, the writes are deemed ephemeral. This transformer eliminates all such __ephemeral writes__ from the provenance graph.

---

### NoEphemeralReads

If a file is only read by a single process and never modified by any other process, the reads are deemed ephemeral. In general, ephemeral reads are of interest. In the special case that the reads are from "garbage" files (such as applications' predefined temporary files), it may be preferable to eliminate them from the graph. This transformer supports the read elimination, using a list of garbage files specified in the **SPADE** configuration `cfg/spade.transformer.NoEphemeralReads.config`. This transformer takes one optional argument which should equal `true`. If `true` is passed as an argument then the transformer checks for ephemeral reads on only the files that match any of the regex in `cfg/spade.transformer.NoEphemeralReads.config` otherwise it checks for ephemeral reads on all files. This transformer can be added as follows:

```
-> add transformer NoEphemeralReads 1 true
Adding transformer NoEphemeralReads... done
```

---

### Prune

A query response graph may contain portions that are not of interest. For example, it may be preferable to ignore the provenance of the sudo command when returning that of a file created by the program that was executed via sudo. This transformer takes an expression framed over the annotations on vertices. It will __prune__ the subgraphs that flows to or from all matching vertices (with the direction automatically determined by query that gave rise to the response graph). This transformer can be added as follows where `name:sudo` tells it to prune descendents or ancestors (depending on the dig query) of the all vertices with name `sudo`:

```
-> add transformer Prune 1 name:sudo
Adding transformer Prune... done
```

---

### LastName

A file may be renamed or linked to, allowing it to subsequently be referred to by a new name. This transformer can be used to retain the write edge from the process that performed the rename or link operation to the new artifact, while eliminating the analogous read edge from the old artifact and the edge between the old and new artifacts. This simplifies the provenance to reflect only the last name of an artifact.

---

### NoUnits

When a program is instrumented with BEEP<sup>1</sup>, internal loop execution can be interpreted as __unit__ vertices. In the context of workflow analysis, it may be preferable to abstract away the units. This transformer does this by merging all unit vertices with that of the containing process.

---

### NoMemory

When BEEP<sup>1</sup> is used, inter-unit communication may occur through memory addresses that are depicted as artifact vertices in the provenance graph. If this level of detail is not needed, this transformer can be used to abstract away the flows through memory addresses. In particular, memory artifact vertices and the edges representing reads to and from them are eliminated.

---

### BEEP

This transformer composes several others in a specific order. It can be used to provide results that match those produced by BEEP<sup>1</sup>. Different transformations must be performed, depending on whether an ancestor or descendant lineage query was executed. The specific transformers, arguments, and order used for each type of query are defined in **SPADE**'s configuration file `cfg/spade.transformer.BEEP.config`. The file is divided into two sections one for ancestors query and the other for descendants query. This transformer automatically determines which configuration to use based on the query that gave rise to the response graph being processed.

---

<sup>1</sup><sub></sub>Kyu Hyung Lee, Xiangyu Zhang, and Dongyan Xu, High accuracy attack provenance via binary-based execution partition, 20th Network and Distributed System Security Symposium, 2013.