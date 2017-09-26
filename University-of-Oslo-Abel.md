Bifrost can be used on the University of Oslo cluster.

## Users with access to the NN9305k project.

Nextflow is available in the project's bin directory. This means that it should be directly available on the command line to project users.

The current bifrost pipeline is available in the vi_src/Bifrost directory. The configuration file needed to run on the Abel cluster can also be found there. 

## Others

If you are not a member of the NN9305k project, you can still use Bifrost on abel. To do that, you will need to download Nextflow, ARIBA and the Bifrost package, as described on the Installation webpages. All the other third-party software is already available as modules.

## Options and modules

Note: accurate as of September 2017.

Nextflow.io is a java program, which needs access to java. To get access to the right java:

```
$ module load java/jdk1.7.0_80
```
For other modules and software, please see the [NVI's abel wiki](https://github.com/NorwegianVeterinaryInstitute/Info/wiki) for more information.

