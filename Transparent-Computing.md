### Provenance Data Model

This page describes data generated using **SPADE** configured with the Linux Audit Reporter and OPM2ProvTC Filter.

The table below outlines the key-value annotations that decorate the W3C PROV elements generated.

The data can be serialized in a variety of formats (including Neo4j, SQL, and Graphviz).

|PROV element|Annotation Key|Annotation Value's semantics|
|---|---|---|
||||
|_Activity_|||
||`programName`|command used to invoke program|
||`pid`|operating system process identifier|
||`ppid`|parent's process identifier|
||`uid`|operating system identifier of user that ran the program|
||`group`|operating system identifier of user's group when they ran the program|
||`source`|can be one of: <br> `/dev/audit` - if information came from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem|
||`cwd`|current working directory of user (in the shell when they ran the program)|
||`commandLine`|program name and arguments provided|
||`unit`|outputted only when `units` argument for Audit reporter is set to true and BEEP audit log is used. On each loop of a BEEP instrumented binary a new unit is created and this annotation is the iteration number of a loop|
||||
|_Entity_|||
||`path`|location in the local filesystem|
||`sourceAddress`|only for entity type `network`, host from which connection originates|
||`sourcePort`|only for entity type `network`, connection port used at originating host|
||`destinationAddress`|only for entity type `network`, host at which connection terminates|
||`destinationPort`|only for entity type `network`, connection port used at terminating host|
||`hasVersion`|for entity type `file`, how many times it has been written since being opened|
||`entityType`|can be one of: <br> `file` - for filesystem entities <br> `network` - for network flows <br> `memory` - for memory addresses|
||`memory address`|for entity type `memory`, the memory address in hex|
||||
|_WasInformedBy_|||
||`operation`|can be one of: <br> `fork` - another independent process was created <br> `clone` - another process created with shared state <br> `execve` - child process replaced parent <br> `setuid` - process ownership changed <br> `unit` - a new unit vertex for the process i.e. another loop iteration in a BEEP instrumented binary|
||`time`|when the event occurred|
||||
|_WasGeneratedBy_|||
||`operation`|can be one of: <br> `write` - data was transferred from process to file or network <br> `send` - data was transferred from process to network <br> `connect` - outgoing network connection was established <br> `truncate` - data at end of file was removed <br> `chmod` - process changed file's permissions <br> `rename_newpath` - for edges from process to the new path of the renamed entity <br> `link_newpath` - for edges from process to the new path of linked entity|
||`time`|when the event occurred|
||`size`|only for operations `write` and `send`, the number of bytes transferred|
||`permissions`|only for operation `chmod`, the permissions that were applied|
||||
|_Used_|||
||`operation`|can be one of: <br> `read` - data was transferred from file or network to process <br> `recv` - data was transferred from network to process <br> `accept` - incoming network connection was established <br> `rename_oldpath` - for edges from process to the entity that was renamed <br> `link_oldpath` - for edges from process to the entity that was linked|
||`time`|when the event occurred|
||`size`|only for operations `read` and `recv`, the number of bytes transferred|
||||
|_WasDerivedFrom_|||
||`operation`|can be one of: <br> `update` - the entity has been modified <br> `rename` - the same entity has a new name <br> `link` - a new name can be used to refer to the old entity|
||`time`|when the event occurred|
||||

**NOTE**: Though operation values resemble system call names, the semantics are different. In particular, they are provenance-oriented, with multiple calls mapped to a single operation value (such as _chmod()_ and _fchmod()_ both reported as `chmod`), and system calls interpreted in the provenance context (such as _dup()_ resulting in a new file descriptor resolving to the old path during _read()_ and _write()_ calls).