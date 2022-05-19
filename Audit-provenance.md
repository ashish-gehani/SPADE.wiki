### Data Model

The Audit reporter transforms records into an [Open Provenance Model (OPM)](http://openprovenance.org) representation.

The table below outlines the key-value annotations that decorate the OPM elements generated.

|OPM element|Annotation Key|Annotation Value's semantics|Annotation Value's type|Presence|
|---|---|---|---|---|
| | | | | |
|_Agent_| | | | |
| |`uid`|operating system identifier of user that ran the program|unsigned<br>integer|required|
| |`euid`|operating system identifier of effective user of program|unsigned<br>integer|required|
| |`gid`|operating system identifier of user's group when they ran the program|unsigned<br>integer|required|
| |`egid`|operating system identifier of effective group of program|unsigned<br>integer|required|
| |`suid`|saved identifier when program's effective user has changed|unsigned<br>integer|optional|
| |`sgid`|saved identifier when program's effective group has changed|unsigned<br>integer|optional|
| |`fsuid`|program's user identifier for filesystem access checks|unsigned<br>integer|optional|
| |`fsgid`|program's group identifier for filesystem access checks|unsigned<br>integer|optional|
| |`source`|can be one of: <br> `syscall` - if information came from a Linux kernel Audit system call record <br> `/proc` - if information came from Linux's /proc pseudofilesystem|string (as enumerated)|required|
| | | | | |
|_Process_| | | | |
| |`name`|command used to invoke program|string|optional|
| |`pid`|operating system process identifier|integer|required|
| |`ns pid`|operating system process identifier in it's `PID` namespace|integer|optional|
| |`ppid`|parent's process identifier|integer|required|
| |`cwd`|only for process from operation `execve`, current working directory of user (in the shell when they ran the program)|string|optional|
| |`command line`|only for process from operation `execve`, program name and arguments provided|string|optional|
| |`start time`|if known, when the process (or unit) started (in Unix time)|floating<br>point|optional|
| |`seen time`|if `start time` not known, (Unix) time of first event seen from process|floating<br>point|optional|
| |`unit`|only if UBSI<sup>1</sup> used, unique identifier of unit (with `0` denoting the non-unit part of the process)|long<br>integer|optional|
| |`count`|only if UBSI<sup>1</sup> used and `unit`&ne;`0`, number of times entire `unit` loop ran previously|long<br>integer|optional|
| |`iteration`|only if UBSI<sup>1</sup> used and `unit`&ne;`0`, number of times `unit` loop has iterated|long<br>integer|optional|
| |`mount namespace`|operating system `MOUNT` namespace identifier|integer|optional|
| |`user namespace`|operating system `USER` namespace identifier|integer|optional|
| |`net namespace`|operating system `NETWORK` namespace identifier|integer|optional|
| |`pid namespace`|operating system `PID` namespace identifier|integer|optional|
| |`children pid namespace`|operating system children `PID` namespace identifier|integer|optional|
| |`ipc namespace`|operating system `IPC` namespace identifier|integer|optional|
| |`source`|can be one of: <br> `syscall` - if information came from a Linux kernel Audit system call record <br> `/proc` - if information came from Linux's /proc pseudofilesystem <br> `beep` - if information came from UBSI<sup>1</sup>|string (as enumerated)|required|
| | | | | |
|_Artifact_| | | | |
| |`subtype`|can be one of: <br> `memory` - for memory addresses <br> `file`, `link`, `directory`, `block device`, `character device` - for filesystem entities <br> `named pipe`, `unnamed pipe`, `unix socket`, `unix socket pair`, `network socket pair`, `system v message queue`, `system v shared memory`, and `posix message queue` - for inter-process flow <br> `network socket` - for network flows <br> `unknown` - underlying artifact can be of subtype `file`, `link`, `directory`, `block device`, `character device`, `named pipe`, `unnamed pipe`, `unix socket`, `network socket`, `network socket pair`, `unix socket pair`, `system v message queue`, `system v shared memory`, or `posix message queue`|string (as enumerated)|required|
| |`memory address`|only for subtype `memory`, location in memory|integer (in hexadecimal)|optional|
| |`size`|only for subtype `memory`, length of allocated memory|hexadecimal integer|optional|
| |`tgid`|only for subtype `memory`, `unnamed pipe`, `unknown`, `unix socket pair`, or `network socket pair`, group identifier of threads that share memory or file descriptors|integer|optional|
| |`time`|only for subtype `memory`, `unnamed pipe`, 'unknown', `unix socket pair`, or `network socket pair`, start or seen time of group identifier of threads that share memory or file descriptors|floating point|optional|
| |`path`|only for subtype `file`, `named pipe`, `link`, `directory`, `block device`, `character device`, `unix socket`, or `posix message queue`, location in the local filesystem|string|optional|
| |`root path`|only for subtype `file`, `named pipe`, `link`, `directory`, `block device`, `character device`, `unix socket`, or `posix message queue`, root filesystem location|string|optional|
| |`inode`|only for subtype `file`, `named pipe`, `link`, `directory`, `block device`, `character device`, `unix socket`, or `posix message queue`, inode in the local filesystem|string|optional|
| |`permissions`|only for subtype `file`, `link`, `directory`, `block device`, `character device`, `named pipe`, or `unix socket`, filesystem access mode|integer (in octal)|optional|
| |`version`|only for subtype `file`, `link`, `directory`, `block device`, `character device`, `named pipe`, `unnamed pipe`, `memory`, `unix socket`, or `unknown`, how many times it has been written|integer|optional|
| |`epoch`|only for subtype `file`, `link`, `directory`, `block device`, `character device`, `named pipe`, `unnamed pipe`, `unix socket`, `network socket`, or `unknown`, how many times an artifact has been created at specified path|integer|optional|
| |`fd`|only for subtype `unknown`, descriptor used to access file|integer|optional|
| |`read fd`|only for subtype `unnamed pipe`, descriptor used to read pipe|integer|optional|
| |`write fd`|only for subtype `unnamed pipe`, descriptor used to write pipe|integer|optional|
| |`fd 0`|only for subtypes `unix socket pair` and `network socket pair`, descriptor used to access connected socket pair|integer|optional|
| |`fd 1`|only for subtypes `unix socket pair` and `network socket pair`, descriptor used to access connected socket pair|integer|optional|
| |`local address`|only for subtype `network socket`, host from which connection originates|dotted octet|optional|
| |`local port`|only for subtype `network socket`, connection port used at originating host|unsigned<br>short<br>integer|optional|
| |`remote address`|only for subtype `network socket`, host at which connection terminates|dotted octet|optional|
| |`remote port`|only for subtype `network socket`, connection port used at terminating host|unsigned<br>short<br>integer|optional|
| |`protocol`|can be one of: `udp` or `tcp`, only for subtype `network socket`, connection protocol used|string (as enumerated)|optional|
| |`net namespace`|only for subtype `network socket`, operating system `NETWORK` namespace identifier of connection initiator process|integer|optional|
| |`ipc namespace`|only for subtypes `system v message queue`, and `system v shared memory`, operating system `IPC` namespace identifier|integer|optional|
| |`id`|only for subtypes `system v message queue`, and `system v shared memory`, System V resource identifier|integer|optional|
| |`owner uid`|only for subtypes `system v message queue`, and `system v shared memory`, user identifier for owner of System V resource |integer|optional|
| |`owner gid`|only for subtypes `system v message queue`, and `system v shared memory`, group identifier for owner of System V resource |integer|optional|
| |`source`|can be one of: <br> `syscall` - if information came from a Linux kernel Audit system call record <br> `netfilter` - if information came from a Linux kernel Audit network filter record <br> `/proc` - if information came from Linux's /proc pseudofilesystem <br> `beep` - if information came from UBSI<sup>1</sup>|string (as enumerated)|required|
| | | | | |
|_WasControlledBy_| | | | |
| |`operation`|can be one of: <br> `update` - implicit process ownership change <br> `setuid` or `setgid` - explicit process ownership change|string (as enumerated)|optional|
| |`time`|if known, when the event occurred (in Unix time)|floating<br>point|optional|
| |`event id`|if `source` is `syscall`, underlying event's identifier|unsigned<br>integer|optional|
| |`source`|can be one of: <br> `syscall` - if information came from a Linux kernel Audit system call record <br> `/proc` - if information came from Linux's /proc pseudofilesystem|string (as enumerated)|required|
| | | | | |
|_WasTriggeredBy_| | | | |
| |`operation`|can be one of: <br> `fork` - another independent process was created <br> `clone` - another process created with shared state <br> `execve` - child process replaced parent <br> `unknown` - underlying operation can be of type `fork`, `clone`, or `execve` <br> `update` - implicit process ownership change <br> `setuid` or `setgid` - explicit process ownership change <br> `unit` - creation of a UBSI<sup>1</sup> unit (by a program loop) <br> `unit dependency` - dependent unit read memory written by another unit <br> `ptrace` - trace another process <br> `kill` - send signal to another process <br> `setns` - set process namespace <br> `unshare` - dissociate process namespace|string (as enumerated)|optional|
| |`flags`|only for operation `clone`, clone flags|string|optional|
| |`request`|only for operation `ptrace`, can be one of: <br> `PTRACE_POKETEXT` or `PTRACE_POKEDATA` or `PTRACE_POKEUSER` or `PTRACE_SETREGS` or `PTRACE_SETFPREGS` or `PTRACE_SETREGSET` or `PTRACE_SETSIGINFO` or `PTRACE_SETSIGMASK` or `PTRACE_SET_THREAD_AREA` or `PTRACE_SETOPTIONS` - data of tracee modified <br>  __or__ <br> `PTRACE_CONT` or `PTRACE_SYSCALL` or `PTRACE_SINGLESTEP` or `PTRACE_SYSEMU` or `PTRACE_SYSEMU_SINGLESTEP` or `PTRACE_LISTEN` or `PTRACE_KILL` or `PTRACE_INTERRUPT` or `PTRACE_ATTACH` or `PTRACE_DETACH` - execution of tracee modified|string|optional|
| |`signal`|only for operation `kill`, signal sent|integer|optional|
| |`time`|if known, when the event occurred (in Unix time)|floating<br>point|optional|
| |`event id`|if `source` is `syscall`, underlying event's identifier|unsigned<br>integer|optional|
| |`source`|can be one of: <br> `syscall` - if information came from a Linux kernel Audit system call record <br> `/proc` - if information came from Linux's /proc pseudofilesystem <br> `beep` - if information came from UBSI<sup>1</sup>|string (as enumerated)|required|
| | | | | |
|_WasGeneratedBy_| | | | |
| |`operation`|can be one of: <br> `create` - file was created <br> `open` - file was opened for writing <br> `write` - data was transferred to memory, file, or network <br> `send` - data was transferred from process to network <br> `connect` - outgoing network connection was established <br> `truncate` - data at end of file was removed <br> `rename (write)` - to new file, after renaming <br> `link (write)` - to new file, after linking <br> `mmap (write)` - to mapped memory <br> `tee (write)` - data copied to pipe <br> `splice (write)` - data transferred to destination <br> `vmsplice (write)` - data mapped to pipe <br> `chmod` - changed file permissions <br> `mprotect` - changed memory protection <br> `unlink` - file was deleted <br> `close` - file was closed <br> `lseek` - file offset was updated <br> `madvise` - set memory advice <br> `mq_open` - message queue was opened for writing <br> `mq_timedsend` - data was transferred from process to process <br> `mq_unlink` - message queue was deleted <br> `shmget` - shared memory was opened for writing or created <br> `shmat` - shared memory was mapped to process memory address space for writing <br> `shmctl` - shared memory marked for deletion <br> `msgget` - message queue was opened for writing or created <br> `msgsnd` - data was transferred from process to process <br> `msgctl` - message queue marked for deletion |string (as enumerated)|required|
| |`size`|only for operations `truncate`, `tee (write)`, `splice (write)`, `vmsplice (write)`, `write`, `send`, `mq_timedsend`, and `msgsnd`, number of bytes transferred|long<br>integer|optional|
| |`mode`|only for operations `chmod`, `open` and `create`, permissions applied to file|integer (in octal)|optional|
| |`flags`|only for operations `open`, `create`, `shmat`, `msgget`, and `shmget`, status or creation flags|string|optional|
| |`protection`|only for operations `mmap`, and `mprotect`, permissions set for memory location|hexadecimal integer|optional|
| |`offset`|only for system calls `lseek`, `pwrite`, and `pwritev`, offset in the file|long|optional|
| |`whence`|only for system call `lseek`, can be one of: <br> `SEEK_SET` or `SEEK_CUR` or `SEEK_END` or `SEEK_DATA` or `SEEK_HOLE` - directive on how to use the `offset` value for `lseek` system call|string|optional|
| |`advice`|only for system call `madvise`, can be one of: <br> `MADV_NORMAL` or `MADV_RANDOM` or `MADV_SEQUENTIAL` or `MADV_WILLNEED` or `MADV_DONTNEED` or `MADV_FREE` or `MADV_REMOVE` or `MADV_DONTFORK` or `MADV_DOFORK` or `MADV_MERGEABLE` or `MADV_UNMERGEABLE` or `MADV_HUGEPAGE` or `MADV_NOHUGEPAGE` or `MADV_DONTDUMP` or `MADV_DODUMP` or `MADV_WIPEONFORK` or `MADV_KEEPONFORK` or `MADV_HWPOISON` or `MADV_OFFLINE` - advice on memory  use|string|optional|
| |`time`|if known, when the event occurred (in Unix time)|floating<br>point|required|
| |`event id`|if `source` is `syscall`, underlying event's identifier|unsigned<br>integer|required|
| |`source`|can be one of: <br> `syscall` - if information came from a Linux kernel Audit system call record <br> `/proc` - if information came from Linux's /proc pseudofilesystem <br> `beep` - if information came from UBSI<sup>1</sup>|string (as enumerated)|required|
| | | | | |
|_Used_| | | | |
| |`operation`|can be one of: <br> `open` - file was opened for reading <br> `read` - data was transferred from memory, file, or network <br> `recv` - data was transferred from network to process <br> `accept` - incoming network connection was established <br> `rename (read)` - from original file, before renaming <br> `link (read)` - from original file, before linking <br> `mmap (read)` - from mapped file <br> `tee (read)` - data copied from pipe <br> `splice (read)` - data transferred from source <br> `vmsplice (read)` - data mapped from pipe <br> `load` - dynamic library loaded <br> `close` - file was closed <br> `init_module` - module loaded from memory <br> `finit_module` - module loaded from file <br> `mq_open` - message queue was opened for reading <br> `mq_timedreceive` - data was received from process <br> `shmget` - shared memory was opened for reading <br> `shmat` - shared memory was mapped to process memory address space for reading <br> `msgget` - message queue was opened for reading <br> `msgrcv` - data was received from process |string (as enumerated)|required|
| |`size`|only for operations `read`, `tee (read)`, `splice (read)`, `vmsplice (read)`, `recv`, `mq_timedreceive`, and `msgrcv`, number of bytes transferred|long<br>integer|optional|
| |`mode`|only for operation `open`, permissions applied to file|integer (in octal)|optional|
| |`flags`|only for operation `open`, `shmat`, `msgget`, and `shmget` status flags|string|optional|
| |`offset`|only for system calls `pread`, and `preadv`, offset in the file from where bytes were read|long|optional|
| |`time`|if known, when the event occurred (in Unix time)|floating<br>point|required|
| |`event id`|if `source` is `syscall`, underlying event's identifier|unsigned<br>integer|required|
| |`source`|can be one of: <br> `syscall` - if information came from a Linux kernel Audit system call record <br> `/proc` - if information came from Linux's /proc pseudofilesystem <br> `beep` - if information came from UBSI<sup>1</sup>|string (as enumerated)|required|
| | | | | |
|_WasDerivedFrom_| | | | |
| |`operation`|can be one of: <br> `update` - the artifact has been modified <br> `rename` - the same artifact has a new name <br> `link` - a new name can be used to refer to the old artifact <br> `mmap` - a file has been mapped into memory <br> `tee` - data copied between pipes <br> `splice` - data transferred between artifacts |string (as enumerated)|required|
| |`pid`|process that performed the operation|integer|optional|
| |`time`|if known, when the event occurred (in Unix time)|floating<br>point|required|
| |`event id`|if `source` is `syscall`, underlying event's identifier|unsigned<br>integer|required|
| |`source`|can be one of: <br> `syscall` - if information came from a Linux kernel Audit system call record <br>  `netfilter` - if information came from a Linux kernel Audit network filter record <br> `/proc` - if information came from Linux's /proc pseudofilesystem <br> `beep` - if information came from UBSI<sup>1</sup>|string (as enumerated)|required|
| | | | | |

**NOTE**: Though some `operation` values match system call names, the semantics differ. In particular, the interpretation is provenance-oriented. Multiple system calls may map to a single operation value (such as _chmod()_ and _fchmod()_ both reported as `chmod`). Some system calls have an indirect effect (such as _dup()_ resulting in a new file descriptor resolving to the old path during _read()_ and _write()_ calls). The mapping of system calls to OPM edges is outlined [[here|Linux Audit System Call Events]].

<sup>1</sup> Unit-based selective instrumentation (UBSI). For more information, see:
* Hassaan Irshad, Gabriela Ciocarlie, Ashish Gehani, Vinod Yegneswaran, Kyu Lee, Jignesh Patel, Somesh Jha, Yonghwi Kwon, Dongyan Xu, Xiangyu Zhang, **TRACE: Enterprise-Wide Provenance Tracking For Real-Time APT Detection**, _IEEE Transactions on Information Forensics and Security (TIFS)_, 2021. [[PDF]](http://www.csl.sri.com/users/gehani/papers/TIFS-2021.TRACE.pdf)
