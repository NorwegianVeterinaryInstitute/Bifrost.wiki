# Disclaimer

This is pre-publication software that is currently under active development. Use it at your own risk. Bug reports are welcome, but a user cannot depend on getting support at this time.

# The Bifrost genomic epidemiology pipeline

Pipeline for analyzing genomic read sets for public and animal health purposes.

Author: Karin Lagesen, @karinlag

Contact information: please submit an issue, and the author will get back to you.

***
## For University of Oslo Abel users

This software is already available at the UiO Abel cluster. Please see the [[University of Oslo Abel| University-of-Oslo-Abel]] pages for how to run the software on the cluster.

## Installation

For installation, see the Installation pages. Please note: this software has at the time of writing (March 2017) not been tested on any other systems than Ubuntu and on the University of Oslo/Abel cluster (i.e. under slurm)


## Synopsis

This software uses the [Nextflow.io](https://www.nextflow.io/) workflow system to run various analyses appropriate for genomic epidemiology and comparative microbiology purposes. The Nextflow system allows for running the same pipeline on a local computer and on a cluster without changing the code. 

### Current capabilities

The current pipeline contains the following features:
  * Quality control
     * [Fastqc](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is run on all input files, followed by an analysis of the results to help pinpoint bad runs.
  * Assembly
     * Sequences are trimmed with [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic) before assembly with [SPAdes](http://bioinf.spbau.ru/spades). The user can modify most options to both Trimmomatic and SPAdes as they see fit. Once all assemblies are completed, a coverage and N50 analysis is done. 
  * MLST annotation
     * The software [ARIBA](https://github.com/sanger-pathogens/ariba) is used to annotate MLSTs directly from reads. The user must specify species, and in the case of *E. coli*, the user has to specify the MLST schema.
  * Antibiotic resistance profiling
    * The software [ARIBA](https://github.com/sanger-pathogens/ariba) is used to annotate AMR genes directly from reads. 

### Planned features:

The following features are planned for future releases:
  * Species identification
  * SNP tree analyses, probably both with parsnp and kSNP
  * Pan-genome analysis, probably using ROARY


***


