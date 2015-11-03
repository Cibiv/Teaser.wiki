##   Pre-configured Mappers
The following list includes the names and internal IDs of pre-configured (some of which also pre-installed) Mappers. The internal ID of each mapper is used to refer to it in configuration files or in command-line calls.

### Pre-configured and Pre-Installed
The following mappers are preconfigured and automatically installed alongside Teaser:

Mapper Name   | Teaser ID
------------- | -------------
BWA           | bwa
BWA-MEM       | bwamem
BWA-SW        | bwasw
Bowtie2       | bowtie2
NGM           | ngm

### Pre-Configured
The following mappers are preconfigured with Teaser. For usage, replace the content of the `bin` field in the definition of the mapper in `setups/base_mappers.yaml` with the path to the mapper executable on your system. We recommend simply moving the mapper executables in the `Teaser/software` directory.

Mapper Name   | Teaser ID
------------- | -------------
Bowtie        | bowtie
CUSHAW3       | cushaw3
Stampy        | stampy
segemehl      | segemehl