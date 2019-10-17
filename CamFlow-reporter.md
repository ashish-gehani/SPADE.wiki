The CamFlow reporter processes provenance as it is collected by [[CamFlow|http://camflow.org]]. This reporter expects the input to be in [[SPADE JSON|https://github.com/ashish-gehani/SPADE/wiki/Reporting-provenance-using-JSON]] representation.

This reporter is built automatically when **SPADE**'s top-level `make` command is issued.

### Requirements

Before this reporter can be used, CamFlow must be installed. Instructions to install CamFlow can be found [[here|http://camflow.org/#installation]]. 

Once CamFlow is installed, the following updates must be made to the CamFlow configurations:

`/etc/camflowd.ini` file must be updated where the value of the key `format` is `spade_json`. If CamFlow log needs to be saved for later processing then no other changes in this file are required. If CamFlow records need to be processed in real-time then the value of the key `output` must be `fifo`. 

`/etc/camflow.ini` file must be updated where the value of the key `duplicate` is `true`. 

For explanation of the configurations and how to restart the CamFlow service to make the above-mentioned configuration changes take effect, please see [[here|http://camflow.org/#configuration]].

---

### Real-time collection

The CamFlow reporter can be started using **SPADE**'s controller:

```
-> add reporter CamFlow inputLog=/tmp/camflowd-pipe
Adding reporter CamFlow... done
```

`/tmp/camflowd-pipe` is the default path of the `fifo` created by CamFlow as specified in the file `/etc/camflowd.ini`.

---

### Using a saved log

Instead of collecting CamFlow records from the running system, a previously saved log can be used by specifying it with the `inputLog` argument. 

This command can be used to start the reporter in the **SPADE** controller:

```
-> add reporter CamFlow inputLog=/tmp/audit.log
Adding reporter CamFlow... done
```

`/tmp/audit.log` is the default path of the `log` created by CamFlow as specified in the file `/etc/camflowd.ini`.

The end of CamFlow log processing is reported in **SPADE**'s log (that is stored in `log/SPADE_<date>-<time>.log`).