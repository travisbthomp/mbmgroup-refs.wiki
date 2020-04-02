## Overview
This pipeline aims to extract data from structural MRI (sMRI) images to evaluate brain atrophy. 

### Step One -- Data Collection and Preprocessing
The data used is from the [ADNI](http://adni.loni.usc.edu) database. 
The following specifications were used: 
* AD and CN subjects 
* MPRAGE acquisition protocol 
* 1.2 mm slice thickness 
* T1 weighted

Data is downloaded as a unprocessed NIfTI images. Preprocessing is performed by Freesurfer within the [recon-all](http://surfer.nmr.mgh.harvard.edu/fswiki/recon-all) function and includes: 
* Motion Correction and Conform
* NU (Non-Uniform intensity normalization)
* Talairach transform computation
* Intensity Normalization 1
* Skull Strip

These correct for acquisition variations, magnify the contrast between white and grey matter and prepares data for later recon-all steps. 

### Step Two -- Segmentation
Segmentation refers to the labelling of brain areas into structurally separate regions -- this is a necessary step to isolate brain regions of interest (ROI) and compute metrics such as ROI volume and cortical thickness. Here we will perform segmentations of white matter, grey matter, ventricles, cortical and and subcortical regions. 
To perform segmentation, we use [Freesurfer](https://surfer.nmr.mgh.harvard.edu), [ANTs](http://stnava.github.io/ANTs/) and [Mindboggle](http://mindboggle.readthedocs.org/en/latest/). Primarily, Freesurfer's recon-all is used for segmenting the above mentioned areas. In addition, ANTs and Mindboggle are used for the segmentation of cortical areas. Specifically, Mindboggle is used to combine Freesurfer and ANTs segmentations, each of which have disadvantages and fusion is used to compensate for these. 

(Note: ANTs takes in unprocessed NIfTI images and performs in-built preprocessing steps)

### Step 3 -- Volume, Shape and Surface Analysis
_rename this section to be more in line with analyses that are conceptually 
different from morphometric analyses (which is now included below)_
What is volume / shape analysis? Explain briefly


### Step 4 -- Morphometric analysis
What is morphometric analysis? Explain briefly

### Step 5 -- Statistical Tests

### What comes next?
To begin carrying out the conceptual steps listed above see our [getting started](https://github.com/travisbthomp/mbmgroup-refs/wiki/Getting-Started-with-Atrophy-Analysis) guide.
