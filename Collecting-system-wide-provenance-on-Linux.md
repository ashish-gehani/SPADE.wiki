The Audit reporter collects provenance from across the operating system using the Linux kernel's audit event stream of system calls.

This reporter is built automatically when **SPADE**'s top-level `make` command is issued.

### Prerequisites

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

### Configuring I/O reporting

Filesystem reads and writes, as well as network connection sends and receives, can generate significant log overhead. In many contexts, knowledge that a process opened a file or made a network connection, suffices for understanding the provenance of data.

By default, this reporter only tracks when files are opened for reading or writing, and when network connection are made or accepted. To report all filesystem reads and writes, the argument `fileIO=true` should be provided when starting the reporter with the **SPADE** controller. Similarly, to report all network sends and receives, the argument `netIO=true` should be used:

```
-> add reporter Audit fileIO=true netIO=true
Adding reporter Audit... done
```

---

### Saving the audit records

For debugging purposes, the Linux Audit records that have been processed can be stored in a file using the `outputLog` argument. For example, the records can be stored in the file `/tmp/audit.log` by using this command to start the reporter in the **SPADE** controller:

```
-> add reporter Audit outputLog=/tmp/audit.log
Adding reporter Audit... done
```

---

### Using a saved log

Instead of collecting Linux Audit records from the running system, a previously saved log can be used by specifying it with the `inputLog` argument. The hardware architecture of the machine on which the log was generated must be provided with the argument `arch`.

Currently, the architecture can only be set to `32` or `64`, to indicate IA-32 or x86-64, respectively. For example, to read records from the file `/tmp/audit.log` from an x86-64 machine, this command can be used to start the reporter in the **SPADE** controller:

```
-> add reporter Audit inputLog=/tmp/audit.log arch=64
Adding reporter Audit... done
```

### Processes as Units

`createBeepUnits` argument can be used to make Audit reporter emit Processes as Units which are described in the paper [High Accuracy Attack Provenance via Binary-based Execution Partition](http://www.internetsociety.org/sites/default/files/03_1_0.pdf). Processes would be divided into Units if the audit log supplied is according to the format specified in the above-mentioned paper. The argument `createBeepUnits` is `false` by default and can be used as follows:

```
-> add reporter Audit inputLog=/tmp/beep_audit.log arch=64 createBeepUnits=true
Adding reporter Audit... done
```