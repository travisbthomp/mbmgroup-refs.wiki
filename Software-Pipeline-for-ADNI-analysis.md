This page describes the software available in the master branch (and development branch for recent updates). 

## Installation 

To install the python tools implemented in this software package, do the following: 

1. First, you will need to download the repository. To do this, either download the git repository or open a terminal session and run 
`git clone https://github.com/travisbthomp/mbmgroup-refs.git` 
This will clone the git repository into your current working directory. 
Switch to either master or development branch with 
`git checkout <branch name>` 

2. Set up a python virtual environment in the desired working directory with 
`python3 -m venv env` 
and activate the environment 
`source env/bin/activate` 

3. To install the software package in this virtual environment, run the following command: 
`pip install .` 


The software pipeline also makes use of SPM, a MATLAB toolbox for brain imaging. Make sure you have this installed from [here](https://www.fil.ion.ucl.ac.uk/spm/software/spm12/)

After you have done this, you will need to add SPM to the MATLAB path. To do this, use the following commands: 

`addpath(<path to spm>)`
`savepath`

## Downloading ADNI data

The software pipeline has primarily been designed for the analysis of ADNI data. You will need access to ADNI (which can be obtained [here](http://adni.loni.usc.edu/data-samples/access-data/). 

If you are downloaded MRI data, we suggest procuring raw 3D NIfTI volumes, preferably obtained with the MPRAGE protocol. If you are downloaded PET data, we suggest procuring maximally preprocessed data, labelled _Coreg, Avg, Std Img and Vox Siz, Uniform Resolution_. Additionally, be sre to download NIfTI images, as opposed to dicom images. 

We recommend saving each set of data into an individual collection, which can be separately downloaded and will contain their own csv files containing data information. 

Once downloaded, you can use the script `ADNI_directory_organisation.py` to organise the files into a directory: 

|-Target Directory \\
|--|-<Group>_<Subject_1_ID> \\
|--|--|<Subject_1_ID>.nii \\
|--. \\
|--. \\
|--. \\
|--|-<Group>_<Subject_N_ID> \\ 
|--|--|<Subject_N_ID>.nii 

This page will continue to be updated in the near future... 
