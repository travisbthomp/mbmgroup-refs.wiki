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

### Vanilla recon-all
To perform vanilla recon-all the following command can be used: 

`recon-all -all -i <input path> -subjid <subject id> -sd <subject directory>`

`-i` input path -- path to input file, including file name and extension. 
e.g.
`-i /home/directory/subject/image.nii`

`-subjid` subject id -- an output will be made with the given subject id
e.g. 
`-subjid my_name`

`-sd` subject directory -- the output directory into which the subject id output directory will be made
e.g. 
`sd /home/directory/freesurfer_output/`

### Optional Extensions 

A full list of optional extensions is provided on the [recon-all documentation](https://surfer.nmr.mgh.harvard.edu/fswiki/recon-all), for our purpose we utilise the following:

* `-parallel` -- parallelise recon-all pipeline

* `-openmp` -- number of cores used; e.g. `-openmp 2`

* `-hippocampal-subfields-T1` -- include segmentation of hippocampal subfields in segmentation 

* `-mprage` -- Optimise recon-all for NIfTI images acquired with the MPRAGE protocol

For example, to run recon-all with hippocampal segmentation, optimised to use 2 cores, the following command would be run: 

`recon-all -all -i /home/directory/subject/image.nii -hippocampal-subfields-T1 -openmp 4 -parallel -subjid       
subject_id -sd /home/directory/freesurfer_output`

Vanilla recon-all can 7+ hours to run to completion. Utilising `-parallel` and `-openmp` can reduce this to 3-4 hours. 

## Output

The output of recon-all will be a directory with the following structure: 
Subject ID
├── label \
├── mri \
│   ├── orig \
│   └── transforms \
│       └── bak \
├── scripts \
├── stats \
├── surf \
├── tmp \
├── touch \
└── trash \


## What comes next?
Now that you have segmented some MRI data with Freesurfer you should proceed to [segment the same MRI data with ANTs](https://github.com/travisbthomp/mbmgroup-refs/wiki/Basic-segmentation-of-MRI-data-with-ANTS).