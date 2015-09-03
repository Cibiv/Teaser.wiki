Teaser is controlled using YAML configuration files. In the configuration file, the data sets, mappers and parameter settings are defined, and the evaluation process can be adapted.  

This page gives a few examples for configuration files. For the full list of parameters, see:

## Running Teaser
To run Teaser, use the name of the configuration file as command-line parameter:

```./teaser.py my_configuration.yaml```

We recommend placing configuration files in the `setups` directory in the Teaser main directory.

## Basic Configuration
For new users, we recommend adopting the basic Teaser configuration by adding the following two lines to the beginning of the configuration file:
```
include:
  - base_teaser
```

This will import the mappers and simulation methods as described in the Teaser publication.

## Example Configuration: Defining a data set
This example shows how to create a customized data set. Given this configuration, Teaser will automatically simulate reads, evaluate mappers and generate a report.
```
include:
  - base_teaser

teaser:
  tests:
    my_dros_dataset:
       reference: /path/to/reference_genome/d_melanogaster.fasta
       platform: illumina
       simulator: mason
       paired: No
       read_length: 150
       mutation_rate: 0.05
       mutation_indel_frac: 0.02

report:
   directory: reports
   name: my_dros_report
```