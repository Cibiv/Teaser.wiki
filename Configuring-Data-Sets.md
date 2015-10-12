**Note:** This page concerns defining data sets manually in the Teaser configuration. For most cases, we suggest using the graphical web interface instead. The web interface can also be used to only generate the desired configuration file, which can then be moved and executed on any other machine.

Teaser can benchmark mappers for simulated and real data. The main difference is that for simulated data, Teaser uses the source position of each read as given by the simulator, as gold standard for evaluating if a read was mapped correctly. For simulated data, users can either choose to use the built-in simulation pipeline (Mason or DWGSIM) or to import a custom simulation.

##Built-in Simulation
The built-in simulation of Teaser allows defining a data set through a number of parameters such as sequencing platform, read length and mutation rates. Internally, Mason and DWGSIM are used as simulators.

###Configuration
To add a simulated data set, add a new subsection to the teaser.tests section in the configuration file. The type field is by default already set to `simulated_teaser`.

###Example
```
include:
  - base_teaser

teaser:
  tests:
    my_customized_ecoli_dataset: #Internal name of the data set
       type: simulated_teaser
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

evaluation:
   threshold: 75
```

##Custom Simulation
To important a custom simulation, Teaser requires read file(s) in FASTQ format, and the gold standard file in SAM format. The gold standard file should contain an entry for each read, most importantly having the RNAME and POS fields set to the simulated source position.

Teaser does not apply subsampling to custom simulations. Read-files are imported directly.

###Configuration
Set the `type` field of the data set to `simulated_custom`, the `import_read_files` to a list containing the absolute paths to either one or two FASTQ files (the `paired` field must be set to `Yes` or `No` accordingly). `import_gold_standard_file` should be set to the absolute path of the SAM file containing the simulated source positions for each read. Teaser will create copies of these files during the import process.

###Example
```
include:
  - base_teaser

teaser:
   tests:
      #Custom simulation import example 1
      custom_se:
         type: simulated_custom
         reference: E_coli.fasta
         paired: No
         import_read_files: [/path/to/my/reads.fastq]
         import_gold_standard_file: /path/to/my/alignments.sam

      #Custom simulation import example 2
      custom_pe:
         type: simulated_custom
         reference: E_coli.fasta
         paired: Yes
         import_read_files: [/path/to/my/reads1.fastq,/path/to/my/reads2.fastq]
         import_gold_standard_file: /path/to/my/alignments.sam
```

##Real Read Data
For real read data, Teaser cannot evaluate correctness of alignments. However, the mapped percentage of reads and performance metrics are available and may be useful for a comparison with results from a simulation.

###Configuration
Set the `type` field of the data set to `real`, the `import_read_files` to a list containing the absolute paths to either one or two FASTQ files (the `paired` field must be set to `Yes` or `No` accordingly). By default, Teaser will automatically sample a number of reads from the input.

###Example
```
include:
  - base_teaser

teaser:
   tests:
      #Real data import example 1
      #Default. This will calculate the read count to sample 
      #based on estimated average read length and size of the reference.
      real_se:
         type: real
         reference: E_coli.fasta
         paired: No
         import_read_files: [/path/to/my/reads.fastq]

      #Real data import example 2
      #Sample 10000 reads
      real_se_use_custom:
         type: real
         reference: E_coli.fasta
         paired: No
         import_read_files: [/path/to/my/reads.fastq]
         read_count: 10000

      #Real data import example 3
      #Sampling disabled - all reads will be imported
      real_se_use_all:
         type: real
         reference: E_coli.fasta
         paired: No
         import_read_files: [/path/to/my/reads.fastq]
         sampling: {enable: No}

      #Real data import example 4
      #Paired-end example
      real_pe:
         type: real
         reference: E_coli.fasta
         paired: Yes
         import_read_files: [/path/to/my/reads_1.fastq,/path/to/my/reads_2.fastq]
```