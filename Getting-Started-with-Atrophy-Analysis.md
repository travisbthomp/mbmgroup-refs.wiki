## What is on this page
This page offers a step-by-step guide to acquiring, and setting up, the basic tools you will need in order to carry out the atrophy analysis pipeline.  

## MRI image set
It is assumed that you have on hand sample MRI data for (a) a control (likely cognitively normal) population and (b) a diseased (likely MCI or AD) population.  Data can be obtained by applying to, for instance, the [Adni](http://adni.loni.usc.edu/) neuroimaging initiative or the [UK Biobank](https://www.ukbiobank.ac.uk/). 

## Tools for segmenting MRI images
The first step in the [conceptual atrophy analysis pipeline](https://github.com/travisbthomp/mbmgroup-refs/wiki/Atrophy-Analysis-Conceptual-Pipeline) is segmentation of the MRI images.  To carry out the segmentation will use [Freesurfer](https://surfer.nmr.mgh.harvard.edu/) and [ANTs](http://stnava.github.io/ANTs/).  

### Downloading and installing Freesurfer
_Directions to download and install freesurfer_

### Downloading and installing ANTs
_Directions to download and install ANTS_ (including compiling unless the )

## Shape analysis
Several features regarding variations in shape properties, for several cerebral structures of interest, can be ascertained via [Mindboggle](https://mindboggle.info/).  Freesurfer and ANTS approach segmentation from different angles.  Specifics of data availability, in addition to advantages and drawbacks, therefore differ between the two segmentation software packages.  Mindboggle can accept, as input, segmentation data from both of these sources and offer a more comprehensive look at anatomical features than can be accomplished using Freesurfer or ANTS alone.

### Downloading and installing Mindboggle
_Directions to download and install Mindboggle_

## What comes next
You have now downloaded Freesurfer, ANTS and Mindboggle.  The next steps are to [carry out a segmentation with Freesurfer](https://github.com/travisbthomp/mbmgroup-refs/wiki/Basic-segmentation-of-MRI-data-with-Freesurfer), [produce a segmentation with ANTS](https://github.com/travisbthomp/mbmgroup-refs/wiki/Basic-segmentation-of-MRI-data-with-ANTS), and [analyse combined results in Mindboggle](https://github.com/travisbthomp/mbmgroup-refs/wiki/Basic-analysis-of-segmented-data-using-Mindboggle).
