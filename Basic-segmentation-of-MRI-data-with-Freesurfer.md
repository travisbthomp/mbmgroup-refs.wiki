## What information is on this page?
We will discuss the step-by-step process of carrying out a basic segmentation of MRI data using the mri-recon-all command included in [Freesurfer](https://surfer.nmr.mgh.harvard.edu/).

## Setting / checking Freesurfer environment variables

### Installation
If Freesurfer is not already installed on your machine, guidance can be found [here](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall). 
In addition to downloading and installing the code, a licence.txt file is necessary for executables to run. This can be obtained [here](https://surfer.nmr.mgh.harvard.edu/registration.html). Ensure that the licence file is present in the Freesurfer install folder. For example, if Freesurfer is installed in /usr/local/freesurfer, the licence file should be placed here. 

### Shell set-up
Freesurfer commands are command line executables. As such, for ease, ensure your terminal shall is configured to include Freesurfer commands. 

If your shell has already been configured, typing `recon-all --help` should output documentation for the recon-all function. If it does not, add the following to the terminals default setup file: 

`export FREESURFER_HOME=/usr/local/freesurfer`

`source $FREESURFER_HOME/SetUpFreeSurfer.sh` 

## Segmenting MRI data with Freesurfer

We will perform segmentation using by running the recon-all pipeline. The recon-all pipeline includes preprocessing, registration, subcortical segmentation, white-matter/grey-matter segmentation and cortical segmentation. 

To perform vanilla recon-all the following command can be used: 

`recon-all -all -i /home/chaggar/Documents/segmentation_working/CN_ADNI_127_S_0622/CN_2007_ADNI_127_S_0622.nii -subjid CN_ADNI_127_S_0622 -sd /home/chaggar/Documents/segmentation_working/freesurfer_output`

## What comes next?
Now that you have segmented some MRI data with Freesurfer you should proceed to [segment the same MRI data with ANTs](https://github.com/travisbthomp/mbmgroup-refs/wiki/Basic-segmentation-of-MRI-data-with-ANTS).