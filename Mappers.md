Teaser comes with a number of pre-installed and pre-configured mappers. This page shows how to select the mappers that should be benchmarked and how support for new mappers can be added.

##Adding existing Mapper Definitions to Teaser
Individual mapper definitions should be stored in YAML files with names matching the pattern ``mapper_x.yaml``, ``x`` being a short descriptive name. In order to add a mapper definition file to Teaser, simply copy the file into the ``Teaser/setups`` directory.

##Using Mappers: Web Interface
To test individual mappers using the Teaser web interface, simply choose them from the dropdown list in the "Evaluation" step. The web interface must be restarted in order for newly added mappers to appear.

##Using Mappers: Command-Line mode
See [[Command Line]] for general information.

``./teaser.py my_config -lm`` lists the available mappers and quits.

``./teaser.py my_config -m bwa,bwamem`` will benchmark BWA and BWA-MEM for the data sets defined in ``my_config``.

##Using Mappers: In Configuration
The list of mappers that should be benchmarked can alternatively be set directly in the configuration, using the ``test_mappers`` field. For example:
 
```
test_mappers:
  - bowtie2
  - ngm
```
