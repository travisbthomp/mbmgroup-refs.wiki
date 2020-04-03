## What information is on this page?
We will discuss the step-by-step process of carrying out a basic segmentation of MRI data using antsCorticalThickness command included in [ANTs](http://stnava.github.io/ANTs/).

## Setting / checking installation and environment variables 

A guide to downloading and installing ANTs can be found here. 

For quick-and-easy installation, download and run the bash script [here](https://github.com/cookpa/antsInstallExample)

As with Freesurfer, ANTs utilised command line executables. So, ensure the ANTs bin is loaded into your shell setup. To do this, add the following to your setup file: 

`export ANTSPATH=/<directory>/install/bin/`

`export PATH=${ANTSPATH}:$PATH`

Restart the terminal and run `antsCorticalThickness.sh`. If the installation has run successfully, this command should produce the CorticalThickness help documentation. 

To perform segmentation, you will also need to download some additional files. Follow [this](https://osf.io/rh9km/) link and download OASIS-30_Atropos_template. This directory should contain: 
* Brain and cerebellum probability mask 
* Brain and cerebellum extraction mask
* Registration templates
* Segmentation priors

## Segmentation using antsCorticalThickness

`antsCorticalThickness.sh` \
`-a /<path>/AD_ADNI_002_S_1018.nii` \
`-m /<path>/OASIS-30_Atropos_template/T_template0_BrainCerebellumProbabilityMask.nii.gz` \
`-e /<path>/OASIS-30_Atropos_template/T_template0.nii.gz` \
`-d 3` \
`-f /<path>/OASIS-30_Atropos_template/T_template0_BrainCerebellumExtractionMask.nii.gz` \
`-s nii.gz` \
`-o ANTS_` \
`-p /<path>/OASIS-30_Atropos_template/Priors2/prior%d.nii.gz` \
`-t /<path>/OASIS-30_Atropos_template/T_template0_BrainCerebellum.nii.gz'`

## Output 
