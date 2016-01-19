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

##Example: Multiple Advanced Data Sets, Evaluation Adaptions

```
description: Examples showcasing mapper differences across datasets
include: [base.yaml, base_mappers.yaml, base_ngm.yaml]
report: {directory: /home/CIBIV/moritz/public_html/paper_benchmarks, name: main}
sub_max_memory: 17000
teaser:
  dwgsim_path: software/dwgsim
  mason_path: software/mason
  reference_directory: /scratch/mate/refs
  test_directory: /scratch/mate/tests_paper
  tests:
    D1_n: {order: 3, paired: false, platform: illumina, read_length: 150, reference: /scratch/mate/refs/d_melanogaster.fasta,
      simulator: mason, title: D1}
    D2_n: {mutation_rate: 0.05, order: 5, paired: false, platform: illumina, read_length: 150,
      reference: /scratch/mate/refs/d_melanogaster.fasta, simulator: mason, title: D2}
    D3_n: {error_rate_mult: 2, order: 7, paired: false, platform: ion_torrent, read_length: 200,
      reference: /scratch/mate/refs/d_melanogaster.fasta, simulator: dwgsim, title: D3}
    D4_n: {order: 9, paired: false, platform: illumina, read_length: 22, reference: /scratch/mate/refs/d_melanogaster.fasta,
      simulator: mason, title: D4}
    H1_n: {mutation_indel_frac: 0.3, mutation_rate: 0.001, order: 1, paired: true,
      platform: illumina, read_length: 100, reference: /scratch/mate/refs/GRCh37.fa,
      simulator: dwgsim, title: H1}
    H2_n: {mutation_indel_frac: 0.7, mutation_rate: 0.001, order: 2, paired: false,
      platform: illumina, read_length: 100, reference: /scratch/mate/refs/GRCh37.fa,
      simulator: dwgsim, title: H2}
    M1_n: {order: 4, paired: false, platform: illumina, read_length: 150, reference: /scratch/mate/refs/m_musculus.fasta,
      simulator: mason, title: M1}
    M2_n: {mutation_rate: 0.05, order: 6, paired: false, platform: illumina, read_length: 150,
      reference: /scratch/mate/refs/m_musculus.fasta, simulator: mason, title: M2}
    M3_n: {error_rate_mult: 2, order: 8, paired: false, platform: ion_torrent, read_length: 200,
      reference: /scratch/mate/refs/m_musculus.fasta, simulator: dwgsim, title: M3}
    M4_n: {order: 10, paired: false, platform: illumina, read_length: 22, reference: /scratch/mate/refs/m_musculus.fasta,
      simulator: mason, title: M4}
test_directories: [tests_base, /scratch/mate/tests_paper]
test_mappers: [ngm, bowtie2, bwa, bwamem, bwasw]
threads: 4
title: Teaser Example Dataset Evaluation
```