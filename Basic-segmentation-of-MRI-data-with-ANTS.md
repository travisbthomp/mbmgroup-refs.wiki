## What information is on this page?
We will discuss the step-by-step process of carrying out a basic segmentation of MRI data using antsCorticalThickness command included in [ANTs](http://stnava.github.io/ANTs/).

## Setting / checking installation and environment variables 

### Installation
A guide to downloading and installing ANTs can be found [here](https://github.com/ANTsX/ANTs/wiki/Compiling-ANTs-on-Linux-and-Mac-OS). 

For quick-and-easy installation, download and run the bash script [here](https://github.com/cookpa/antsInstallExample)

As with Freesurfer, ANTs utilised command line executables. So, ensure the ANTs bin is loaded into your shell setup. To do this, add the following to your setup file: 

`export ANTSPATH=/<directory>/install/bin/`

`export PATH=${ANTSPATH}:$PATH`

Restart the terminal and run `antsCorticalThickness.sh`. If the installation has run successfully, this command should produce the CorticalThickness help documentation. 

### Additional Files
To perform segmentation, you will also need to download some additional files. Follow [this](https://osf.io/rh9km/) link and download OASIS-30_Atropos_template. This directory should contain: 
* Brain and cerebellum probability mask 
* Brain and cerebellum extraction mask
* Registration templates
* Segmentation priors

## Segmentation using antsCorticalThickness

For reference, our directory is set up in the following way: 

subject_directory \
├── image.nii \
└── OASIS-30_Atropos_template \
├───├── README.txt \
├───├── T_template0_BrainCerebellumExtractionMask.nii.gz \
├───├── T_template0_BrainCerebellumMask.nii.gz \
├───├── T_template0_BrainCerebellum.nii.gz \
├───├── T_template0_BrainCerebellumProbabilityMask.nii.gz \
├───├── T_template0_BrainCerebellumRegistrationMask.nii.gz \
├───├── T_template0_glm_4labelsJointFusion.nii.gz \
├───├── T_template0_glm_6labelsJointFusion.nii.gz \
├───└── T_template0.nii.gz \
├───└── Priors2 \
├───────├── priors1.nii.gz \
├───────├── priors2.nii.gz \
├───────├── priors3.nii.gz \
├───────├── priors4.nii.gz \
├───────├── priors5.nii.gz \
└───────└── priors6.nii.gz 

To run the antsCorticalThickness pipeline, run the following command (lines split for readability): 

`antsCorticalThickness.sh` \
`-a /subject_directory/AD_ADNI_002_S_1018.nii` \
`-m /subject_directory/OASIS-30_Atropos_template/T_template0_BrainCerebellumProbabilityMask.nii.gz` \
`-e /subject_directory/OASIS-30_Atropos_template/T_template0.nii.gz` \
`-d 3` \
`-f /subject_directory/OASIS-30_Atropos_template/T_template0_BrainCerebellumExtractionMask.nii.gz` \
`-s nii.gz` \
`-o ants_output/` \
`-p /subject_directory/OASIS-30_Atropos_template/Priors2/prior%d.nii.gz` \
`-t /subject_directory/OASIS-30_Atropos_template/T_template0_BrainCerebellum.nii.gz'`



By default, ANTs will use the all of the cores available for multi-threading. However, if you wish to specify these manually, you can do so by setting the ITK_GLOBAL_DEFAULT_NUMBER_OF_THREADS environment variable. For example, if one wishes to use 4 cores, type the following before executing antsCorticalThickness.sh: 

`export ITK_GLOBAL_DEFAULT_NUMBER_OF_THREADS=2`
