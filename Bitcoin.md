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