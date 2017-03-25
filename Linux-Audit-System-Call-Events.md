**SPADE**'s Linux Audit Reporter interprets a subset of system calls. The table below summarizes the OPM edge(s), if any, that are generated and the value of the `operation` annotation on the edge(s). Note that some system calls only have an indirect effect (by updating **SPADE**'s internal state).

|System call|OPM edge|Operation|
|---|---|---|
| | | |
| clone() |_WasControlledBy_<br> __and__ <br>_WasTriggeredBy_|<br> <br> `clone`/`fork`|
|fork() <br> vfork()|_WasControlledBy_<br> __and__ <br>_WasTriggeredBy_|<br> <br> `fork`|
|setuid() <br> setreuid() <br> setresuid()|_WasControlledBy_<br> __and__ <br>_WasTriggeredBy_|`setuid` <br> <br> `setuid`|
|exit() <br> exit_group()|_WasTriggeredBy_|`exit`|
| | | |
|accept() <br> accept4()|_Used_|`accept`|
|preadv() <br> pread() <br> read() <br> readv()|_Used_|`read`|
|recvfrom() <br> recvmsg()|_Used_|`recv`|
| | | |
|chmod() <br> fchmod() <br> fchmodat()|_WasGeneratedBy_|`chmod`|
|connect()|_WasGeneratedBy_|`connect`|
|ftruncate() <br> truncate()|_WasGeneratedBy_|`truncate`|
|mprotect()|_WasGeneratedBy_|`mprotect`|
|sendto() <br> sendmsg()|_WasGeneratedBy_|`send`|
|unlink() <br> unlinkat()|_WasGeneratedBy_|`unlink`|
| | | |
|close()|_Used_ <br> __or__ <br> _WasGeneratedBy_|`close`|
|execve()|_WasControlledBy_<br> __and__ <br>_Used_<br> __and__ <br>_WasTriggeredBy_|<br> <br> `load` <br> <br>`execve`|
|kill()|_WasTriggeredBy_ <br> __or__ <br> _Used_ <br> __or__ <br> _WasGeneratedBy_|`unit` <br> <br> `read` <br> <br> `write`|
|link() <br> linkat() <br> symlink() <br> symlinkat()|_Used_ <br> __and__ <br> _WasGeneratedBy_ <br> __and__ <br> _WasDerivedFrom_|`link_read` <br> <br> `link_write` <br> <br> `link`|
|mmap()|_Used_<br> __and__ <br> _WasGeneratedBy_ <br> __and__ <br> _WasDerivedFrom_|`mmap_read` <br> <br> `mmap_write` <br> <br> `mmap`|
|open() <br> openat() <br> creat()|_Used_<br> __or__ <br> _WasGeneratedBy_|`open` <br> <br> `open`/`create`|
|pwritev() <br> pwrite() <br> write() <br> writev()|_WasGeneratedBy_ <br> __or__ <br> _WasDerivedFrom_|`write` <br> <br> `update`|
|rename() <br> renameat()|_Used_ <br> __and__ <br> _WasGeneratedBy_ <br> __and__ <br> _WasDerivedFrom_|`rename_read` <br> <br> `rename_write` <br> <br> `rename`|
| | | |
|bind() <br> dup() <br> dup2() <br> dup3() <br> mknod() <br> mknodat() <br> pipe() <br> pipe2() <br> socket()|None|(Interpretation has indirect effect)|