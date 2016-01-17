This page explains how to run Teaser from the command-line. This may be preferable for some users, e.g. when working with a cluster or wanting to test multiple data sets at once.

If you choose not to use the [[Web Browser Interface|Web Browser Interface]], you can create benchmarks using a [YAML](http://yaml.org/) configuration file and execute them with the command-line version of Teaser. In the configuration file you define data sets, mappers and parameter settings, and can adapt the evaluation itself.

##Benchmark Configuration File
Teaser expects configuration files to be placed in the `setups` directory. To see how the various aspects of Teaser are controlled in a benchmark configuration file, see the following pages:

[[Configuring Data Sets|Configuring Data Sets]]
[[Mappers|Mappers]]
[[Parameter Sets|Parameter Sets]]

##Running Teaser from the Command Line
To run Teaser from the command line, you need to supply the benchmark configuration file as argument:

```./teaser.py example_ecoli.yaml```

Where `example_ecoli.yaml` is the name of your benchmark configuration file.

The default directory for benchmark results is `reports`.
Simulated read data and intermediate files will be placed in the `tests_generated` directory.

## Example: Defining a Simple Data Set
This example shows a configuration file for benchmarking a simulated data set. Given this configuration, Teaser will automatically simulate reads, evaluate mappers and generate a report. For details on how to define and import simulated or real data sets, see [[Defining Data Sets]]. Further, the [[Table of Data Set Parameters]] page contains a list of parameters for the built-in simulation provided by Teaser.
```
include:
  - base_teaser.yaml

teaser:
   tests:
      my_ecoli_dataset:
         reference: E_coli.fasta

evaluation:
   pos_threshold: 10

report: {name: my_ecoli_benchmark}
```

For testing this data set, copy the configuration from above into a new file ``Teaser/setups/my_ecoli_benchmark.yaml``.

Then, execute ``./teaser.py my_ecoli_benchmark``

After the process finished, you can view the report in ``Teaser/reports/my_ecoli_benchmark``. During the benchmark, the report shows the benchmark progress.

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