This page lists the requirements for setting up **SPADE** on various operating systems. In all cases, the Oracle Java Development Kit (JDK 8) is required to compile **SPADE**. This can be downloaded from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/). Installation instructions for different platforms are given below. 

---

### Linux ###

**Ubuntu**

On Ubuntu 14 and onwards, the JDK can be installed with:

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```

In addition to the JDK, building **SPADE** requires that you have [Git](http://git-scm.com) installed on your system. It is used to download the source files for compilation. You will also need [Linux Audit](http://people.redhat.com/sgrubb/audit/), [FUSE](http://fuse.sourceforge.net/), [lsof](http://people.freebsd.org/~abe/), and [uthash](https://troydhanson.github.io/uthash/). On Ubuntu, all of these can be installed via the following command:

```
sudo apt-get install auditd fuse git libaudit-dev libfuse-dev linux-headers-`uname -r` lsof pkg-config uthash-dev
```

**Fedora**

For Fedora 28, use the following commands to install JDK:

```
wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/jdk/8u181-b13/96a7b8442fe848ef90c96a2fad6ed6d1/jdk-8u181-linux-x64.rpm"
sudo dnf install jdk-8u181-linux-x64.rpm
```

Other dependencies can be installed as following:
```
sudo dnf install audit fuse-devel fuse-libs git iptables kernel-devel-`uname -r` lsof uthash-devel
```
---

### macOS ###

If you are using macOS, you will need Git to retrieve the **SPADE** source files.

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

To use the `ProcMon` reporter for Windows, you will need to download and install [Process Monitor](http://technet.microsoft.com/en-us/sysinternals/bb896645.aspx).

**WSL**

On Windows, **SPADE** can be installed using [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10). Select the Ubuntu distribution. Then install the JDK with:

```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```

Building **SPADE** also requires [Git](http://git-scm.com) to be installed. It is used to download the source files for compilation. Further, [uthash](https://troydhanson.github.io/uthash/) is also needed. In an Ubuntu shell, these can be installed with:

```
sudo apt-get install git pkg-config uthash-dev
```

**Cygwin**

Alternatively, **SPADE** can be installed using [Cygwin](http://www.cygwin.com/). Detailed instructions on setting up Cygwin can be found on its homepage. The following Cygwin packages are required:

  * `gcc` (under the `Devel` category)
  * `gcc-core` (under the `Devel` category)
  * `make` (under the `Devel` category)
  * `git` (under the `Devel` category)
  * `tar` (under the `Base` category)
  * `wget` (under the `Web` category)