This page explains how to run Teaser from the command-line. This may be preferable to the [[web interface|Web Browser Interface]] for some users, e.g. when working with a cluster or testing multiple data sets at once.

##Benchmark Configuration File
Benchmarks are defined as a [YAML](http://yaml.org/) configuration file. In this file you define data sets, mappers and parameter settings, and can adapt the evaluation itself. Teaser expects configuration files to be placed in the `setups` directory. To see how the various aspects of Teaser are controlled in a benchmark configuration file, see the following pages:

* [[Configuring Data Sets|Configuring Data Sets]]
* [[Mappers|Mappers]]
* [[Parameter Sets|Parameter Sets]]
* [[Example Configurations|Example Configurations]]

##Running Teaser from the Command Line
To run Teaser from the command line, you need to supply the benchmark configuration file as argument:

```./teaser.py example_ecoli.yaml```

Where `example_ecoli.yaml` is the name of your benchmark configuration file.

The default directory for benchmark results is `reports`.
Simulated read data and intermediate files will be placed in the `tests_generated` directory.

## Command-Line Parameters
While most aspects of Teaser are controlled through the configuration file, there is a number of useful command-line options:

Parameter | Description
----------| -----------
-m        | Comma-separated list of read mappers to test (overwrites configuration ``test_mappers`` field)
-p        | Comma-separated list of parameter sets to test (overwrites configuration ``test_parameters`` field)
-lm       | List available read mappers and exit
-lp       | List available parameter sets and exit
-fg       | Override existing data sets. Used to apply changes to an already existing data set
-fr       | Force running all mappers for all data sets, even if cached results exist
-mcpu     | Measure CPU time instead of wall-clock time for mappers
-er       | Export analysis results for every read as CSV

For a full list of available command-line options, run Teaser with `./teaser.py --help`.