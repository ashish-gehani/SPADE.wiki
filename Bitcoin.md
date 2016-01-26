You can use **SPADE** to collect provenance of all transactions reported in blockchain by following these steps:

### Prerequisite

Bitcoin reporter communicates with bitcoin daemon (`bitcoind`) installed locally. You can follow these steps to install bitcoin:

#### Ubuntu 14.04 LTS:

```
sudo apt-add-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install bitcoind

```

#### Mac (OSX64):
You can download pre-compiled binaries from [this](https://bitcoin.org/bin/bitcoin-core-0.11.2/bitcoin-0.11.2-osx64.tar.gz) link, extract and add the path of bin directory in `PATH`. Here are the steps you can follow:

```
cd ~
curl -O https://bitcoin.org/bin/bitcoin-core-0.11.2/bitcoin-0.11.2-osx64.tar.gz
tar -xvvf bitcoin-0.11.2-osx64.tar.gz
```

After this, edit `~/.profile` and add `PATH=~/bitcoin-0.11.2/bin:\$PATH;` as the last line in the file. If you have `sudo` access, you can also put `~/bitcoin-0.11.2/bin` as last line in `/etc/paths`.

### Running bitcoind:

Once you have setup `bitcoind`, you can configure and run `bitcoind`:

```
cp SPADE/cfg/bitcoin.conf ~/.bitcoin/bitcoin.conf
bitcoind
```

`bitcoind` takes considerable time to download whole blockchain from swarm. You can track progress of blockchain download by running 

```bitcoin-cli getblockcount```

### Bootstrapping blockchain storage

Using this **optional** step, you can quickly build a Neo4j storage that can be used inside SPADE. You can use following command to create storage:

```
./bin/blockchain init <path to Neo4j database> |<ending block height>|
```
This command will create a storage starting from genesis block up to the end block height provided. If no end block is provided, the ending block height is dynamically set as the maximum block height that bitcoind reports. You can check the last block that is in a database by using following command:

```
./bin/blockchain height <path to Neo4j database>
```

### Use Bitcoin reporter

You can attach bitcoin reporter to SPADE by using SPADE control client and using similar command: 

```add reporter Bitcoin start=<starting block height> end=<ending block height>```

Both ```start``` and ```end``` are optional. If no ```start``` is provided then reporter will start collecting provenance from genesis block. If no ```end``` is provided, reporter keeps on polling for new blocks unless reporter is manually removed using the controller using this command:

```remove reporter Bitcoin```

## Bitcoin reporter Data Model.

Bitcoin reporter adheres to [PROV data model](http://www.w3.org/TR/prov-primer/). In essence, each block in the blockchain is represented by an `Activity` type node with following attributes:

| Attribute | Description |
|---|---|
| type | Activity  |
| blockHash | Hash of the block |
| blockHeight | Height of the block, height 0 being genesis block |
| blockChainwork | Expected total number of hashes required to produce the current chain (till this block), in hexadecimal |
| blockConfirmations |   |
| blockDifficulty | Network-wide quantified difficulty to mine this block. Detailed [here](https://en.bitcoin.it/wiki/Difficulty) |

Each block node is connected to next block using `WasInformedBy` edge. Within a logical block, each block node is connected to 1 or more `Activity` type nodes by an `WasInformedBy` edge. These nodes represent a transaction in blockchain. Attributes of these transaction nodes are as follows:

| Attribute | Description |
|---|---|
| type | Activity  |
| transactionHash | sha256d hash used to uniquely identify a particular transaction. Also called `txid` |
| transactionLocktime | Part of a transaction which indicates the earliest time or earliest block when that transaction may be added to the block chain. ([source](https://bitcoin.org/en/glossary/locktime)) |
| transactionCoinbase | A special field used as the sole input for coinbase transactions. The coinbase allows claiming the block reward and provides up to 100 bytes for arbitrary data. ([source](https://bitcoin.org/en/glossary/coinbase)) |

Each of these transactions have input and output transactions, we call them payment in and payment out. Each of these payment nodes are represented by an `Entity` type node. Attributes of these payment nodes are as follows:

| Attribute | Description |
|---|---|
| type | Entity |
| transactionHash | sha256d hash used to uniquely identify a particular transaction |
| transactionIndex | 0 based index of (in or out) transaction in the transaction |

Payment in nodes are connected to transaction nodes by `Used` type edge where as payment out nodes are connected to transaction nodes by `WasGeneratedBy` edge. This edge has following attributes:

| Attribute | Description |
|---|---|
| transactionValue | BTC amount that is being sent out of that transaction |

There is an additional `Agent` type node that represents a bitcoin address. This node has following attributes:

| Attribute | Description |
|---|---|
| address | A 20-byte hash formatted using base58check to produce either a P2PKH or P2SH Bitcoin address ([source](https://bitcoin.org/en/glossary/address)) |

Each payment out Entity node is connected to Agent address node by an `WasAttributedTo` edge that shows that payment was made to this address.