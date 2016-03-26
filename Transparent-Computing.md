### Provenance Data Model

This page describes data generated using **SPADE** configured with the Linux Audit Reporter and OPM2ProvTC Filter.

The table below outlines the key-value annotations that decorate the W3C PROV elements generated.

The data can be serialized in a variety of formats (including PROV-N/O, Neo4j, SQL, and Graphviz).

|PROV element|Annotation Key|Annotation Value's semantics|Annotation Value's type|Presence|
|---|---|---|---|---|
||||||
|_Activity_|||||
||`programName`|command used to invoke program|string|required|
||`pid`|operating system process identifier|integer|required|
||`ppid`|parent's process identifier|integer|required|
||`uid`|operating system identifier of user that ran the program|unsigned<br>integer|required|
||`euid`|operating system identifier of effective user of program|unsigned<br>integer|required|
||`group`|operating system identifier of user's group when they ran the program|unsigned<br>integer|required|
||`egid`|operating system identifier of effective group of program|unsigned<br>integer|required|
||`currentDirectory`|only for activity from operation `execve`, current working directory of user (in the shell when they ran the program)|string|optional|
||`commandLine`|only for activity from operation `execve`, program name and arguments provided|string|optional|
||`startTime`|if known, when the activity started (in Unix time)|floating<br>point|optional|
||`unit`|only if [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) used, unique identifier of unit (with `0` denoting denoting the non-unit part of the process)|long<br>integer|optional|
||`source`|can be one of: <br> `/dev/audit` - if information came from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
||||||
|_Entity_|||||
||`path`|only for entity types `file`, `pipe` and `unknown`, location in the local filesystem|string|optional|
||`memoryAddress`|only for entity type `memory`, location in memory|integer (in hexadecimal)|optional|
||`sourceAddress`|only for entity type `network`, host from which connection originates|dotted octet|optional|
||`sourcePort`|only for entity type `network`, connection port used at originating host|unsigned<br>short<br>integer|optional|
||`destinationAddress`|only for entity type `network`, host at which connection terminates|dotted octet|optional|
||`destinationPort`|only for entity type `network`, connection port used at terminating host|unsigned<br>short<br>integer|optional|
||`hasVersion`|only for entity types `file`, `pipe`, `memory` and `unknown`, how many times it has been written|integer|optional|
||`entityType`|can be one of: <br> `file` - for filesystem entities <br> `network` - for network flows <br> `memory` - for memory addresses <br> `pipe` - for inter-process flow <br> `unknown` - underlying entity can be of type `file`, `network`, or `pipe`|string (as enumerated)|required|
||`source`|can be one of: <br> `/dev/audit` - if information came from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
||||||
|_WasInformedBy_|||||
||`operation`|can be one of: <br> `fork` - another independent process was created <br> `clone` - another process created with shared state <br> `execve` - child process replaced parent <br> `setuid` - process ownership changed <br> `unit` - creation of a [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) unit (by a program loop)|string (as enumerated)|optional|
||`time`|if known, when the event occurred (in Unix time)|floating<br>point|optional|
||`eventId`|if derived from audit, underlying event's identifier|unsigned<br>integer|optional|
||`source`|can be one of: <br> `/dev/audit` - if information came from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
||||||
|_WasGeneratedBy_|||||
||`operation`|can be one of: <br> `write` - data was transferred to memory, file, or network <br> `send` - data was transferred from process to network <br> `connect` - outgoing network connection was established <br> `truncate` - data at end of file was removed <br> `chmod` - process changed file's permissions <br> `rename_write` - to new file, after renaming <br> `link_write` - to new file, after linking|string (as enumerated)|required|
||`time`|if known, when the event occurred (in Unix time)|floating<br>point|required|
||`eventId`|if derived from audit, underlying event's identifier|unsigned<br>integer|required|
||`source`|can be one of: <br> `/dev/audit` - if information came from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
||`size`|only for operations `write` and `send`, the number of bytes transferred|long<br>integer|optional|
||`permissions`|only for operation `chmod`, the permissions that were applied|integer (in octal)|optional|
||||||
|_Used_|||||
||`operation`|can be one of: <br> `read` - data was transferred from memory, file, or network <br> `recv` - data was transferred from network to process <br> `accept` - incoming network connection was established <br> `rename_read` - from original file, before renaming <br> `link_read` - from original file, before linking|string (as enumerated)|required|
||`time`|if known, when the event occurred (in Unix time)|floating<br>point|required|
||`eventId`|if derived from audit, underlying event's identifier|unsigned<br>integer|required|
||`source`|can be one of: <br> `/dev/audit` - if information came from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
||`size`|only for operations `read` and `recv`, the number of bytes transferred|long<br>integer|optional|
||||||
|_WasDerivedFrom_|||||
||`operation`|can be one of: <br> `update` - the entity has been modified <br> `rename` - the same entity has a new name <br> `link` - a new name can be used to refer to the old entity|string (as enumerated)|required|
||`time`|if known, when the event occurred (in Unix time)|floating<br>point|required|
||`eventId`|if derived from audit, underlying event's identifier|unsigned<br>integer|required|
||`source`|can be one of: <br> `/dev/audit` - if information came from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
||`pid`|process that performed the operation|integer|required|
||||||

**NOTE**: Though some `operation` values match system call names, the semantics differ. In particular, the interpretation is provenance-oriented. Multiple system calls may map to a single operation value (such as _chmod()_ and _fchmod()_ both reported as `chmod`). Some system calls have an indirect effect (such as _dup()_ resulting in a new file descriptor resolving to the old path during _read()_ and _write()_ calls). The mapping of system calls to PROV edges is outlined [here](Linux Audit System Call Events).