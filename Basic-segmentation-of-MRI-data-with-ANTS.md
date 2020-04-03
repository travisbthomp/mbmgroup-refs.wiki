## What information is on this page?
We will discuss the step-by-step process of carrying out a basic segmentation of MRI data using antsCorticalThickness command included in [ANTs](http://stnava.github.io/ANTs/).

## Setting / checking installation and environment variables 

A guide to downloading and installing ANTs can be found here. 

For quick-and-easy installation, download and run the bash script [here](https://github.com/cookpa/antsInstallExample)

As with Freesurfer, ANTs utilised command line executables. So, ensure the ANTs bin is loaded into your shell setup. To do this, add the following to your setup file: 

`export ANTSPATH=/<directory>/install/bin/`

`export PATH=${ANTSPATH}:$PATH`

Restart the terminal and run `antsCorticalThickness.sh`. If the installation has run successfully, this command should produce the CorticalThickness help documentation. 

## Segmentation using antsCorticalThickness


## Output 
