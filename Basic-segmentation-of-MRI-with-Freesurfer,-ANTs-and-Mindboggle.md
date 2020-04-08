## What information is on this page?
We will discuss the step-by-step process of carrying the Mindboggle pipeline for segmentation of MRI images. The process can be broken into three sequential parts, Freesurfer segmentation, ANTs segmentation and Mindboggle fusion. 

The page is organised as such: 
1. [Setting-up](https://github.com/travisbthomp/mbmgroup-refs/wiki/Basic-segmentation-of-MRI-data-with-Freesurfer#setting-up)
2. [Freesurfer Segmentation](https://github.com/travisbthomp/mbmgroup-refs/wiki/Basic-segmentation-of-MRI-data-with-Freesurfer#freesurfer-segmentation)
3. [ANTs Segmentation](https://github.com/travisbthomp/mbmgroup-refs/wiki/Basic-segmentation-of-MRI-data-with-Freesurfer#ants-segmentation)
4. [Mindboggle Fusion](https://github.com/travisbthomp/mbmgroup-refs/wiki/Basic-segmentation-of-MRI-data-with-Freesurfer#mindboggle)
5. [Next Steps](https://github.com/travisbthomp/mbmgroup-refs/wiki/Basic-segmentation-of-MRI-data-with-Freesurfer#next-steps)

## 1. Setting-up

### Necessary Files
You will need a T1 weighted, non-brain-extracted image. Save this image into a subject directory. We'll assume the following path for the guide: 

/home/name/segmentations/SUBJECT_001/image.nii

and will abbreviate to ../SUBJECT_001/image.nii. 

We will also need the additional ANTs files. If you do not have these, see [here](https://github.com/travisbthomp/mbmgroup-refs/wiki/Getting-Started-with-Atrophy-Analysis#additional-files). Once you've downloaded the files, the working directory should look something like this: 

Segmentations \
├── SUBJECT_001 \
├───├── image.nii \
└── OASIS-30_Atropos_template \

### Shell

Next, check your terminal has access to Freesurfer, ANTs. You can do the following to check: 

Freesurfer:\
`recon-all` -- should display recon-all use-guide 

ANTs:\
`antsCorticalThickness.sh` -- should display CorticalThickness use-guide

If this doesn't work. Go back to [Getting Started guide](https://github.com/travisbthomp/mbmgroup-refs/wiki/Getting-Started-with-Atrophy-Analysis) and review the relevant section. 

## 2. Freesurfer Segmentation

We will perform segmentation using by running the recon-all pipeline. The recon-all pipeline includes preprocessing, registration, subcortical segmentation, white-matter/grey-matter segmentation and cortical segmentation. 

### Vanilla recon-all
A vanilla recon-all includes all of the necessary steps to produce segmentations and surface meshes. The command-line syntax is: 

`recon-all -all -i <input path> -subjid <subject id> -sd <subject directory>`

`-i` input path -- path to input file, including file name and extension. 
e.g.
`-I ../SUBJECT_001/image.nii`

`-subjid` subject id -- an output will be made with the given subject id
e.g. 
`-subjid FS_SUBJECT_001`

`-sd` subject directory -- the output directory into which the subject id output directory will be made
e.g. 
`sd ../SUBJECT_001/`

`recon-all -all -i /home/name/segmentations/SUBJECT_001/image.nii -subjid FS_SUBJECT_001 -sd /home/name/segmentations/SUBJECT_001/`

### Optional Extensions 

A list of optional extensions is provided on the [recon-all documentation](https://surfer.nmr.mgh.harvard.edu/fswiki/OtherUsefulFlags), or by running `recon-all --help` on the command line. For our purpose we utilise the following:

* `-parallel` -- parallelise recon-all pipeline

* `-openmp` -- number of cores used; e.g. `-openmp 2`

* `-mprage` -- Optimise recon-all for NIfTI images acquired with the MPRAGE protocol

* `-hippocampal-subfields-T1` -- include segmentation of hippocampal subfields in segmentation 

For example, to run recon-all with hippocampal segmentation, optimised to use 4 cores, the following command would be run: 

`recon-all -all -i /home/name/segmentations/SUBJECT_001/image.nii -hippocampal-subfields-T1 -openmp 4 -parallel -subjid subject_id -sd /home/name/segmentations/SUBJECT_001/`

Vanilla recon-all can take 7+ hours to run to completion. Utilising `-parallel` and `-openmp` can reduce this to 3-4 hours. 

### Viewing Output

The output of running recon-all will be a directory with the following structure: 

FS_SUBJECT_001 \
├── label \
├── mri \
├──├── orig \
├──└── transforms\
├─────└── bak \
├── scripts \
├── stats \
├── surf \
├── tmp \
├── touch \
└── trash \
 

_WHY DOESN'T FREEVIEW WORK_ 
_WHAT ELSE CAN WE USE_

## 3. ANTs Segmentation

For ANTs segmentation we will utilise the in-built CorticalThickness pipeline. 

First, set the optional environment variable, ITK_GLOBAL_DEFAULT_NUMBER_OF_THREADS, for the number of threads used: 

`export ITK_GLOBAL_DEFAULT_NUMBER_OF_THREADS= <n>`

This will allow ANTs to run multi-threading on _n_ number of cores. 

### Running Segmentation

To run the antsCorticalThickness pipeline, run the following command (lines split for readability): 

`antsCorticalThickness.sh` \
`-a /subject_directory/AD_ADNI_002_S_1018.nii` \
`-m /subject_directory/OASIS-30_Atropos_template/T_template0_BrainCerebellumProbabilityMask.nii.gz` \
`-e /subject_directory/OASIS-30_Atropos_template/T_template0.nii.gz` \
`-d 3` \
`-f /subject_directory/OASIS-30_Atropos_template/T_template0_BrainCerebellumExtractionMask.nii.gz` \
`-o ants_output/` \
`-p /subject_directory/OASIS-30_Atropos_template/Priors2/prior%d.nii.gz` \
`-t /subject_directory/OASIS-30_Atropos_template/T_template0_BrainCerebellum.nii.gz'`

The flags correspond to the following parameters: \
`-a` -- raw NIfTI image\
`-m` -- brain probability mask\
`-e` -- non-skull stripped anatomical intensity template\
`-f` -- mask used for brain extraction\
`-o` -- output prefix appended to each output file. By default, these are outputted to the present directory.\
`-p` -- segmentation priors\
`-t` -- skull stripped anatomical intensity template (same as -e but skull stripped)\

### Viewing Output

_WHY DOESNT FREEVIEW WORK?!_ 

## 4. Mindboggle 

### Activating Docker

Assuming you've set-up Docker as our previous guide. You will need to run the following commands to activate the Mindboggle Docker container: 

Start the docker machine: 
`docker-machine start default`

Set environment variables and configure shell: 
`docker-machine env`\
`eval $(docker-machine env)`

Check you have the Mindboggle image: 
`docker ps -a` \ 
_nipy/mindboggle_ should come up under IMAGE if it has already been pulled.

Run a Mindboggle container: 
`docker run -it nipy/mindboggle`

### Running Mindboggle segmentation 

Similarly to FreeSurfer and ANTs, we can perform segmentation using a single command (split for readability): 

`mindboggle <path to Freesurfer recon-all output>`\
` --out <output path> \`
` --ants <path to ants segmentation>`

In our case, this would be: 

mindboggle /home/name/segmentations/SUBJECT_001/FS_SUBJECT_001 
--out /home/name/segmentations/SUBJECT_001/Mindboggle_output 
--ants $/home/name/segmentations/SUBJECT_001/ants_output/antsBrainSegmentation.nii.gz 

This will run the Mindboggle fusion of Freesurfer and ANTs segmentations, as well as shape extraction functions. If you wish to only run the segmentation fusion, you can do this with by adding `--no_surfaces`: 

mindboggle /home/name/segmentations/SUBJECT_001/FS_SUBJECT_001 
--out /home/name/segmentations/SUBJECT_001/Mindboggle_output 
--ants $/home/name/segmentations/SUBJECT_001/ants_output/antsBrainSegmentation.nii.gz 
--no_surfaces

_insert python method too_

## Next Steps

Now, we will move on to Morphometry analysis using Mindboggle and SPM.