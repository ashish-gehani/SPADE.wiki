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

To activate the transformation of the audit event stream into provenance records, the following command must be executed in the **SPADE** controller:

```
-> add reporter Audit
Adding reporter Audit... done
```