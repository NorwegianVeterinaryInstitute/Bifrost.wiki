# How to run Bifrost

## Input

These are the different inputs needed to run the Bifrost pipeline:

  * The bifrost scripts
  * A computer specific config file (example name here is nextflow.conf)
  * An input file describing program options and the input data set (example name here is inputs.conf)

Sample nextflow.conf and inputs.conf files can be found on the [[Configs|Configs]] page.

Your nextflow.conf file should either be in the same directory as the bifrost.nf script, or in the directory from which you are running the script. Nextflow will merge together what's in your nextflow.conf and your inputs.conf file. These two files have for this pipeline been split in two, so that the user will not have to change a working computer specific file when running on a new data set.

### How to run

Location: you should be in the directory where you want the output produced. 

```
nextflow run <path to bifrost scripts>/bifrost.nf -c <path to computer config file>/inputs.conf 
```

## Output

You will end up with the following output directories:

  * Fastqc_raw
  * Trimmed
  * Fastqc_trimmed
  * Spades
  * MLST
  * AMR