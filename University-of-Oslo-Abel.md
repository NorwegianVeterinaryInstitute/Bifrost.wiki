# Usage on the University of Oslo Abel cluster

Bifrost can be used on the University of Oslo cluster.

## Users with access to the NN9305k project.

Nextflow is available in the project's bin directory. This means that it should be directly available on the command line to project users.

The current bifrost pipeline is available in the software/bifrost directory. The configuration file needed to run on the Abel cluster can also be found there. 

## Others

If you are not a member of the NN9305k project, you can still use Bifrost on abel. To do that, you will need to download Nextflow, ARIBA and the Bifrost package, as described on the Installation webpages. All the other third-party software is already available as modules.

## Options and modules

Note: accurate as of March 2017.

Nextflow.io is a java program, which needs access to java. To get access to the right java:

```
$ module load java/jdk1.7.0_80
```

You will run nextflow from a login node. You need to tune the memory usage of java to ensure that it actually runs:

```
$ export NXF_OPTS='-Xms512M -Xmx4G'
```

