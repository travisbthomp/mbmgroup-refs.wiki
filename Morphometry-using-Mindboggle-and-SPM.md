## What information is on this page? 

_WORK IN PROGRESS_

Here, we will provide a guide for performing various types of morphometry using Mindboggle and SPM. Morphometry referees to the study of forms (shape, position, volume etc); Mindboggle will be used for various kinds of shape based morphometry, whilst SPM will be used for deformation based, tensor based and voxel based morphometry. 

The page is organised as such: 
1. Setting up
2. Morphometry using Mindboggle
3. Morphometry using SPM

## 1. Setting up

If you have not already installed Mindboggle and SPM, head to our [getting started](link) page for instructions on how to do so. 

### Mindboggle
_will fill in for mindboggle later_ 

### SPM
The SPM process produces many additional files for each .nii image. Because of this, we recommend organising the subjects into separate subject directories, each containing their respective images.


## 2. Morphometry using Mindboggle

## 3. Morphometry using SPM

This guide will take you through using the SPM’s graphical user interface (GUI) to perform voxel based morphometry (VBM). 

To open the SPM GUI, start MATLAB and run `spm` from the command line. A windows will open that presents various analysis modalities in SPM. Click ‘PET/VBM’. MATLAB will now open the GUI for conducting VBM and it should look something like this: 

_insert picture of opening GUI_ 

SPM uses registration based methods for segmentation and spatial normalisation, typically in-reference to the MNI152 averaged brain. For this purpose, we need to check that the images we have are already _somewhat_ aligned with the MNI152 averaged brain. \
To do this: 
1. Click ‘Check Reg’ in the lower green panel of the SPM12 Menu display. 
2. Select an image from your data set
3. Select the MNI152T1.nii file from the /spm/canonical/ directory (in the SPM source directory) and click done. A new window with 6 displayed should show up, 3 for each axis of your data and MNI152T1 image.
4. Inspect the image: are they already somewhat aligned? The centre fore each image should roughly line up. If they do, you’re all set to move forward to [here](link to dartel). If not, go to the next step. 