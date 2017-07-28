### Data Model

The Audit reporter transforms records into an [Open Provenance Model (OPM)](http://openprovenance.org) representation.

The table below outlines the key-value annotations that decorate the OPM elements generated.

|OPM element|Annotation Key|Annotation Value's semantics|Annotation Value's type|Presence|
|---|---|---|---|---|
| | | | | |
|_Agent_*| | | | |
| |`uid`|operating system identifier of user that ran the program|unsigned<br>integer|required|
| |`euid`|operating system identifier of effective user of program|unsigned<br>integer|required|
| |`gid`|operating system identifier of user's group when they ran the program|unsigned<br>integer|required|
| |`egid`|operating system identifier of effective group of program|unsigned<br>integer|required|
| |`suid`|saved identifier when program's effective user has changed|unsigned<br>integer|optional|
| |`sgid`|saved identifier when program's effective group has changed|unsigned<br>integer|optional|
| |`fsuid`|program's user identifier for filesystem access checks|unsigned<br>integer|optional|
| |`fsgid`|program's group identifier for filesystem access checks|unsigned<br>integer|optional|
| |`source`|can be one of: <br> `syscall` - if information came from a system call event from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem|string (as enumerated)|required|
| | | | | |
|_Process_| | | | |
| |`name`|command used to invoke program|string|optional|
| |`pid`|operating system process identifier|integer|required|
| |`ppid`|parent's process identifier|integer|required|
| |`cwd`|only for process from operation `execve`, current working directory of user (in the shell when they ran the program)|string|optional|
| |`command line`|only for process from operation `execve`, program name and arguments provided|string|optional|
| |`start time`|if known, when the process started (in Unix time). If [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) unit then refers to the start time of the unit|floating<br>point|optional|
| |`unit`|only if [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) used, unique identifier of unit (with `0` denoting the non-unit part of the process)|long<br>integer|optional|
| |`count`|only if [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) used and `unit`&ne;`0`, number of times entire `unit` loop ran previously|long<br>integer|optional|
| |`iteration`|only if [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) used and `unit`&ne;`0`, number of times `unit` loop has iterated|long<br>integer|optional|
| |`source`|can be one of: <br> `syscall` - if information came from a system call event from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
| | | | | |
|_Artifact_| | | | |
| |`subtype`|can be one of: <br> `memory` - for memory addresses <br> `file` - for filesystem entities <br> `named pipe`, `unnamed pipe`, and `unix socket` - for inter-process flow <br> `network socket` - for network flows <br> `unknown` - underlying artifact can be of subtype `file`, `named pipe`, `unnamed pipe`, `unix socket`, or `network socket`|string (as enumerated)|required|
| |`memory address`|only for subtype `memory`, location in memory|integer (in hexadecimal)|optional|
| |`size`|only for subtype `memory`, length of allocated memory|hexadecimal integer|optional|
| |`pid`|only for subtype `named pipe`, `unnamed pipe`, or `unknown`, process that created the artifact|integer|optional|
| |`tgid`|only for subtype `memory`, thread group id for threads sharing memory|integer|optional|
| |`path`|only for subtype `file`, `named pipe`, or `unix socket`, location in the local filesystem|string|optional|
| |`permissions`|only for subtype `file`, `named pipe`, or `unix socket`, existing permissions in the file system for the artifact|integer (in octal)|optional|
| |`version`|only for subtype `file`, `named pipe`, `unnamed pipe`, `memory`, `unix socket`, or `unknown`, how many times it has been written|integer|optional|
| |`epoch`|only for subtype `file`, `named pipe`, `unnamed pipe`, `unix socket`, `network socket`, or `unknown`, how many times an artifact has been created at specified path|integer|optional|
| |`fd`|only for subtype `unknown`, descriptor used to access file|integer|optional|
| |`read fd`|only for subtype `unnamed pipe`, descriptor used to read pipe|integer|optional|
| |`write fd`|only for subtype `unnamed pipe`, descriptor used to write pipe|integer|optional|
| |`local address`|only for subtype `network socket`, host from which connection originates|dotted octet|optional|
| |`local port`|only for subtype `network socket`, connection port used at originating host|unsigned<br>short<br>integer|optional|
| |`remote address`|only for subtype `network socket`, host at which connection terminates|dotted octet|optional|
| |`remote port`|only for subtype `network socket`, connection port used at terminating host|unsigned<br>short<br>integer|optional|
| |`protocol`|can be one of: `udp` or `tcp`, only for subtype `network socket`, connection protocol used|string (as enumerated)|optional|
| |`time`|present if `source` is `netfilter`, the time of the netfilter packet event|floating<br>point|optional|
| |`source`|can be one of: <br> `syscall` - if information came from a system call event from the Linux kernel's Audit subsystem <br> `netfilter` - if information came from a netfilter packet event from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
| | | | | |
|_WasControlledBy_**| | | | |
| |`operation`|can be one of: <br> `setuid` or `setgid` - process ownership changed|string (as enumerated)|optional|
| |`time`|if known, when the event occurred (in Unix time)|floating<br>point|optional|
| |`event id`|if `source` is `syscall`, underlying event's identifier|unsigned<br>integer|optional|
| |`source`|can be one of: <br> `syscall` - if information came from a system call event from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem|string (as enumerated)|required|
| | | | | |
|_WasTriggeredBy_| | | | |
| |`operation`|can be one of: <br> `fork` - another independent process was created <br> `clone` - another process created with shared state <br> `execve` - child process replaced parent <br> `unknown` - underlying operation can be of type `fork`, `clone`, or `execve` <br> `setuid` or `setgid` - process ownership changed <br> `unit` - creation of a [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) unit (by a program loop) <br> `unit dependency` - a [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) unit read a memory location written previously by another [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf) unit|string (as enumerated)|optional|
| |`time`|if known, when the event occurred (in Unix time)|floating<br>point|optional|
| |`event id`|if `source` is `syscall`, underlying event's identifier|unsigned<br>integer|optional|
| |`source`|can be one of: <br> `syscall` - if information came from a system call event from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
| | | | | |
|_WasGeneratedBy_| | | | |
| |`operation`|can be one of: <br> `create` - file was created <br> `open` - file was opened for writing <br> `write` - data was transferred to memory, file, or network <br> `send` - data was transferred from process to network <br> `connect` - outgoing network connection was established <br> `truncate` - data at end of file was removed <br> `rename (write)` - to new file, after renaming <br> `link (write)` - to new file, after linking <br> `mmap (write)` - to mapped memory <br> `chmod` - changed file permissions <br> `mprotect` - changed memory protection <br> `unlink` - file was deleted <br> `close` - file descriptor was closed|string (as enumerated)|required|
| |`size`|only for operations `write` and `send`, number of bytes transferred|long<br>integer|optional|
| |`mode`|only for operations `chmod`, `open` and `create`, permissions applied to file|integer (in octal)|optional|
| |`flags`|only for operations `open`, and `create`, flags passed in system call as mentioned in open(2) manpage. Example: `O_TRUNCATE\|O_RDWR`|string|optional|
| |`protection`|only for operations `mmap`, and `mprotect`, permissions set for memory location|hexadecimal integer|optional|
| |`offset`|only for system calls `pwrite`, and `pwritev`, offset in the file where bytes were written|long|optional|
| |`time`|if known, when the event occurred (in Unix time)|floating<br>point|required|
| |`event id`|if `source` is `syscall`, underlying event's identifier|unsigned<br>integer|required|
| |`source`|can be one of: <br> `syscall` - if information came from a system call event from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
| | | | | |
|_Used_| | | | |
| |`operation`|can be one of: <br> `open` - file was opened for reading <br> `read` - data was transferred from memory, file, or network <br> `recv` - data was transferred from network to process <br> `accept` - incoming network connection was established <br> `rename (read)` - from original file, before renaming <br> `link (read)` - from original file, before linking <br> `mmap (read)` - from mapped file <br> `load` - dynamic library loaded <br> `close` - file descriptor was closed|string (as enumerated)|required|
| |`size`|only for operations `read` and `recv`, number of bytes transferred|long<br>integer|optional|
| |`mode`|only for operation `open`, permissions applied to file|integer (in octal)|optional|
| |`offset`|only for system calls `pread`, and `preadv`, offset in the file from where bytes were read|long|optional|
| |`time`|if known, when the event occurred (in Unix time)|floating<br>point|required|
| |`event id`|if `source` is `syscall`, underlying event's identifier|unsigned<br>integer|required|
| |`source`|can be one of: <br> `syscall` - if information came from a system call event from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
| | | | | |
|_WasDerivedFrom_| | | | |
| |`operation`|can be one of: <br> `update` - the artifact has been modified <br> `rename` - the same artifact has a new name <br> `link` - a new name can be used to refer to the old artifact <br> `mmap` - a file has been mapped into memory|string (as enumerated)|required|
| |`pid`|process that performed the operation|integer|optional|
| |`time`|if known, when the event occurred (in Unix time)|floating<br>point|required|
| |`event id`|if `source` is `syscall`, underlying event's identifier|unsigned<br>integer|required|
| |`source`|can be one of: <br> `syscall` - if information came from a system call event from the Linux kernel's Audit subsystem <br> `netfilter` - if information came from a netfilter packet event from the Linux kernel's Audit subsystem <br> `/proc` - if information was extracted from Linux's /proc pseudofilesystem <br> `beep` - if information came from [BEEP](http://cobweb.cs.uga.edu/~kyuhlee/publications/ndss13.pdf)|string (as enumerated)|required|
| | | | | |

*If agents enabled then all annotations listed for _Agent_ are included in _Process_.

**Only if agents are enabled.

**NOTE**: Though some `operation` values match system call names, the semantics differ. In particular, the interpretation is provenance-oriented. Multiple system calls may map to a single operation value (such as _chmod()_ and _fchmod()_ both reported as `chmod`). Some system calls have an indirect effect (such as _dup()_ resulting in a new file descriptor resolving to the old path during _read()_ and _write()_ calls). The mapping of system calls to OPM edges is outlined [[here|Linux Audit System Call Events]].