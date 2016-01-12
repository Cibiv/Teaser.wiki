For advanced users we recommend installing Teaser directly on your PC or cluster. Using the virtual machine / installed version of Teaser enables features such as adding new reference genomes, parameter sets and mappers. Teaser is bundled with an installation script that will download and install a [[pre-installed|Preconfigured Mappers]] set of read mappers and read simulators.

### Requirements:
* UNIX-like Operating System
* Python 2.x

Packages that may need to be installed before downloading and installing Teaser:
* python-pip
* python-dev

Packages that may be needed for the automatic building of mapper binaries:
* build-essentials (gcc,g++,etc.)
* cmake
* zlib

###Installation:
```
git clone https://github.com/Cibiv/Teaser.git
cd Teaser
./install.py
```

###Example Usage:
* To test if everything is working, you can try benchmarking mappers for a pre-defined E. coli dataset using the following command:

```
./teaser.py example_ecoli.yaml
```

For more information on running Teaser from the command line, see [[Command-Line|Command Line]].

* To open a web interface (GUI) for defining and running benchmarks, just enter:
```
./server.py
```

For more information on the (local) web interface, see [[Web-Interface|Web Interface]].

