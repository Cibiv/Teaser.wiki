Teaser comes with a number of [[pre-installed|Preconfigured Mappers]] and [[pre-configured|Preconfigured Mappers]] mappers. This page shows how to select the mappers that should be benchmarked and how support for new mappers can be added.

##Adding existing Mapper Definitions to Teaser
Individual mapper definitions should be stored in YAML files with names matching the pattern ``mapper_x.yaml``, ``x`` being a short descriptive name. In order to add a mapper definition file to Teaser, simply copy the file into the ``Teaser/setups`` directory.

Please note that the executable for the mapper must be manually placed in the `Teaser/software` directory. Ideally, the provider of the mapper definition file will also include the respective executable file / build instructions.

##Benchmarking Mappers: Web Interface
To benchmark individual mappers using the Teaser web interface, simply choose them from the dropdown list in the "Evaluation" step. Please note that the web interface must be restarted in order for newly added mappers to appear.

##Benchmarking Mappers: Command-Line mode
See [[Command Line]] for general information.

``./teaser.py my_config -lm`` lists the available mappers and quits.

``./teaser.py my_config -m bwa,bwamem`` will benchmark BWA and BWA-MEM for the data sets defined in ``my_config``.

##Benchmarking Mappers: Using the Configuration File
The list of mappers that should be benchmarked can alternatively be set directly in the configuration, using the ``test_mappers`` field. For example:
 
```
test_mappers:
  - bowtie2
  - ngm
```

##Mapper Definition: Fields
To define a new mapper, add a subsection to the ``mapper`` section in the main configuration. The following fields need to be set individually for each mapper:

Field            | Description
-----------------|------------------------
bin              | Path to be mapper executable file(s).
index_files      | List of reference sequence index files the mapper requires for mapping reads to a reference. Used to detect whether or not indexing needs to be performed.
command_index    | Command for generating reference sequence index if one or more ``index_files`` are missing
command          | Command for mapping single-end reads
command_multi_read_files | Command for mapping paired-end reads
param_paired     | Additional parameter that will be appended to the command when mapping paired-end reads

##Mapper Definition: Placeholders

Placeholder      | Description
-----------------|-----------------------
(b) / (b1),(b2),... | Mapper binary path
(r)              | Reference sequence filename (.fasta)
(q) / (q1),(q2)  | Query (reads) filename (.fastq)
(o)              | Output filename (.sam)
(t)              | Allowed thread count
(x)              | Additional parameters


##Example Mapper Definition: Stampy

```
mappers:
  stampy:
     title: "Stampy"
     type: MapperGeneric
     bin: /software/local/bin/stampy
     index_files:
       - (r)_o.stidx
       - (r)_o.sthash
     command_index: (b) -G (r)_o (r); (b) -g (r)_o -H (r)_o
     command: (b) (x) -t (t) -g (r)_o -h (r)_o -M (q) -o (o)
     command_multi_read_files: (b) (x) -t (t) -g (r)_o -h (r)_o -o (o) -M (q1) (q2)
     command_cleanup: ''
     param_paired: ''

```
