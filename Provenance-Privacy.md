To preserve privacy while sharing provenance metadata with other hosts in a network, **SPADE** provides three techniques: sanitization, encryption, and differential privacy. The details for both are in the following sections.

## Sanitization

Privacy preservation through sanitization performs an irreversible transformation on the response Graphs. Under sanitization, a graph annotation or its part is removed from the graph leaving no trace. Annotations of vertices and edges could be sanitized depending upon the sanitization level and scheme defined for each of those levels and annotations. It is available through the Sanitization transformer. 
There are 3 defined levels of sanitization: low, medium and high. For a given level of sanitization, provenance is individually sanitized for that level. For example, if the level defined is high, provenance is sanitized for the high level only.

To use the transformer, execute the following on the control client:

`add transformer Sanitization sanitizationLevel={low,medium,high}`

`sanitizationLevel` defines the level of sanitization to perform before sharing the provenance graphs during this session. The various settings of the sanitization process could be defined in the config file `spade.transformer.Sanitization.config` whose structure is as follows:

```
low
cwd,fsgid,fsuid,sgid,suid,remote address[sanitizeIpAddress],path[sanitizePath],time[sanitizeTime]

medium
command line,uid,gid,remote address[sanitizeIpAddress],path[sanitizePath],time[sanitizeTime],size

high
name,euid,remote address[sanitizeIpAddress],path[sanitizePath],time[sanitizeTime],operation

```
One line in the file contains the `sanitizationLevel`, followed by a comma-separated list of annotations to sanitize for that level. Each annotation could be followed by the names of custom code handlers for sanitization in square brackets like this: `<annotation_name>[sanitizationHandler]`. In the absence of these code handlers, the annotation would be sanitized with the default strategy.
The various strategies for sanitizing composite annotations are illustrated at the end of the encryption section below.


## Encryption

Privacy preservation through encryption performs reversible transformations on the response Graphs. Data is encrypted using Attribute-based encryption (ABE) policy. In this policy, attributes serve as the credentials of a host and a policy is defined over the encrypted data. We consider an attribute as the level of encryption or decryption to perform on the data. In a provenance graph, each annotation of a vertex or edge is encrypted according to the strategy defined for each level in the transformer.

There are 3 defined levels of encryption: low, medium and high. Each of these levels has an associated private key for encryption/decryption, as well as a common public key. The public key and the appropriate private keys have be to shared out-of-band with the other host in order for them to successfully decrypt the data shared with them. For a given level of encryption, provenance is individually encrypted/decrypted for that level.

