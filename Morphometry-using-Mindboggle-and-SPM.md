## What information is on this page? 

_WORK IN PROGRESS_

Here, we will provide a guide for performing various types of morphometry using Mindboggle and SPM. Morphometry referees to the study of forms (shape, position, volume etc); Mindboggle will be used for various kinds of shape based morphometry, whilst SPM will be used for deformation based, tensor based and voxel based morphometry. 

The page is organised as such: 
1. [Setting up](https://github.com/travisbthomp/mbmgroup-refs/wiki/Morphometry-using-Mindboggle-and-SPM#1=setting-up)
2. [Morphometry using Mindboggle](https://github.com/travisbthomp/mbmgroup-refs/wiki/Morphometry-using-Mindboggle-and-SPM#2-morphometry-using-mindboggle)
3. [Morphometry using SPM](https://github.com/travisbthomp/mbmgroup-refs/wiki/Morphometry-using-Mindboggle-and-SPM#3-morphometry-using-spm)

## 1. Setting up

If you have not already installed Mindboggle and SPM, head to our [getting started](https://github.com/travisbthomp/mbmgroup-refs/wiki/Getting-Started-with-Atrophy-Analysis) page for instructions on how to do so. 

### Mindboggle
_will fill in for mindboggle later_ 

### SPM
The SPM process produces many additional files for each nifti image. Because of this, we recommend organising the subjects into separate subject directories, each containing their respective images.


## 2. Morphometry using Mindboggle

## 3. Morphometry using SPM

This guide will take you through using the SPM’s graphical user interface (GUI) to perform voxel based morphometry (VBM). 

### 3.1 Start SPM
To open the SPM GUI, start MATLAB and run `spm` from the command line. A windows will open that presents various analysis modalities in SPM. Click ‘PET/VBM’. MATLAB will now open the GUI for conducting VBM and it should look something like this: 

![](https://github.com/travisbthomp/mbmgroup-refs/blob/master/images/SPM_start.png)


The upper left panel is the SPM12 Menu window. Below it is a status window, showing the progress of operations. To the right is the graphics window, which will show any and all plots produced by SPM. You can close the status and graphics windows -- they will reopen as needed. 

### 3.2 Check Image Registration

SPM uses registration based methods for segmentation and spatial normalisation, typically in-reference to the MNI152 averaged brain. For this purpose, we need to check that the images we have are already _somewhat_ aligned with the MNI152 averaged brain. \
To do this: 
1. Click ‘Check Reg’ in the lower green panel of the SPM12 Menu display. 
2. Select an image from your data set
3. Select the MNI152T1.nii file from the /spm/canonical/ directory (in the SPM source directory) and click done. A new window with 6 displayed should show up, 3 for each axis of your data and MNI152T1 image.
4. Inspect the image: are they already somewhat aligned? The centre fore each image should roughly line up. If they do, you’re all set to move forward to [here](https://github.com/travisbthomp/mbmgroup-refs/wiki/Morphometry-using-Mindboggle-and-SPM#33-segmentation). If not, go to the next step. 
5. Close down the display window, head back to the SPM12 Menu GUI and click Display. Choose one of the data images you want to realign. You will need to locate the anterior commissure, which is where we define 0,0,0, in our MNI152 space. Here is a reference image:

![](https://github.com/travisbthomp/mbmgroup-refs/blob/master/images/Anterior_Commissure.png)

It is not important you set it exactly, it only needs to be in the right area. Once you've got the cursor near the anterior commissure, click 'Set Origin' at the bottom left of the display window. This will set the mm coordinates of your cursor to 0,0,0. Select 'Reorient' button to the right and click 'Done' in the window that comes up. This will save your changes to the NIfTI image. Now the image is ready to be processed! 

### 3.3 Segmentation

The next process we're going to do is segmentation of grey matter, white matter and CSF. To do this, click the 'Batch' button in the SPM12 Menu window (In the lower green panel). In the batch window, go to SPM -> Spatial -> Segment. Alternatively, click 'segment' on the SPM12 menu window. Though, it is good to know where things are in the batch interface. \
For now, we just need to add the images we wish to be segmented. These are entered under Channel->Volumes. Select all the files to be segmented. \
Next, you will see multiple fields for Tissues, with each _Tissue_ corresponding to a different feature of the brain MRI. The first and second _Tissue_ fields corresponds to grey matter and white matter respectively. In each of these, there should be a subfield called _Native Tissue_, set these two 'Native and Dartel Imported'. For the third _tissue_ field, corresponding to CSF, leave _Native Tissue_ set to 'Native Space'. The last three _tissue_ fields correspond to the skull, soft tissue around the skull and undefined space outside the brain; set the _Native Space_ field in these three options to 'None'. \ 
We will leave the remaining fields to their default values. Click the green go arrow to start the segmentations.

Before we exit the window, click File -> Save Batch and Script. This will save the batch set up and can be loaded next time for you to run. Give it an appropriate file name. For e.g. spm_pipeline_segment. 

### 3.4 Spatial Normalisation using Dartel

Using the spatial normalisation tool, Dartel, we will first create a template image and then define a transformation to standard MNI space. The template image is an averaged image of all of the images in your dataset that is used for the transformation. This allows uniqueness among images; i.e. if all images were individually transformed to standard space, their differences would disappear! Using a template gives a course-grained transformation that allows for comparisons between groups. 

#### Create Template

To start, open the batch window. Remember, you can do this by clicking 'Batch' in the SPM12 Menu window. From here, find the following option: SPM -> Tools -> Dartel Tools -> Run Dartel (Create Template). The window that opens will have many options, but, for now, we just need to add the images. 

Click 'Images'. You should see an option, 'New: Images', appear in the box below. Click this **twice**. We need to add two images per subject: a grey matter segmentation and white matter images. In your subject directories, these will be rc1*.nii and rc2*.nii respectively. Add all of the rc1*.nii images to the first _Images_ field and all of the rc2*.nii images to the second. The subject images should specified in the same order both _Images_ fields. 

We're going to leave the default settings in for now. So, once you've added the images, click the green run button. This might take a while to run. Save the batch and script, as we did with segment. 

#### Normalise to MNI space 

Once the template step is completed, we need to normalised the images to MNI space. In the batch interface, click SPM -> Tools -> Dartel Tools -> Normalise to MNI space. 

For the field _Template_ we need to select the template that was made in the previous step. This should be called Template_6.nii and located in the directory of the first subject you loaded in the previous step.

In the next field _Select according to_, select 'Many subjects'. This should display two subfields, _Flow fields_ and _Images_. You will need to select the flow fields created for each subject in the previous step. These will be located in the subject directory with the filename u_*.nii. For _Images_ specify the grey matter images for each subject. These will be the c1*.nii in each subject directory, created during segmentation. 

The final field you need to edit now is _Preserve_. Select 'Preserve amount'. This will inversely scale the intensity of each region with the deformation field. i.e. If an area grows, the intensity in the area will be reduced. 

Click the green run button and save the batch file and script. 

This completed the normalisation stage and we're almost ready to run the general linear model framework.

### 3.5 Tissue volumes

Before we start with the GLM, we need to create a .csv file with the brain volumes of each of our subject. In our case, we're going to retrieve these by summing up the total grey matter, white matter and CSF from our segmentations. 

To do this, open up the batch editor and click SPM -> Util -> Tissue Volume. You will need to provide the segmentation .mat files, these can be found in each subject directory. You will also need to provide a name for the output file, for e.g. 'volumes'. After you run this process, volumes.csv should be saved in your working directory. 

### 3.6 General Linear Model 

We are now ready to use SPMs GLM framework to run voxel-wise statistics on our normalised images. 

#### Specify model
Firstly, in the SPM12 Menu window, click _Basic Model_. This will open up a batch window for setting up the GLM. For our purpose here, we'll set up a simple two-sample t-test to compare between AD and CN subjects. 

In the _Directory_ field, simply specify the directory you wish the output file to be saved. The output of this stage will be a single SPM.mat file. 

In the _Design_ field, select two-sample t-test (we'll cover more sophisticated models later). You will see some new fields appear: you need to add one group (AD subjects) to _Group 1 scans_ and the other group (CN subjects) to _Group 2 scans_. 

Next, scroll down to _Global Calculation_ and select the option 'User'. A new field _Global values_ will appear. This needs to be populated with the total brain volumes of each scan. To do this, we are going to use the volumes.csv file we made in the previous step. 
Go to the MATLAB command line and enter 'readtable volumes.csv' (assuming the .csv file is in the current working directory). This will load the values into your MATLAB workspace. Now, go back to the batch editor and enter the following in _Global values_: 

`volumes(:,2)+volumes(:,3)+volumes(:,4)`

This will populate the field with the total brain volume of each subject. 

In the _Normalisation_ field, select 'Proportional'. 

We're now ready to run. Click the green go button and save the batch and script. 

#### Review model 

To review the model we've created, select _Review_ on the SPM12 Menu window and select the SPM.mat file created by the previous step. 
It should look something like this: 
_add picture_ 

#### Model Estimation

To estimate the parameters for the GLM, select _Estimate_ in the SPM12 Menu window. This will open up the batch editor. We only need to provide the SPM.mat file in _Select SPM.mat_ and click run. 

#### Results 

We've now run VBM! To see the results, select _Results_ in the SPM12 Menu window. A file selection window will open -- you need to select the SPM.mat file we've created for this GLM. After this, you will be asked to pick a contrast. Since we have not defined any, we'll need to do so. To do this, click _Define new contrast_. 

For the name of this contrast set it to AD vs. CN. We are going to select a t-contrast and enter `1 -1` in the contrast field. This will compare the AD subjects to the CN subjects. A new window will called SPM12 Stats: Results will appear with some options. Click the following: \ 
Apply masking -- none
p-value adjustment to control -- none 
Threshold -- 0.05
extend Voxels -- 0

In the case where we have a large data set, we would use a family wise error (FWE) to control false positives. However, in the case where we have few subjects and low power, we will ignore these. Once you've selected these options, the results should appear in the graphical display window and should look something like this: 

_insert picture_ 

You have now completed the VBM pipeline!






