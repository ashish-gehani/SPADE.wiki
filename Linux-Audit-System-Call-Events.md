**SPADE**'s Linux Audit Reporter interprets a subset of system calls. The table below summarizes the OPM edge(s), if any, that are generated and the value of the `operation` annotation on the edge(s). Note that some system calls only have an indirect effect (by updating **SPADE**'s internal state).

|System call|OPM edge|Operation|
|---|---|---|
| | | |
|clone()|_WasTriggeredBy_|`clone` <br> __or__ <br> `fork`|
|fork() <br> vfork()|_WasTriggeredBy_|`fork`|
|setuid() <br> setreuid() <br> setresuid() <br> setfsuid()|_WasTriggeredBy_|`setuid`|
|setgid() <br> setregid() <br> setresgid() <br> setfsgid()|_WasTriggeredBy_|`setgid`|
|setns()|_WasTriggeredBy_|`setns`|
|unshare()|_WasTriggeredBy_|`unshare`|
|exit() <br> exit_group()|_WasTriggeredBy_|`exit`|
|kill()*|_WasTriggeredBy_|`unit` <br> __or__ <br> `unit dependency` <br> __or__ <br> `kill`|
|ptrace()|_WasTriggeredBy_|`ptrace`|
| | | |
|accept() <br> accept4()|_Used_|`accept`|
|preadv() <br> pread() <br> read() <br> readv()|_Used_|`read`|
|mq_timedreceive()|_Used_|`mq_timedreceive`|
|recvfrom() <br> recvmsg()|_Used_|`recv`|
|init_module() <br> finit_module()|_Used_|`init_module` <br> `finit_module`|
|msgrcv()|_Used_|`msgrcv`|
| | | |
|creat()|_WasGeneratedBy_|`create`|
|chmod() <br> fchmod() <br> fchmodat()|_WasGeneratedBy_|`chmod`|
|connect()|_WasGeneratedBy_|`connect`|
|ftruncate() <br> truncate()|_WasGeneratedBy_|`truncate`|
|mprotect()|_WasGeneratedBy_|`mprotect`|
|sendto() <br> sendmsg()|_WasGeneratedBy_|`send`|
|unlink() <br> unlinkat()|_WasGeneratedBy_|`unlink`|
|mq_unlink()|_WasGeneratedBy_|`mq_unlink`|
|lseek()|_WasGeneratedBy_|`lseek`|
|madvise()|_WasGeneratedBy_|`madvise`|
|mq_timedsend()|_WasGeneratedBy_|`mq_timedsend`|
|shmctl()|_WasGeneratedBy_|`shmctl`|
|msgsnd()|_WasGeneratedBy_|`msgsnd`|
|msgctl()|_WasGeneratedBy_|`msgctl`|
| | | |
|execve()|_Used_<br> <br>_WasTriggeredBy_|`load` <br> <br>`execve`|
|close()|_Used_ <br> __or__ <br> _WasGeneratedBy_|`close`|
|link() <br> linkat() <br> symlink() <br> symlinkat()|_Used_ <br> __and__ <br> _WasGeneratedBy_ <br> __and__ <br> _WasDerivedFrom_|`link (read)` <br> <br> `link (write)` <br> <br> `link`|
|tee()|_Used_ <br> __and__ <br> _WasGeneratedBy_ <br> __and__ <br> _WasDerivedFrom_|`tee (read)` <br> <br> `tee (write)` <br> <br> `tee`|
|splice()|_Used_ <br> __and__ <br> _WasGeneratedBy_ <br> __and__ <br> _WasDerivedFrom_|`splice (read)` <br> <br> `splice (write)` <br> <br> `splice`|
|vmsplice()|_Used_ <br> __or__ <br> _WasGeneratedBy_|`vmsplice (read)` <br> <br> `vmsplice (write)`|
|mmap()|_Used_<br> __and__ <br> _WasGeneratedBy_ <br> __and__ <br> _WasDerivedFrom_|`mmap (read)` <br> <br> `mmap (write)` <br> <br> `mmap`|
|open() <br> openat()|_Used_<br> __or__ <br> _WasGeneratedBy_|`open` <br> <br> `open`/`create`|
|mq_open()|_Used_<br> __or__ <br> _WasGeneratedBy_|`mq_open` <br> <br> `mq_open`/`create`|
|shmget()|_Used_<br> __or__ <br> _WasGeneratedBy_|`shmget`|
|shmat()|_Used_<br> __or__ <br> _WasGeneratedBy_|`shmat`|
|msgget()|_Used_<br> __or__ <br> _WasGeneratedBy_|`msgget`|
|pwritev() <br> pwrite() <br> write() <br> writev()|_WasGeneratedBy_ <br> __and__ <br> _WasDerivedFrom_|`write` <br> <br> `update`|
|rename() <br> renameat()|_Used_ <br> __and__ <br> _WasGeneratedBy_ <br> __and__ <br> _WasDerivedFrom_|`rename (read)` <br> <br> `rename (write)` <br> <br> `rename`|
| | | |
|bind() <br> dup() <br> dup2() <br> dup3() <br> mknod() <br> mknodat() <br> pipe() <br> pipe2() <br> socket() <br> fcntl() <br> socketpair() <br> pivot_root() <br> chroot() <br> chdir() <br> fchdir()|None|(Interpretation has indirect effect)|

*[UBSI](http://www.csl.sri.com/users/gehani/papers/TIFS-2021.TRACE.pdf) signals are translated into unit events.