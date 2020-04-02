## Overview
This pipeline aims to extract data from structural MRI (sMRI) images to evaluate brain atrophy. 

### Step One -- Data Collection and Preprocessing
The data used is from the [ADNI](http://adni.loni.usc.edu) database. 
The following specifications were used: 
* AD and CN subjects 
* MPRAGE acquisition protocol 
* 1.2 mm slice thickness 
* T1 weighted

Data is downloaded as a unprocessed NIfTI images. Preprocessing depends on the analysis conducted and are described in detail in the getting started section for each analysis process. As a minimum, preprocessing of raw nifti images includes:
* Motion correction
* Intensity normalisation
* Skull stripping or brain extraction 
* Spatial normalisation

These correct for acquisition variations, magnify the contrast between white and grey matter.

### Step Two -- Segmentation
Segmentation refers to the labelling of brain areas into structurally separate regions and is a necessary to compute metrics such as region of interest (ROI) volume and cortical thickness. Here we will perform segmentations of white matter, grey matter, ventricles, cortical and and subcortical regions. 
The main pipeline we will use to perform segmentation consists of [Freesurfer](https://surfer.nmr.mgh.harvard.edu), [ANTs](http://stnava.github.io/ANTs/) and [Mindboggle](http://mindboggle.readthedocs.org/en/latest/). Primarily, Freesurfer's recon-all is used for segmenting the above mentioned areas. The strengths and weaknesses of Freesurfer and ANTs segmentations compliment one another, thus, Mindboggle is used to fuse these segmentations (for a detailed discussion of this, see [here](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005350))

### Step 3 -- Morphometric analysis
Our analysis of brain NIfTI images is concerned principally in the changes to brain morphology. Thus, we employ a suite of methods from Mindboggle and [SPM](https://www.fil.ion.ucl.ac.uk/spm-statistical-parametric-mapping/) to conduct morphometric analysis. Morphometric analysis has evolved to include analysis of global and local features of brain morphology, including (but not limited to), cortical thickness, volume, relative shape. 

We use SPM to conduct deformation based morphometry (DBM), tensor based morphometry (TBM) and voxel based morphometry (VBM). Briefly, DBM, is used to compare global difference in brain geometry given by the deformation fields attained from non-linear transformations between subject space (subject NIfTI images) to a template reference space (e.g. MNI152) (the process of non-linear transformation here is spatial normalisation). TBM advances on this to measure local brain volume changes afforded by computing the local Jacobian determinant fields from the deformation field produces by spatial normalisation. VBM, similarly to TBM, approximates the volumetric changes between groups by comparing the voxel wise difference in grey matter regions of interest. Statistics from each of these methods are calculated using SPM general linear model (GLM) framework.

Mindboggle is used for surface morphometry, examining how the surface shape of the brain changes during degeneration. The two main methods used here are curvature and sulcus depth. Here, the curvature describes the amount by which gyri and sulci of the brains surface become more pronounced, as one would expect in atrophy. The sulcus depth is measured both as the geodesic depth (the shortest path from the point on the brain surface to a reference point) and travel depth (the distance a solvent molecule would travel from the convex hull to the reference point, eliminating potential errors the geodesic depth might have due to small cavities). 

### Step 4 -- Statistical Tests

SPMs general linear model (GLM) framework is used to produce statistical parametric maps. 
_details to be described more, e.g. family wise error_ 

### What comes next?
To begin carrying out the conceptual steps listed above see our [getting started](https://github.com/travisbthomp/mbmgroup-refs/wiki/Getting-Started-with-Atrophy-Analysis) guide.
