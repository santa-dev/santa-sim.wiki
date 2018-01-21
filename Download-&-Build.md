#Download
On the command line, enter the following command to clone the repository to your computer.
```
git clone --depth 1 https://github.com/santa-dev/santa-sim.git
```
Unless you would like to tweak the code you do not have to build the project: There is a pre-built executable santa.jar inside the 'dist' folder. You need to have Java installed on your computer to execute this file. Instructions on how to install Java is detailed below.

# Build instructions

In case you prefer to build the software from the source code, follow these instructions please. 

Quick version:
* [Install Java 8](#install-java-8)
* [Install Ant](#install-ant)
* [Download SANTA](#clone-the-source-repository-from-github)
* [Build the SANTA source](#building-santa)
* [Start running simulations!](#invocation)

## Install Java 8

You must have Java 8 installed in order to build or run
SANTA. On Linux, you can install the latest [JRE 8 from Oracle](https://www.java.com/en/download/help/linux_x64_install.xml) or the
latest [OpenJDK](http://openjdk.java.net/install/).  Under MacOS you can install the official [JRE 8 from Oracle](https://www.java.com/en/download/help/mac_install.xml), but I would recommend installing Java through
[Homebrew](http://brew.sh/).  We have not tested SANTA on Windows recently, but it
should work.  Start by installing the latest [JRE 8 for Windows from Oracle](https://www.java.com/en/download/help/windows_manual_download.xml).

## Install Ant

You will also need to install Apache Ant 1.8 or later to build SANTA.
If you do not have ant on your machine you should follow the
instructions at:

http://ant.apache.org/manual/install.html

## Build the projecet

When building for the first time, you'll need to have an internet connection, because additional files need to be downloaded.

Change to the directory where you cloned SANTA, and type:

```
ant dist
```

A directory called dist will be created which contains the file `santa.jar`
