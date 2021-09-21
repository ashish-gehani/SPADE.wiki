**SPADE**'s CDM Storage translates OPM relations from the Audit Reporter into CDM events. The table below summarizes the audited system calls and corresponding CDM events emitted.

|System call|CDM event|
|---|---|
| | |
|clone()|EVENT_CLONE <br> or <br> EVENT_FORK|
|fork() <br> vfork()|EVENT_FORK|
|setuid() <br> setreuid() <br> setresuid() <br> setfsuid() <br> setgid() <br> setregid() <br> setresgid() <br> setfsgid()|EVENT_CHANGE_PRINCIPAL|
|exit() <br> exit_group()|EVENT_EXIT|
|ptrace()|EVENT_MODIFY_PROCESS|
|accept() <br> accept4()|EVENT_ACCEPT|
|pread() <br> preadv() <br> read() <br> readv()|EVENT_READ|
|recvfrom() <br> recvmsg()|EVENT_RECVMSG|
|chmod() <br> fchmod() <br> fchmodat()|EVENT_MODIFY_FILE_ATTRIBUTES|
|connect()|EVENT_CONNECT|
|ftruncate() <br> truncate()|EVENT_TRUNCATE|
|mprotect()|EVENT_MPROTECT|
|madvise()|EVENT_OTHER|
|sendto() <br> sendmsg()|EVENT_SENDMSG|
|unlink() <br> unlinkat()|EVENT_UNLINK|
|close()|EVENT_CLOSE|
|execve()|EVENT_EXECUTE <br> and <br> EVENT_LOADLIBRARY|
|link() <br> linkat() <br> symlink() <br> symlinkat()|EVENT_LINK|
|mmap()|EVENT_MMAP|
|open() <br> openat()|EVENT_OPEN <br> or <br> EVENT_CREATE_OBJECT|
|creat()|EVENT_CREATE_OBJECT|
|pwrite() <br> pwritev() <br> write() <br> writev()|EVENT_WRITE <br> and <br> EVENT_UPDATE|
|lseek()|EVENT_LSEEK|
|rename() <br> renameat()|EVENT_RENAME|
|tee()|EVENT_TEE|
|splice()|EVENT_SPLICE|
|vmsplice()|EVENT_VMSPLICE|
|init_module()|EVENT_INIT_MODULE|
|finit_module()|EVENT_FINIT_MODULE|
|kill()*|EVENT_UNIT <br> or <br> EVENT_SIGNAL|
|bind() <br> dup() <br> dup2() <br> dup3() <br> mknod() <br> mknodat() <br> pipe() <br> pipe2() <br> socket() <br> fcntl() <br> socketpair()|None**|

*[UBSI](http://www.csl.sri.com/users/gehani/papers/TIFS-2021.TRACE.pdf) signals are translated into unit events.

**Interpretation has indirect effect.

