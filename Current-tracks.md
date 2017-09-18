## Current tracks

The pipeline has been developed as a series of tracks, where each track has a specific input and a set of logically connected analyses. Each track comes with its own nextflow script and a separate config file, which is used to specify inputs and software options for that specific run.

The current pipeline contains the following tracks:
  * Track One: Quality control
     * [Fastqc](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is run on all input files. Once fastqc is done, a python script is run that analyzes the fastqc output to collect stats on warnings, failures, and helps pinpoint bad runs.
  * Track Two: Assembly
     * Sequences are trimmed with [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic) before assembly with [SPAdes](http://bioinf.spbau.ru/spades). The user can modify most options to both Trimmomatic and SPAdes as they see fit. This is done by modifying options in the input config file. Once all assemblies are completed, [QUAST](http://quast.sourceforge.net/quast) is run to evaluate results. 
  * Track Three: MLST, virulence and AMR annotation
     * The software [ARIBA](https://github.com/sanger-pathogens/ariba) is used to annotate MLST, virulence and AMR directly from reads. The user must specify species, which AMR and virulence database to use, and in the case of *E. coli*, which of the two available MLST schemas to use. 
  

### Planned features:

The following features are planned for future releases:
  * Species identification
  * SNP tree analyses, probably both with parsnp and kSNP
  * Pan-genome analysis, probably using ROARY