Attribute-based encryption is available through the ABE transformer. **SPADE** use **OpenABE** implementation available under AGPL 3.0 license. **OpenABE** could be downloaded and installed for your system from [OpenABE GitHub Repository](https://github.com/zeutro/openabe). After installing **OpenABE**, complete the following steps:

1. Setup **OpenABE** and generate master key pair for the `Ciphertext-Policy(CP) ABE` algorithm.

2. Generate the private keys for each given set of attributes. A set of attributes corresponds to the level of encryption in our scheme.

3. Share the master public key and the private key(s) with the party you want to communicate.

The details for each step can be found in the first 6 pages of [OpenABE CLI Documentation](https://github.com/zeutro/openabe/blob/master/docs/libopenabe-v1.0.0-cli-doc.pdf).

To use the transformer, execute the following on the control client:

`add transformer ABE`


### Strategies

Following are the various strategies for encrypting composite annotations. The same strategies are used for sanitization using Sanitization transformer defined above.

**remote address (xxx.xxx.xxx.xxx)**

`low`, the second octet is encrypted.

`medium`, the third octet is encrypted.

`high`, the fourth octet is encrypted.

**path (w/x/y/z/...)**

`low`, path after first level is encrypted.

`medium`, path after the second level is encrypted.

`high`, path after the third level is encrypted.

**time  (yyyy-MM-dd HH:mm:ss.SSS)**

`low`, day is encrypted.

`medium`, hour is encrypted.

`high`, minute, second and millisecond are encrypted.


The various settings of the encryption process could be defined in the config file `spade.transformer.ABE.config`. In the sample config file below, 'keysDirectory' contains the master public key for encryption and the secret keys used in decryption. After that, one line in the file contains the encryption level, followed by a comma-separated list of annotations to encrypt/decrypt. Each annotation could be followed by the name of the custom class for handling the encryption and decryption of that annotation in square brackets, like this:
`<annotation_name>[CustomClassName]`.
The custom class implements the functions containing the strategy for encryption and decryption of the annotation. In the absence of a custom class, the annotation would be encrypted/decrypted with the default strategy.
```
keysDirectory=cfg/keys/attributes


low
cwd,fsgid,fsuid,sgid,suid,remote cwd,fsgid,fsuid,sgid,suid,remote address[EncryptedIPAddress],path[EncryptedPath],time[EncryptedTime]

medium
command line,uid,gid,remote address[EncryptedIPAddress],path[EncryptedPath],time[EncryptedTime],size

high
name,euid,remote address[EncryptedIPAddress],path[EncryptedPath],time[EncryptedTime],operation

```


## Differential Privacy
Differential privacy is a mechanism of sharing details and patterns of a database without disclosing information about individual records in that database. Under differential privacy, we typically share aggregate information on a database with the addition of noise such that it still provides useful information to the end-user. [ε-differential privacy](https://link.springer.com/chapter/10.1007/11681878_14) provides a mathematical definition of the differential privacy mechanism with the privacy loss bounded by the parameter ε.

The QuickGrail query surface in **SPADE** allows users to send 4 types of aggregate queries. These are _mean_, _standard deviation_, _histogram_, and _distribution_ queries. The histogram query shows the count of each unique value of an annotation. The distribution query is similar to the histogram. It divides the values of an annotation into a range of values and shows the count of unique values in each of them. **SPADE** enables the result of these aggregate queries to be made differentially private. We use the open-source [differential-privacy](https://github.com/google/differential-privacy) library by Google for implementation.

To send an aggregate query from the **SPADE** query surface, send the `stat` command as follows:

`stat <vertex | edge> <annotation name> <aggregate type> [<additional arguments>] <graph variable>` 

The possible values for `<aggregate type>` are `mean`, `std`, `histogram`, and `distribution`. As an example, to send a query for finding the mean of the annotation `filesize` of all file vertices stored in the variable `$file_vertices`, send the following:

`stat vertex filesize mean $file_vertices`

To count the number of processes owned by each user stored in variable `$processes`, run the following query:

`stat vertex owner histogram $processes`

The distribution aggregate function is useful for finding the count of values after dividing them into partitions of equal size. Users can specify the number of partitions in the query:

`stat edge time distribution 5 $operations`

In this query, the `$operations` variable contains edges for all system operations. They are divided into 5 equal partitions based on their `time` of occurrence, and the count of edges in each partition is returned.

Users can enable differential privacy in the **SPADE** configuration for the result of these aggregate queries. To enable differential privacy, set the `epsilon` value to your desired level of privacy in **cfg/spade.core.AbstractAnalyzer.config**. To disable differential privacy, set `epsilon` to `-1`.

For more depth on differential privacy and its implementation, please refer to the following resources:
* [A Survey of Results in Differential Privacy](https://link.springer.com/chapter/10.1007/978-3-540-79228-4_1)
* [Google's Differential Privacy Implementation](https://github.com/google/differential-privacy)
* [Differential Privacy in Cumulative Density Functions](https://privacytools.seas.harvard.edu/files/dpcdf_user_manual_aug_2016.pdf)
* [Frank McSherry's Primer on Differential Privacy](https://github.com/frankmcsherry/blog/blob/master/posts/2016-02-06.md)
* [Cynthia Dwork's Tutorial on Differential Privacy](https://www.youtube.com/watch?v=OfWj89oRD7g) 
* [Short Tutorial on Differential Privacy](https://www.borealisai.com/en/blog/tutorial-12-differential-privacy-i-introduction/)