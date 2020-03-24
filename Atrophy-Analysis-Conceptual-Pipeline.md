## Overview
This pipeline aims to extract data from structural MRI (sMRI) images to evaluate brain atrophy. 

### Step One -- Preprocessing
what _is_ the data? and how do we get it into a workable format. 

### Step Two -- Segmentation
Segmentation refers to the labelling of brain areas into structurally separate regions -- this is a necessary step to isolate brain regions of interest. Here we will perform segmentations of white matter, grey matter, ventricles and subcortical regions. 
/
Two processed are described. First, using [FSL](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/) to quickly segment pertinent regions and perform volume and shape based analysis on subcortical regions.
Secondly, using Mindboggle to combine [Freesurfer](https://surfer.nmr.mgh.harvard.edu) and [ANTs](http://stnava.github.io/ANTs/) segmentations. This process is more computationally and time intensive but produces more accurate segmentations and will be used for final analysis and model fitting. 

### Step 3 -- Volume, Shape and Surface Analysis