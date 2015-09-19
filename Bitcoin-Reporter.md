You can use **SPADE** to collect provenance of all transactions reported in blockchain. To do so, follow these steps:

### Setup full bitcoin node locally

SPADE uses unauthenticated RPC calls to query block information from bitcoind (bitcoin's daemon program). For security reasons, these RPC calls are only served on local machine. Therefore you are required to run bitcoind on same machine where SPADE is running. Furthermore, you will be required to run a full bitcoin node as we will querying all transactions ever made in history. 

You can follow these steps to install bitcoind on Ubuntu 14.04 LTS:

```
sudo apt-add-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install bitcoind
```

create `~/.bitcoin/bitcoin.conf` and paste these configs:

```
rpcallowip=0.0.0.0
server=1
daemon=1
rest=1
txindex=1
```

Please be advised that this RPC server will be queryable on the network. To tighten security, you can set `rpcallowip` to your local IP. `server=1` runs bitcoind in server mode, `daemon=1` automatically runs bitcoind as daemon whereas `rest=1` exposes unauthenticated RPC server that is used by SPADE to get information regarding blocks. `txindex=1` makes bitcoind retain all transactions even after it has confirmed validity of block. 

bitcoind takes considerable time to download whole blockchain from swarm. As per time of writing, a highly connected node with public IP and a gigabit connection took more than 24 hours to download whole blockchain. You can track progress of blockchain download by running `bitcoin-cli getblockcount` in terminal. This will show number of blocks that have been downloaded, verified and are available for SPADE to query. You can use SPADE with any number of available blocks.

### Run SPADE's Bitcoin Init utility to import major part of blockchain quickly

As per time of writing, blockchain is over 55 GB in its binary format. That expands to upto 200 GB when transmitted over RPC. When translated to SPADE's internal database model, this can add upto 1.5 billion properties in database. Creating such a huge database quickly and reliably is a daunting task. Therefore, we have utility tools to streamline this process. To use our blockchain importer you can use bin/bitcoin/bitcoin' binary in SPADE. All available commands and their descriptions can be found by executing 'bin/bitcoin/bitcoin help'.

Essentially, you can run `bitcoin init <ending block index> <path to Neo4j database>` to bootstrap a database that can be then used inside SPADE. After you have generated the database, you may run `bitcoin clean` to cleanup caches that were used to create the database. 

### Run SPADE deamon and use and improve on blockchain database inside SPADE system

After you have bootstrapped the database, you can attach it to SPADE system and use all the functionalities on it that are offered by SPADE. As blocks keep on adding to the blockchain, you can also add more blocks to it using Bitcoin reporter. You can attach bitcoin reporter to spade by using control client using similar command: `add reporter Bitcoin start=<starting block index> end=<ending block index>`. Naturally, you would like to set `starting block index` to be one more than the `ending block index` set when using bitcoin init utility.