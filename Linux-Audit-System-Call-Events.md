**SPADE**'s Linux Audit Reporter interprets a subset of system calls. The table below summarizes the W3C PROV edge(s), if any, that are generated and the value of the `operation` annotation on the edge(s). Note that some system calls only have an indirect effect (by updating **SPADE**'s internal state).

|System call|PROV edge|Operation|
|---|---|---|
||||
|clone()|_WasInformedBy_|`clone`|
|execve()|_WasInformedBy_|`execve`|
|fork() <br> vfork()|_WasInformedBy_|`fork`|
|setuid() <br> setreuid() <br> setresuid()|_WasInformedBy_|`setuid`|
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
||||
|open()|_Used_<br> __or__ <br> _WasGeneratedBy_|`read` <br> <br> `write`|
|link() <br> symlink()|_Used_ <br> __and__ <br> _WasGeneratedBy_ <br> __and__ <br> _WasDerivedFrom_|`link` <br> <br> `link_read` <br> <br> `link_write`|
|rename()|_Used_ <br> __and__ <br> _WasGeneratedBy_ <br> __and__ <br> _WasDerivedFrom_|`rename` <br> <br> `rename_read` <br> <br> `rename_write`|
||||
|dup() <br> dup2() <br> pipe() <br> pipe2() <br> close()|None|(Interpretation has indirect effect)|