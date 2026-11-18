At shutdown, **SPADE** saves its running configuration to `cfg/spade.client.Control.config` and loads it at startup. Before starting **SPADE**, check that the saved commands and arguments are what you intend to run. A saved `add storage` command with `reset=true` can delete existing provenance data.

To start the **SPADE** server, use the following command (in the `SPADE/bin` directory):

```
spade start
```

This will start the **SPADE** server as a daemon. To instead start **SPADE** as a foreground process, use the following:

```
spade debug
```


---


To start the controller used to configure the **SPADE** server, execute the following command (in the `SPADE/bin` directory):

```
spade control
```

The following will appear:

```
SPADE 3.0 Control Client

Available commands:
       add reporter|storage <class name> <initialization arguments>
       add analyzer|sketch <class name>
       add filter|transformer <class name> position=<number> <initialization arguments>
       set storage <class name>
       remove reporter|analyzer|storage|sketch <class name>
       remove filter|transformer <position number>
       list reporters|storages|analyzers|filters|sketches|transformers|all
       config load|save <filename>
       exit

-> 
```


---


If no modules were saved in the startup configuration, the `list` command shows empty lists:

```
-> list reporters
No reporters added

-> list storages
No storage added

-> list filters
No filters added

-> list transformers
No transformers added

-> list sketches
No sketches added
```


---


To exit the controller without stopping the **SPADE** server, use the `exit` command:

```
-> exit
```


---


To stop the **SPADE** server, use the following command (in the `SPADE/bin` directory):

```
spade stop
```
