## Disclaimer

This software is not by any means production ready. It has been tested on the University of Oslo Abel cluster and on Ubuntu. It may break in spectacular ways without any warning. The author appreciates reports of successes and failures, but may not have the capacity to assist with figuring out failures.


## Prerequisites

The following software is needed to run the Bifrost pipeline:

Pipeline prerequisites
  * Java 7 (necessary for Nextflow.io)
  * [Nextflow.io](https://www.nextflow.io/)
  * Python3
  * Biopython for python3

Software that the pipeline uses:
  * [Fastqc](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
  * [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic)
  * [SPAdes](http://bioinf.spbau.ru/spades)
  * [QUAST](http://quast.sourceforge.net/)
  * [ARIBA](https://github.com/sanger-pathogens/ariba)

Note: ARIBA comes with its own set of dependencies that has to be satisfied.

Note: the software mentioned above either has to be available in the user's path, or the executables specified in the config files, or be loaded via the 'module' system. More information can be found on the [Configuration files](Configuration-files) page.

## Suggested setup for python software, including ARIBA

The author has had good experience with running this using Anaconda 3. Using conda, I've created an environment which includes all of the python packages that is needed. I can then do 'pip install ariba' to get that one up and running. This environment should then be activated before running the pipeline.



