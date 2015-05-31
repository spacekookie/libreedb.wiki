**THIS ARTICLE IS A DUMMY TO REMIND ME WHERE TO CREATE PACKAGE REPOS - spacekookie**

This page will show you how to install Reedb as a binary package for different distributions.

## Fedora
Installing on Fedora can be done by adding an RPM repo and using dnf (yum in pre-22) to install.

If you're using **dnf**:
```
$ sudo dnf config-manager --add-repo=https://repo.lonelyrobot.io/reedb/fedora/$(rpm -R %fedora)/
$ sudo dnf install reedb
```

And if you're still using **yum**:
```
$ sudo yum-config-manager --add-repo=https://repo.lonelyrobot.io/reedb/fedora/$(rpm -R %fedora)/
$ sudo yum install reedb
```

## Arch Linux
There is a package available in the AUR.

## Debian

Add the following line to your apt sources
```
deb http://repo.lonelyrobot.io/debian stable main
```
Then refresh your apt sources and install the package `reedb`. Note that you can switch to the unstable branch to receive earlier updates. However beware that these patches might break your setup!

## Ubuntu and derrivatives
There is a PPA for Ubuntu users to install from.
```
$ sudo apt-add-ppa 
$
```
