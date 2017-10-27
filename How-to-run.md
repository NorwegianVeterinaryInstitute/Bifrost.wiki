## Input

These are the different inputs needed to run the Bifrost pipeline:

  * The Bifrost track scripts
  * A computer specific profile file (should be linked to in nextflow.conf, see conf directory)
  * An input file describing program options and the input data set (see conf directory for templates)

Sample configuration files can be found in the conf directory.

Your input config file should either be in the same directory as the track nextflow script, or in the directory from which you are running the script. 

### Running on a subset of your data

In case you want to run on just a couple of your samples, the easiest way is to create a new directory somewhere, and then create symbolic links to the files you want to run.

```
mkdir name_of_directory
cd name_of_directory

#then, per fastq file that you want to run on, do
ln -s path/to/file/fastq_filename .
```
Please note the dot (period) at the end of the last command.

### How to ensure that the path to your input files are correct

Run `ls template_input_pattern`. If the pattern is correct, you should see a list of your files.

### How to run

Location: you should be in the directory where you want the output produced. 

File name aliases used for example command line:
* track_file.nf: the bifrost nextflow track file that should be run.
* input.config: this file is a copy of one of the track template files found in the conf directory. This file has been edited by the user to include the path to the input files, as well as any software option changes. This file needs to be modified for each new data set the pipeline is run on. 
* profile: this is the computer system specific executor file. The full name of the file is profile.config, but in the command line below, only the part before .config should be given. This file contains information regarding where software is, how much CPU and memory to use, and so on. Users should only need to edit this file once when starting working on a new computer system. 
* path_to_bifrost_software: location of where the Bifrost software lives (i.e. the last directory name should be Bifrost).
* output_directory_name: name of the output directory that will be created.

### Command line example
```
path_to_bifrost_software/run_track.sh track_file.nf input.config profile output_directory_name
```

## Output

The output will be found in the output directory as specified in the command line. To find out more about what output is produced per track, see the [Current tracks](Current-tracks) page.