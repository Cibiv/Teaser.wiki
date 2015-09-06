Teaser can test mappers for simulated and real data. The main difference is that for simulated data, Teaser uses the source position of each read as given by the simulator, as gold standard for evaluating if a read was mapped correctly. For simulated data, users can either choose to use the built-in simulation pipeline (Mason or DWGSIM) or to import a custom simulation.

#Built-in Simulation
The built-in simulation of Teaser allows defining a data set through a number of parameters.

##Configuration
To add a simulated data set, add a new subsection to the teaser.tests section in the setup.

##Example
```
teaser:
  tests:
    my_ecoli_dataset: #Internal name of the data set
       reference: E_coli.fasta
       platform: illumina
       simulator: mason
       paired: No
       read_length: 150
       mutation_rate: 0.05
       mutation_indel_frac: 0.02

       sampling:
          enable: Yes
          ratio: 0.15

       #(Optional) Title of the data set to be shown in reports
       title: Dros Test
```