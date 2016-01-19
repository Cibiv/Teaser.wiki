## Example: Defining a Simple Data Set
This example shows a configuration file for benchmarking a simulated data set. Given this configuration, Teaser will automatically simulate reads, evaluate mappers and generate a report. For details on how to define and import simulated or real data sets, see [[Configuring Data Sets]]. Further, the [[Table of Data Set Parameters]] page contains a list of parameters for the built-in simulation provided by Teaser.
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

