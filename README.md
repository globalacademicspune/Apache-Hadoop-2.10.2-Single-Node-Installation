# Apache Hadoop 2.10.2 Single Node Installation

This repository contains the installation and configuration process for setting up Apache Hadoop 2.10.2 in Single Node (Pseudo-Distributed) mode on Ubuntu Linux.

## Features

* OpenJDK 8 installation
* SSH configuration
* Hadoop 2.10.2 installation
* HDFS configuration
* YARN configuration
* MapReduce setup
* NameNode formatting
* Hadoop service management

## Hadoop Version

* Apache Hadoop 2.10.2

## Repository Structure

```text
.
├── README.md
├── installation-guide.md
```

## Verification

Run:

```bash
jps
```

Expected services:

* NameNode
* DataNode
* SecondaryNameNode
* ResourceManager
* NodeManager

## Web Interfaces

| Service         | URL                   |
| --------------- | --------------------- |
| NameNode        | http://localhost:9870 |
| ResourceManager | http://localhost:8088 |

```
```
