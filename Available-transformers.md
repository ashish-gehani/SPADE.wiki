**SPADE** includes a set of transformers to rewrite the responses of provenance queries. They are described below.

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

In some cases, it may be preferable to eliminate some of the file artifacts from the provenance graph. For example, particular files, extensions, or subtrees in the filesystem may be deemed of no interest. In such cases, a blacklist can be specified with a regular expression in the **SPADE** configuration `cfg/blacklist.transformer.config`. Any artifact with a filename that matches the expression will be removed from the graph (along with all incident edges).

---

### NoTemp

If a file is only modified by a single process and never read by any other process, it is likely being used for temporary storage. This transformer can be used to eliminate corresponding artifact vertices and edges incident upon them.

---

### NoUnits

When a program is instrumented with [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf), internal loop execution can be interpreted as __unit__ vertices. In the context of workflow analysis, it may be preferable to abstract away the units. This transformer does this by merging all unit vertices with that of the containing process.

---

### NoMemory

When [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) is used, inter-unit communication may occur through memory addresses that are depicted as artifact vertices in the provenance graph. If this level of detail is not needed, this transformer can be used to abstract away the flows through memory addresses. In particular, memory artifact vertices and the edges representing reads to and from them are eliminated.

---

### BEEP

This transformer composes several others in a specific order. It can be used to provide results that match those produced by [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf). The order of the transformers it uses (along with arguments) is defined in two files: 1) `cfg/beep.forwardsearch.transformers.config`, when the query is for descendants, and 2) `cfg/beep.backwardsearch.transformers.config`, when the query is for ancestors. The BEEP transformer automatically decides which set of transformers to use depending on the query.