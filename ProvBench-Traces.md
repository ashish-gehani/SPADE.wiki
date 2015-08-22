The provenance traces below were collected from three applications (Apache, BLAST, PostMark), each run on three operating systems (Linux, Mac OS X, and Windows). Each trace was collected using **SPADE** with a Linux / Mac OS X / Windows reporter and H2 SQL storage.

For more information about the workloads, please see:

  * Ashish Gehani and Dawood Tariq, **Cross-Platform Provenance**, _1st Provenance Benchmark Challenge (ProvBench)_ affiliated with the _16th International Conference on Extending Database Technology (EDBT)_ and _16th International Conference on Database Theory (ICDT)_, 2013. [[PDF](http://www.csl.sri.com/users/gehani/papers/PB-2013.Traces.pdf)]

The provenance traces are provided in compressed SQL script format. This can be imported into most SQL databases.

<table align='center' border='1'>
<tr>
<th width='80'></th>
<th width='210'>Linux (Linux Audit)</th>
<th width='210'>Mac OS X (OpenBSM)</th>
<th width='210'>Windows (Process Monitor)</th>
</tr>
<tr>
<th align='left'>Apache</th>
<td align='center'>
<a href='traces/Linux/Apache/script.tar.gz'>SQL script</a>,<br>
<a href='traces/Linux/Apache/linux_apache_h2.tar.gz'>H2 database</a>
</td>
<td align='center'>
<a href='traces/Mac/Apache/script.tar.gz'>SQL script</a>,<br>
<a href='traces/Mac/Apache/mac_apache_h2.tar.gz'>H2 database</a>
</td>
<td align='center'>
<a href='traces/Windows/Apache/script.tar.gz'>SQL script</a>,<br>
<a href='traces/Windows/Apache/windows_apache_h2.tar.gz'>H2 database</a>
</td>
</tr>
<tr>
<th align='left'>BLAST</th>
<td align='center'>
<a href='traces/Linux/Blast/script.tar.gz'>SQL script</a>,<br>
<a href='traces/Linux/Blast/linux_blast_h2.tar.gz'>H2 database</a>
</td>
<td align='center'>
<a href='traces/Mac/Blast/script.tar.gz'>SQL script</a>,<br>
<a href='traces/Mac/Blast/mac_blast_h2.tar.gz'>H2 database</a>
</td>
<td align='center'>
<a href='traces/Windows/Blast/script.tar.gz'>SQL script</a>,<br>
<a href='traces/Windows/Blast/windows_blast_h2.tar.gz'>H2 database</a>
</td>
</tr>
<tr>
<th align='left'>PostMark</th>
<td align='center'>
<a href='traces/Linux/Postmark/script.tar.gz'>SQL script</a>, <a href='traces/Linux/Postmark/linux_postmark_h2.tar.gz'>H2 database</a>
</td>
<td align='center'>
<a href='traces/Mac/Postmark/script.tar.gz'>SQL script</a>, <a href='traces/Mac/Postmark/mac_postmark_h2.tar.gz'>H2 database</a>
</td>
<td align='center'>
<a href='traces/Windows/Postmark/script.tar.gz'>SQL script</a>,<br>
<a href='traces/Windows/Postmark/windows_postmark_h2.tar.gz'>H2 database</a>
</td>
</tr>
</table>

### Importing into MySQL ###

To import the provenance traces into MySQL, use the following command on Linux or Mac OS X, replacing `<user>` and `<password>` with your MySQL credentials:

```
gzip -dc < script.tar.gz | mysql -u <user> -p <password>
```

### Viewing the H2 SQL database ###

To browse the H2 SQL database without importing the SQL script into an existing database, follow the instructions [here](Viewing\ provenance\ in\ a\ relational\ database).

### Generating the provenance traces ###

For **Apache**, the following commands were used on Linux and Mac OS X:

```
./configure
make
```

The following command was used on Windows:

```
nmake /f Makefile.win _apached
```


---

To install **Postmark** on Ubuntu, use:

```
apt-get install postmark
```

The following configuration settings were used when running the benchmark:

```
set number 500
set transactions 500
set size 500 10000
set read 512
set write 512
```


---


For **BLAST**, the input data set was downloaded from [ftp://ftp.ncbi.nlm.nih.gov/genomes/INFLUENZA/influenza.faa](ftp://ftp.ncbi.nlm.nih.gov/genomes/INFLUENZA/influenza.faa) and the following command was used:

```
makeblastdb -in influenza.faa -parse_seqids -hash_index -out outputdb
```

