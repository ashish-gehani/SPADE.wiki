**SPADE**'s Linux Audit Reporter interprets a subset of system calls. The table below summarizes the OPM edge(s), if any, that are generated and the value of the `operation` annotation on the edge(s). Note that some system calls only have an indirect effect (by updating **SPADE**'s internal state).

|System call|OPM edge|Operation|
|---|---|---|
||||
|clone()|_WasTriggeredBy_|`clone`|
|execve()|_Used_<br> __or__/__and__ <br>_WasTriggeredBy_|`load`<br> __or__ <br>`execve`|
|fork() <br> vfork()|_WasTriggeredBy_|`fork`|
|setuid() <br> setreuid() <br> setresuid()|_WasTriggeredBy_|`setuid`|
||||
|accept() <br> accept4()|_Used_|`accept`|
|read() <br> readv() <br> pread64()|_Used_|`read`|
|recvfrom() <br> recvmsg()|_Used_|`recvfrom`|
||||
|chmod() <br> fchmod()|_WasGeneratedBy_|`chmod`|
|connect()|_WasGeneratedBy_|`connect`|
|write() <br> writev() <br> pwrite64()|_WasGeneratedBy_|`write`|
|sendto() <br> sendmsg()|_WasGeneratedBy_|`sendto`|
|truncate() <br> ftruncate()|_WasGeneratedBy_|`truncate`|
|mprotect()|_WasGeneratedBy_|`mprotect`|
||||
|open()|_Used_<br> __or__ <br> _WasGeneratedBy_|`open` <br> <br> `open`/`create`|
|link() <br> symlink()|_Used_ <br> __and__ <br> _WasGeneratedBy_ <br> __and__ <br> _WasDerivedFrom_|`link_read` <br> <br> `link_write` <br> <br> `link`|
|rename()|_Used_ <br> __and__ <br> _WasGeneratedBy_ <br> __and__ <br> _WasDerivedFrom_|`rename_read` <br> <br> `rename_write` <br> <br> `rename`|
|mmap()|_Used_<br> __and__ <br> _WasGeneratedBy_ <br> __and__ <br> _WasDerivedFrom_|`mmap_read` <br> <br> `mmap_write` <br> <br> `mmap`|
||||
|dup() <br> dup2() <br> pipe() <br> pipe2() <br> close()|None|(Interpretation has indirect effect)|