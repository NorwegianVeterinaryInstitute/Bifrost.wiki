# Configs

The Bifrost pipeline uses two different types of config files:


## Computer executor file

**Note:** this file is optional when running on a local computer.

This file contains the information needed to run on a computer, either a local one or a cluster computer. This information is needed by nextflow. You can find more information on this on the [Nextflow.io](https://www.nextflow.io/docs/latest/executor.html) webpages.

A sample executor file is included with the code, and more samples can be found below.

## Input configuration file

This file contains information regarding data that is to be processed, as well as options to programs. 

-----
## Sample executor files

### Sample University of Oslo Abel slurm executor

```
process {
  executor='slurm'
  time = '10m'
  clusterOptions = '--job-name=nxf_test --account=nn9305k --mem-per-cpu=3140'
} 
```

Explanation:







