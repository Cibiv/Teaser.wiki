This page shows examples for a variety of configuration files.

##Simple E. coli benchmark
```
include:
  - base_teaser.yaml

teaser:
   tests:
      ecoli_test:
         reference: E_coli.fasta

evaluation:
   pos_threshold: 10

threads: 1

report: {name: example_ecoli}
```