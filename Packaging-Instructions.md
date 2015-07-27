Below are instructions for creating **SPADE** packages for deployment on Mac or Linux:

### Mac OS X ###

For packaging on Mac OS X, it is assumed that you have [MacPorts](http://www.macports.org) installed on your system. The MacPorts guide's section on [local PortFile repositories](http://guide.macports.org/#development.local-repositories) describes the steps to create a PortFile. Instead, you can download **SPADE**'s [PortFile](../../SPADE/blob/master/cfg/Portfile). Once the local _port_ is added to the PortIndex as per the instructions in the guide, it becomes available for installing and packaging:

```
sudo port install spade
port pkg spade
```

The above steps will create a **SPADE** `pkg` file for deployment on Mac OS X systems.


### Linux ###

For creating a Debian package for deployment on Linux, it is assumed that you have `dh_make` and `dpkg` installed. After navigating to an empty directory, the steps to create a package are as follows:

```
git clone https://github.com/ashish-gehani/SPADE.git
cd SPADE
dh_make --createorig
cd debian/
rm *.ex *.EX
cd ..
dpkg-buildpackage 
```