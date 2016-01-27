### Data model

The description below explains how the Bitcoin blockchain is represented in the [W3C PROV](http://www.w3.org/TR/prov-primer/) framework.

The data model allows rapid graph traversal of paths between arbitrary pairs of transactions, computation of the lineage of a payment, derivation of all transitive payees, identification of all payments associated with a Bitcoin address, and a suite of other analyses.

---

##### Blocks

Each Bitcoin block is represented by an _Activity_ vertex. All the transactions that are part of the block are connected to it via _WasInformedBy_ edges. Successive blocks are also connected via _WasInformedBy_ edges.

|PROV element|Annotation Key|Annotation Value's semantics|
|---|---|---|
||||
|_Activity_||
||`blockHash`|Identifier of the block|
||`blockHeight`|Number of earlier blocks|
||`blockChainwork`|Cumulative hashing to compute blockchain|
||`blockConfirmations`|Count of later blocks|
||`blockDifficulty`|Complexity of mining, explained [here](https://en.bitcoin.it/wiki/Difficulty)|

---

##### Transactions

Each Bitcoin transaction is represented by an _Activity_ vertex. All the input payments that are part of the transaction are connected to it via _Used_ edges. All output payments that are part of the transaction are connected to it via _WasGeneratedBy_ edges.

|PROV element|Annotation Key|Annotation Value's semantics|
|---|---|---|
||||
|_Activity_||
||`transactionHash`|Identifier of the transaction|
||`transactionLocktime`|Earliest time transaction is valid, explained [here](https://bitcoin.org/en/glossary/locktime)|
||`transactionCoinbase`|Used to claim mining reward, explained [here](https://bitcoin.org/en/glossary/coinbase)|
||||
|_Used_||
||`transactionValue`|Input payment amount|
||||
|_WasGeneratedBy_||
||`transactionValue`|Output payment amount|

---

##### Payments

Each Bitcoin payment is represented by an _Entity_ vertex. It is connected to a Bitcoin address via a _WasAttributedTo_ edge.

|PROV element|Annotation Key|Annotation Value's semantics|
|---|---|---|
||||
|Payment _Entity_||
||`transactionHash`|Transaction in which the payment was an input or output|
||`transactionIndex`|Which of the transaction's payments this is (with the count starting from 0)|

---

###### Addresses

Each Bitcoin address is represented by an _Agent_ vertex.

|PROV element|Annotation Key|Annotation Value's semantics|
|---|---|---|
||||
|_Agent_||
||`address`|Payer's or payee's Bitcoin address, explained [here](https://bitcoin.org/en/glossary/address)|