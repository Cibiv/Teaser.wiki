Teaser is controlled using YAML configuration files. In the configuration file, the data sets, mappers and parameter settings are defined, and the evaluation process can be adapted. The Teaser web interface provides a graphical interface for the creation of these configuration files. 

This page gives a few examples for configuration files and descriptions for the available sections and fields.

## Running Teaser
To run Teaser, use the name of the configuration file as command-line parameter:

```./teaser.py my_configuration.yaml```

We recommend placing configuration files in the `Teaser/setups` directory.
Teaser will by default place results in the `Teaser/reports` directory.
Simulated read data and intermediate files are placed in the `Teaser/tests_generated` directory.

## Example: Defining a Simple Data Set
This example shows a configuration file for testing a simulated data set. Given this configuration, Teaser will automatically simulate reads, evaluate mappers and generate a report. For details on how to define and import simulated or real data sets, see [[Defining and Importing Data Sets]]. Further, the [[Data Set Parameters]] page contains a list of parameters for the built-in simulation provided by Teaser.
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

For testing this data set, copy the configuration from above into a new file ``Teaser/setups/my_ecoli_benchmark.yaml``. Then, execute ``./teaser.py my_ecoli_benchmark``. After the process finished, you can view the report in ``Teaser/reports/my_ecoli_benchmark``.

## Command-Line Parameters
While most aspects of Teaser are controlled through the configuration file, there is a number of useful command-line parameters:

Parameter | Description
----------| -----------
-fg       | Override existing data sets. Used to apply changes to an already existing data set
-fr       | Force running all mappers for all data sets, even if cached results exist