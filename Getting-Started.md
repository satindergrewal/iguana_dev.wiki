# Getting Started
This document contains help for new and experienced developers setting up Iguana, and getting started with it's development.

## Introduction to Iguana github repositories
There are several Iguana repositories, which are divided according to it's development updates. Iguana's core developer [jl777](https://github.com/jl777) (James Lee) has his own official repository, where he pushes all updates of Iguana/SuperNET core. Iguana repositories are divided into three categories:

1. Iguana Core (Bleeding Edge)
2. Iguana Developer
3. Iguana Stable

**1. Iguana Core (Bleeding Edge):** All latest updates pushed by jl777 are found on his repository at:
https://github.com/jl777/iguana

jl777's repository is the bleeding edge repository. It is totally experimental, and can be expected to break in latest updates. But, this is the most frequently updated repository of Iguana.

**2. Iguana Developer:** A fork of jl777's repository is made on [SuperNET's official Github repository](https://github.com/SuperNETorg) at:
https://github.com/SuperNETorg/iguana_dev

This is more stable than jl777's core repository. This is the main repository GUI developers use with functionality based GUI in debug mode. This repository is to expose and demonstrate how to use the iguana API.

**3. Iguana Stable:** This repository is most stable fork of Iguana:
https://github.com/SuperNETorg/iguana_stable

This repository is with better and latest look & feel based GUI, with packaged Chrome App, and test plans. Half of this repository is about the marketing text, graphics, branding, etc.

## System Requirements

### Hardware Requirements
 - 4GB RAM *if testing Bitcoin Blockchain download*
 - 1GB RAM *if testing BitcoinDark or other Blockchain*
 - CPU: 1 GHZ or faster
 - Internet Connection
 - 35GB Hard Disk Drive space required *if testing Bitcoin Blockchain*
 - 1GB Hard Disk Drive space required *if testing other Blockchain*

### Software Requirements
 - git (optional *if you are downloading zip file from github*)
 - gcc
 - openssl, libssl-dev
 - curl

## Setting up Development Environment
Setting up Development Environment consists of Iguana for Front-End GUI and for command line, in case you would be developing/testing Iguana using command line API calls.

### Setting up Google Chrome for Developers
For Iguana's Front-End developer the must have browser is Google Chrome from Developer's Channel. Please follow this [link](https://www.chromium.org/getting-involved/dev-channel) to download Google Chrome for your OS by going to **Dev Channel**.

### Setting up environment to compile iguana binary for Linux
You can also compile Iguana as executable binary for your platform and use it to execute API calls through command line. For this example, we'll be using Ubuntu as an example Linux machine to setup development environment. 

Make sure ubuntu machine is up to date. For that use command `sudo apt-get update` to update package manager database. Once updated, execute following command to install required packages:

`sudo apt-get install git openssl libssl-dev curl`

The above command will install git command line tool, openssl, libssl library files, curl library files. Installing git is optional, in case you are downloading a zip file directly from Github repository.

Once you have the required dependences installed head over to the one of the repository mentioned at the starting of this page. For this example we'll be using **Iguana Developer** repository. You can either visit the Github link of Iguana Developer repository and download zip file from there, or make a clone of that repository using `git` command line tool. To make a clone of the repository use following command:

`git clone https://github.com/SuperNETorg/iguana_dev`

Once finished you will find a new directory named *iguana_dev* at the same place where you executed this command. Change directory over to iguana_dev:

`cd iguana_dev`

To compile executable binary of iguana you can either use the shell script provided in the repository or use following command:

`gcc -o iguana *.c -lssl -lcrypto -lpthread -lcurl -lm`

Or use the shell script provided with repository. Execute from the root of iguana_dev directory:

`./m_unix`

If everything works fine, you'll find a new executable file named **iguana** under *iguana_dev* directory.

### Setting up environment to compile iguana binary for OS X

## Testing Iguana

### Testing Iguana System Benchmarks

### Adjusting Iguana parameters as per system performance