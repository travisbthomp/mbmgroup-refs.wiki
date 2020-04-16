# What is on this page
This page offers a step-by-step guide to acquiring, and setting up, the basic tools you will need in order to carry out the atrophy analysis pipeline.  

# MRI image set
It is assumed that you have on hand sample MRI data for (a) a control (likely cognitively normal) population and (b) a diseased (likely MCI or AD) population.  Data can be obtained by applying to, for instance, the [Adni](http://adni.loni.usc.edu/) neuroimaging initiative or the [UK Biobank](https://www.ukbiobank.ac.uk/). 

# Tools for segmenting MRI images
The first step in the [conceptual atrophy analysis pipeline](https://github.com/travisbthomp/mbmgroup-refs/wiki/Atrophy-Analysis-Conceptual-Pipeline) is segmentation of the MRI images.  To carry out the segmentation will use [Freesurfer](https://surfer.nmr.mgh.harvard.edu/), [ANTs](http://stnava.github.io/ANTs/) and Mindboggle. 

## Freesurfer
If Freesurfer is not already installed on your machine, guidance can be found [here](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall).
 
In addition to downloading and installing the code, a licence.txt file is necessary for executables to run. This can be obtained [here](https://surfer.nmr.mgh.harvard.edu/registration.html). Ensure that the licence file is present in the Freesurfer install folder. For example, if Freesurfer is installed in /usr/local/freesurfer, the licence file should be placed here. 

Freesurfer commands are command line executables. As such, check your terminal shell is configured to include Freesurfer commands. You'll need to access your shell setup file. For a bash terminal, you can do this with the following commands: 

`cd ~`\
`vim .bashrc` 

This should open a vim editor with the .bashrc file. Assuming Freesurfer is installed in /usr/local, add the lines below to the end of the file: 

`# Freesurfer set-up`\
`export FREESURFER_HOME=/usr/local/freesurfer`\
`source $FREESURFER_HOME/SetUpFreeSurfer.sh` 

Exit and save the vim editor with `esc` followed by `:wq`. Restart the terminal or type `source .bashrc` and try running the `recon-all` Freesurfer command. If the installation has been successful, this command should display documentation for using recon-all. 
## ANTs
A guide to downloading and installing ANTs can be found [here](https://github.com/ANTsX/ANTs/wiki/Compiling-ANTs-on-Linux-and-Mac-OS). 

For quick-and-easy installation, download and run the bash script [here](https://github.com/cookpa/antsInstallExample)

As with Freesurfer, ANTs utilised command line executables. So, ensure the ANTs bin is loaded into your shell setup file. To do this is similar to the above: 

`cd ~`\
`vim .bashrc` 

And add the ANTs path to the end of the file: 

`# ANTs set-up`\
`export ANTSPATH=/<directory>/install/bin/`\
`export PATH=${ANTSPATH}:$PATH`

Exit and save the vim editor with `esc` followed by `:wq`. Restart the terminal or type `source .bashrc` and try running the `antsCorticaThickness.sh`.If the installation has run successfully, this command should produce the CorticalThickness help documentation. 

### Additional Files

To perform segmentation, you will also need to download some additional files. Follow this [link](https://osf.io/rh9km/) and download OASIS-30_Atropos_template. This directory should contain the following: 

OASIS-30_Atropos_template \
├── README.txt \
├── T_template0_BrainCerebellumExtractionMask.nii.gz \
├── T_template0_BrainCerebellumMask.nii.gz \
├── T_template0_BrainCerebellum.nii.gz \
├── T_template0_BrainCerebellumProbabilityMask.nii.gz \
├── T_template0_BrainCerebellumRegistrationMask.nii.gz \
├── T_template0_glm_4labelsJointFusion.nii.gz \
├── T_template0_glm_6labelsJointFusion.nii.gz \
└── T_template0.nii.gz \
└── Priors2 \
├───├── priors1.nii.gz \
├───├── priors2.nii.gz \
├───├── priors3.nii.gz \
├───├── priors4.nii.gz \
├───├── priors5.nii.gz \
└───└── priors6.nii.gz 


## Mindboggle

### Install Docker
First, make sure docker is installed on your machine. 

For Ubuntu and other Linux installation, see [here](https://docs.docker.com/install/linux/docker-ce/ubuntu/).

For Mac installation, try this [tutorial](https://medium.com/@yutafujii_59175/a-complete-one-by-one-guide-to-install-docker-on-your-mac-os-using-homebrew-e818eb4cfc3). I recommend installing through brew instead of using the Docker app, since the scan eat storage. 

To see if this has worked, try `docker --version`. This should return the version of your current docker installation. 

The default machine will be set up with 1GB of RAM and access to 1 core. To edit these, use the following commands in terminal: 

`VBoxManage modifyvm default --cpus <cpu allocation>` \
`VBoxManage modifyvm default --memory <ram allocation in mb, e.g. 4096>`

### Pull Mindboggle

First, check if your Docker machine is running the following command and checking its ‘STATUS’: 

`docker-machine ls`

If it is not running, use: 

`docker-machine start default`

Now, before we can start Mindboggle, we need to pull the image from Docker-hub. To do this, use the following command: 

`docker pull nipy/mindboggle` 

Using `docker run nipy/mindboggle`  will run any commands in the root directory of the Docker machine _default_. However, this isn’t much use to us, since there aren’t any such (useful) commands! Instead, open up an interactive terminal in the docker-machine with the Mindboggle image using this command: 

`docker run -it nipy/mindboggle`

If this has all worked, then an interactive terminal should open up. Run the `ls` command to see that the directory is as expected. It should look as follows: 

/opt\
├── ants-b43df4bfc8 \
├── data \
├── freesurfer-6.0.0-min \
├── mindboggle \
├── miniconda-latest \
└── vtk_cpp_tools \

## SPM

SPM is a MATLAB toolbox and therefore requires MATLAB to run! To install MATLAB, see the MathWork [website](https://uk.mathworks.com/products/get-matlab.html?s_tid=gn_getml) for the appropriate installation. 

To run SPM, you will need to download the SPM package, which can be found on the SPM [website](https://www.fil.ion.ucl.ac.uk/spm-statistical-parametric-mapping/). 

Once this is done, you can run SPM by opening MATLAB and run the following on the command line: \
`addpath('path/to/SPM)`\
`savepath`

From within Matlab: type `spm` in the command window and hit enter. The SPM GUI should launch if the installation has been successful. 


## What comes next
You have now downloaded Freesurfer, ANTs, Mindboggle and SPM.  The next steps are: 
1. Segmentation with Freesurfer, ANTs and Mindboggle 
2. Morphometry with Mindboggle and SPM 

Morphometry with SPM can be performed without performing step 1. \

See our step-by-step tutorials on [segmentation](https://github.com/travisbthomp/mbmgroup-refs/wiki/Basic-segmentation-of-MRI-with-Freesurfer,-ANTs-and-Mindboggle) and [morphometry](https://github.com/travisbthomp/mbmgroup-refs/wiki/Morphometry-using-Mindboggle-and-SPM) for guidance. 