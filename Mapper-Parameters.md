Teaser allows users to create mapper parameter sets, which allow simulataneously benchmarking multiple parameters for a mapper on a data set.

##Adding new parameter sets
Parameter should be stored in YAML files with names matching the pattern ``parameter_x.yaml``, ``x`` being a short descriptive name. In order to add them to Teaser, simply copy/download the file into the ``Teaser/setups`` directory.

##Usage in Web Interface
To test parameter sets using the Teaser web interface, simply choose them from the dropdown list in the "Evaluation" step.

##Usage in Command-Line
``./teaser.py my_config -lp`` lists the available parameter sets and exits.
``./teaser.py my_config -p bowtie2_default,bowtie2_generated`` tests Bowtie 2 using two parameter sets for the data sets defined in ``my_config``.

##Usage in Configuration
The list of parameter sets that should be executed can alternatively be set directly in the configuration, using the ``test_parameters`` field. For the Bowtie 2 example parameter sets, add the following lines to the end of your configuration file:
 
``
test_parameters:
  - bowtie2_default
  - bowtie2_generated
`` 