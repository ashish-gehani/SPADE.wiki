**SPADE**'s CDM Storage translates OPM relations from the Audit Reporter into CDM events. The table below summarizes the audited system calls and corresponding CDM events emitted.

|System call|CDM event|
|---|---|
| | |
|clone()|EVENT_CLONE / EVENT_FORK|
|fork() <br> vfork()|EVENT_FORK|
|setuid() <br> setreuid() <br> setresuid()|EVENT_CHANGE_PRINCIPAL|
|exit() <br> exit_group()|EVENT_EXIT|
|accept() <br> accept4()|EVENT_ACCEPT|
|pread() <br> preadv() <br> read() <br> readv()|EVENT_READ|
|recvfrom() <br> recvmsg()|EVENT_RECVMSG|
|chmod() <br> fchmod() <br> fchmodat()|EVENT_MODIFY_FILE_ATTRIBUTES|
|connect()|EVENT_CONNECT|
|ftruncate() <br> truncate()|EVENT_TRUNCATE|
|mprotect()|EVENT_MPROTECT|
|sendto() <br> sendmsg()|EVENT_SENDMSG|
|unlink() <br> unlinkat()|EVENT_UNLINK|
|close()|EVENT_CLOSE|
|execve()|EVENT_EXECUTE|
|link() <br> linkat() <br> symlink() <br> symlinkat()|EVENT_LINK|
|mmap()|EVENT_MMAP|
|open() <br> openat() <br> creat()|EVENT_OPEN|
|pwrite() <br> pwritev() <br> write() <br> writev()|EVENT_WRITE|
|rename() <br> renameat()|EVENT_RENAME|
|bind() <br> dup() <br> dup2() <br> dup3() <br> mknod() <br> mknodat() <br> pipe() <br> pipe2() <br> socket()|None*|

*Interpretation has indirect effect