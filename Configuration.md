Teaser is controlled using YAML configuration files. In the configuration file, the data sets, mappers and parameter settings are defined, and the evaluation process can be adapted.

## Example Configuration: Defining and testing a dataset
```
include:
  - teaser_base

teaser:
  tests:
    dros_mason:
       reference: /scratch/mate/refs/d_melanogaster.fasta
       platform: illumina
       read_length: 60
       snp_rate: 0.05
       sampling:
          ratio: 0.01
```