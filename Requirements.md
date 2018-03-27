This page lists the requirements for setting up **SPADE** on various operating systems. In all cases, the Oracle Java Development Kit (JDK 8) is required to compile **SPADE**. This can be downloaded from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/).

---

### Linux ###

On Ubuntu 14.04, the JDK can be installed with:

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```

In addition to the JDK, building **SPADE** requires that you have [Git](http://git-scm.com) installed on your system. It is used to download the source files for compilation. You will also need [Linux Audit](http://people.redhat.com/sgrubb/audit/), [FUSE](http://fuse.sourceforge.net/), [lsof](http://people.freebsd.org/~abe/), and [uthash](https://troydhanson.github.io/uthash/). On Ubuntu 14.04, all of these can be installed via the following command:

```
sudo apt-get install auditd fuse git libaudit-dev libfuse-dev linux-headers-`uname -r` lsof pkg-config uthash-dev
```

For Fedora, use the following command:

```
sudo yum install audit fuse-devel fuse-libs git iptables kernel-devel-`uname -r` lsof uthash-devel
```


---


### Mac OS X ###

If you are using Mac OS X, you will need Git to retrieve the **SPADE** source files.

[Fuse4X](http://fuse4x.github.com/) is required, unless you already have [MacFUSE](http://code.google.com/p/macfuse/) installed.

Using [MacPorts](http://www.macports.org/), you can install the required packages with the following command:

```
sudo port install git fuse4x pkgconfig
```

Alternatively, you can use [Brew](http://brew.sh) to install the required package with:

```
brew install git pkgconfig Caskroom/cask/osxfuse
```

---

### Windows ###

On Windows, **SPADE** can be installed using [Cygwin](http://www.cygwin.com/). Detailed instructions on setting up Cygwin can be found on its homepage. The following Cygwin packages are required:

  * `gcc` (under the `Devel` category)
  * `gcc-core` (under the `Devel` category)
  * `make` (under the `Devel` category)
  * `git` (under the `Devel` category)

To use the `ProcMon` reporter for Windows, you will need to download and install [Process Monitor](http://technet.microsoft.com/en-us/sysinternals/bb896645.aspx).