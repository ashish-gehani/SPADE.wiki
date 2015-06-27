The OpenBSM reporter is built automatically when the `make` command is issued.

Before this reporter can be used, the following commands must be executed in terminal inside the SPADE directory to allow access to the OpenBSM audit stream. These commands only need to be executed once after compiling SPADE:

```
sudo chown root lib/spadeOpenBSM
sudo chmod ug+s lib/spadeOpenBSM
```


---


No argument is needed when starting this reporter in the SPADE controller:

```
-> add reporter OpenBSM
Adding reporter OpenBSM... done
```