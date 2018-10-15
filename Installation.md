## Disclaimer

This software is not by any means production ready. It has been tested on the
University of Oslo Abel cluster and on Ubuntu. It may break in spectacular ways
without any warning. The author appreciates reports of successes and failures,
but may not have the capacity to assist with figuring out failures.


## Prerequisites

The following software is needed to run the Bifrost pipeline:

Pipeline prerequisites
  * Java 7 (necessary for Nextflow.io)
  * [Nextflow.io](https://www.nextflow.io/)

Software that the pipeline uses:
  * [Fastqc](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
  * [Multiqc](http://multiqc.info/)
  * [bbduk.sh](https://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/bbmap-guide/) from the BBMap package
  * [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)
  * [SPAdes](http://bioinf.spbau.ru/spades)
  * [BWA](http://bio-bwa.sourceforge.net/) with the mem option
  * [Pilon](https://github.com/broadinstitute/pilon)
  * [QUAST](http://quast.sourceforge.net/)
  * [ARIBA](https://github.com/sanger-pathogens/ariba)


Note: the software mentioned above either has to be available in the user's path,
or be included as a conda environment in one of the conda config files. More
information can be found on the [Configuration files](Configuration-files) page.
