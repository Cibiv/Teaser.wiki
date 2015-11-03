Teaser is controlled using [YAML](http://yaml.org/) configuration files. In the configuration files, data sets, mappers and parameter settings are defined, and the evaluation process can be adapted. The Teaser web interface provides a graphical interface for the creation of configuration files. 

This page shows how to run Teaser from the command line and gives an introduction and examples for creating configuration files. 

## Running Teaser
To run Teaser, use the name of a configuration file as command-line parameter:

```./teaser.py my_configuration.yaml```

We recommend placing configuration files in the `Teaser/setups` directory.

Teaser will by default place results in the `Teaser/reports` directory.

Teaserr will by default place simulated read data and intermediate files in the `Teaser/tests_generated` directory.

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