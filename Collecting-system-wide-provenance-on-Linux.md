The Audit reporter collects provenance from across the operating system using the Linux kernel's audit event stream of system calls.

This reporter is built automatically when **SPADE**'s top-level `make` command is issued.

Before this reporter can be used, the below commands must be run. These commands only need to be executed once after **SPADE** is compiled. (**Note**: This will allow a normal user to configure and access the audit stream.)

The first command allows users to configure the audit rules needed to generate the provenance graph. 
The next two commands grant users access to the audit stream:

```
sudo chmod ug+s `which auditctl`
sudo chown root lib/spadeSocketBridge
sudo chmod ug+s lib/spadeSocketBridge
```

To let the above utility access the audit stream, edit the file `/etc/audisp/plugins.d/af_unix.conf` and activate the plugin by changing the line that says

```
active = no
```

to

```
active = yes
```

---

Filesystem reads and writes, as well as network connection sends and receives, can generate significant log overhead. In many contexts, knowledge that a process opened a file or made a network connection, suffices for understanding the provenance of data.

By default, this reporter only tracks when files are opened for reading or writing, and when network connection are made or accepted. To report all filesystem reads and writes, the argument `fileIO=true` should be provided when starting the reporter with the **SPADE** controller. Similarly, to report all network sends and receives, the argument `netIO=true` should be used:

```
-> add reporter Audit fileIO=true netIO=true
Adding reporter Audit... done
```

---

For debugging purposes, the intermediate Linux Audit records can be stored in a file using the `outputFile` argument. For example, to store the records in `/tmp/audit.log`, use the following command to start the reporter in the **SPADE** controller:

```
-> add reporter Audit outputFile=/tmp/audit.log
Adding reporter Audit... done
```

---

The Audit reporter can also read audit data from an input file (specified as an argument) instead of reading system audit data. You can pass your own audit data file to Audit reporter using the following command:

```
-> add reporter Audit inputFile=/tmp/audit.log
Adding reporter Audit... done
```