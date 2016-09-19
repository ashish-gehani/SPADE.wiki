### Data Model

The Audit reporter transforms records into an [Open Provenance Model (OPM)](http://openprovenance.org) representation.

The table below outlines the key-value annotations that decorate the OPM elements generated.

|OPM element|Annotation Key|Annotation Value's semantics|Annotation Value's type|Presence|
|---|---|---|---|---|
||||||
|_Process_|||||
||`name`|command used to invoke program|string|optional|
||`pid`|operating system process identifier|integer|required|
||`ppid`|parent's process identifier|integer|required|
||`uid`|operating system identifier of user that ran the program|unsigned<br>integer|required|
||`euid`|operating system identifier of effective user of program|unsigned<br>integer|required|
||`gid`|operating system identifier of user's group when they ran the program|unsigned<br>integer|required|
||`egid`|operating system identifier of effective group of program|unsigned<br>integer|required|
||`suid`|saved identifier of user that ran the program|unsigned<br>integer|optional|
||`fsuid`|file system identifier of user of the program|unsigned<br>integer|optional|
||`sgid`|saved identifier of user's group when they ran the program|unsigned<br>integer|optional|
||`fsgid`|file system identifier of group of the program|unsigned<br>integer|optional|
||`cwd`|only for process from operation `execve`, current working directory of user (in the shell when they ran the program)|string|optional|
||`commandline`|only for process from operation `execve`, program name and arguments provided|string|optional|
||`start time`|if known, when the process started (in Unix time)|floating<br>point|optional|
||`unit`|only if [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) used, unique identifier of unit (with `0` denoting the non-unit part of the process)|long<br>integer|optional|
||`iteration`|only if [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) used, the current iteration number for the unit loop. Only present on non-zero units|long<br>integer|optional|
||`count`|only if [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) used, this is used to distinguish between two iterations, i and j, of a unit loop; where i=j and all other annotations are equal also|long<br>integer|optional|
||`source`|can be one of: <br> `/dev/audit` - if information came from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
||||||
|_Artifact_|||||
||`path`|only for artifact types `file`, `pipe`, `network`, and `unknown`, location in the local filesystem|string|optional|
||`memory address`|only for artifact type `memory`, location in memory|integer (in hexadecimal)|optional|
||`source address`|only for artifact type `network`, host from which connection originates|dotted octet|optional|
||`source port`|only for artifact type `network`, connection port used at originating host|unsigned<br>short<br>integer|optional|
||`destination address`|only for artifact type `network`, host at which connection terminates|dotted octet|optional|
||`destination port`|only for artifact type `network`, connection port used at terminating host|unsigned<br>short<br>integer|optional|
||`version`|only for artifact types `file`, `pipe`, `memory`, `network`, and `unknown`, how many times it has been written|integer|optional|
||`epoch`|only for artifact types `file`, `pipe`, `network`, and `unknown`, how many times it has been created|integer|optional|
||`subtype`|can be one of: <br> `file` - for filesystem entities <br> `network` - for network flows <br> `memory` - for memory addresses <br> `pipe` - for inter-process flow <br> `unknown` - underlying artifact can be of type `file`, `network`, or `pipe`|string (as enumerated)|required|
||`source`|can be one of: <br> `/dev/audit` - if information came from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
||`size`|only for artifact type `memory`, length of allocated memory|hexadecimal integer|optional|
||`pid`|only for artifact type `memory`, and `pipe` (unnamed pipe), the pid of the process that allocated that memory or created that unnamed pipe|integer|optional|
||
||||||
|_WasTriggeredBy_|||||
||`operation`|can be one of: <br> `fork` - another independent process was created <br> `clone` - another process created with shared state <br> `execve` - child process replaced parent <br> `unknown` - underlying operation can be of type `fork`, `clone`, or `execve` <br> `setuid` - process ownership changed <br> `unit` - creation of a [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) unit (by a program loop)|string (as enumerated)|optional|
||`time`|if known, when the event occurred (in Unix time)|floating<br>point|optional|
||`event id`|if derived from audit, underlying event's identifier|unsigned<br>integer|optional|
||`source`|can be one of: <br> `/dev/audit` - if information came from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
||||||
|_WasGeneratedBy_|||||
||`operation`|can be one of: <br> `create` - file was created <br> `open` - file was opened for writing <br> `write` - data was transferred to memory, file, or network <br> `send` - data was transferred from process to network <br> `connect` - outgoing network connection was established <br> `truncate` - data at end of file was removed <br> `rename_write` - to new file, after renaming <br> `link_write` - to new file, after linking <br> `mmap_write` - to mapped memory <br> `chmod` - changed file permissions <br> `mprotect` - changed memory protection|string (as enumerated)|required|
||`time`|if known, when the event occurred (in Unix time)|floating<br>point|required|
||`event id`|if derived from audit, underlying event's identifier|unsigned<br>integer|required|
||`source`|can be one of: <br> `/dev/audit` - if information came from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
||`size`|only for operations `write` and `send`, the number of bytes transferred|long<br>integer|optional|
||`mode`|only for operation `chmod`, the permissions that were applied|integer (in octal)|optional|
||`protection`|only for operation `mprotect`, protection on the allocated memory|hexadecimal integer|optional|
||||||
|_Used_|||||
||`operation`|can be one of: <br> `open` - file was opened for reading <br> `read` - data was transferred from memory, file, or network <br> `recv` - data was transferred from network to process <br> `accept` - incoming network connection was established <br> `rename_read` - from original file, before renaming <br> `link_read` - from original file, before linking <br> `mmap_read` - from mapped file <br> `load` - dynamic library loaded|string (as enumerated)|required|
||`time`|if known, when the event occurred (in Unix time)|floating<br>point|required|
||`event id`|if derived from audit, underlying event's identifier|unsigned<br>integer|required|
||`source`|can be one of: <br> `/dev/audit` - if information came from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
||`size`|only for operations `read` and `recv`, the number of bytes transferred|long<br>integer|optional|
||||||
|_WasDerivedFrom_|||||
||`operation`|can be one of: <br> `update` - the artifact has been modified <br> `rename` - the same artifact has a new name <br> `link` - a new name can be used to refer to the old artifact <br> `mmap` - a file has been mapped into memory|string (as enumerated)|required|
||`time`|if known, when the event occurred (in Unix time)|floating<br>point|required|
||`event id`|if derived from audit, underlying event's identifier|unsigned<br>integer|required|
||`source`|can be one of: <br> `/dev/audit` - if information came from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
||`pid`|process that performed the operation|integer|optional|
||`protection`|only for operation `mmap`, protection on the allocated memory|hexadecimal integer|optional|
||||||

**NOTE**: Though some `operation` values match system call names, the semantics differ. In particular, the interpretation is provenance-oriented. Multiple system calls may map to a single operation value (such as _chmod()_ and _fchmod()_ both reported as `chmod`). Some system calls have an indirect effect (such as _dup()_ resulting in a new file descriptor resolving to the old path during _read()_ and _write()_ calls). The mapping of system calls to OPM edges is outlined [here](Linux Audit System Call Events).