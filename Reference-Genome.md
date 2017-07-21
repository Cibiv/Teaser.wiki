## Adding a new genome
To add a new genome for benchmarking with Teaser, copy the uncompressed `.fa`/`.fasta` file in the `references` directory. 

## Benchmarking mappers on the new genome
* In the Web GUI, the newly added reference will show up on the data set creation page after reloading the page.
* In manual data set configuration, the `reference:` field is relative to the `reference` directory and should be set to the name of the added FASTA file. 

## Precomputed Index Files
When mapping reads to a reference sequence for the first time, mappers will require a significant amount of time for building a reference index. 

To reduce this, we provide the complete set of index files bundled with the original reference for selected organisms at http://www.cibiv.at/software/teaser/references. After downloading the package for your desired reference genome, simply extract the archive and place all the files in the `Teaser/references` directory. 

