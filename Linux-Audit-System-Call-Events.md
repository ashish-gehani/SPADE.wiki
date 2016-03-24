|System call|PROV edge|Operation|
|---|---|---|
||||
|fork() <br> vfork() <br> clone() <br> execve()|WasInformedBy|fork|
|open()|WasGeneratedBy <br> or <br> Used|write <br> or <br> read|
|link() <br> symlink()|Used <br> WasGeneratedBy <br> WasDerivedFrom|link <br> link_read <br> link_write|
|rename()|Used <br> WasGeneratedBy <br> WasDerivedFrom|rename <br> rename_read <br> rename_write|
|setuid() <br> setreuid() <br> setresuid()|WasInformedBy|setuid|
|truncate() <br> ftruncate()|WasGeneratedBy|truncate|
|chmod() <br> fchmod()|WasGeneratedBy|chmod|
|connect()|WasGeneratedBy|connect|
|accept() <br> accept4()|Used|accept|
|write() <br> writev() <br> pwrite64()|WasGeneratedBy|write|
|sendto() <br> sendmsg()|WasGeneratedBy|sendto|
|read() <br> readv() <br> pread64()|Used|read|
|recvfrom() <br> recvmsg()|Used|recvfrom|
|dup() <br> dup2() <br> pipe() <br> pipe2() <br> close()|None (Used for housekeeping)||

