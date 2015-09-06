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
