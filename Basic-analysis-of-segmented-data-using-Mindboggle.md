## Page to be edited. Now redundant. 
## What is on this page?
This page demonstrates some basic analyses of segmented MRI data using Mindboggle.  If you have not already segmented your MRI data you should first check the [segmenting with Freesurfer](https://github.com/travisbthomp/mbmgroup-refs/wiki/Basic-segmentation-of-MRI-data-with-Freesurfer) and [segmenting with ANTs](https://github.com/travisbthomp/mbmgroup-refs/wiki/Basic-segmentation-of-MRI-data-with-ANTS) pages.

## Steps

The easiest way to use Mindboggle is as a Docker image. However, we'll also walk through installation without Docker. 

### Docker

#### Install Docker
First, make sure docker is installed on your machine. 

For Ubuntu and other Linux installation, see [here](https://docs.docker.com/install/linux/docker-ce/ubuntu/).

For Mac installation, try this [tutorial](https://medium.com/@yutafujii_59175/a-complete-one-by-one-guide-to-install-docker-on-your-mac-os-using-homebrew-e818eb4cfc3). I recommend installing through brew instead of using the Docker app, since the scan eat storage. 

To see if this has worked, try `docker --version`. This should return the version of your current docker installation. 

The default machine will be set up with 1GB of RAM and access to 1 core. To edit these, use the following commands in terminal: 

`VBoxManage modifyvm default --cpus <cpu allocation>` \
`VBoxManage modifyvm default --memory <ram allocation in mb, e.g. 4096>`

#### Run Mindboggle

First, check if your Docker machine is running the following command and checking its ‘STATUS’: 

`docker-machine ls`

If it is not running, use: 

`docker-machine start default`

Now, before we can start Mindboggle, we need to pull the image from Docker-hub. To do this, use the following command: 

`docker pull nipy/mindboggle` 

Using `docker run nipy/mindboggle`  will run any commands in the root directory of the Docker machine _default_. However, this isn’t much use to us, since there aren’t any such (useful) commands! Instead, open up an interactive terminal in the docker-machine with the Mindboggle image using this command: 

`docker run -it nipy/mindboggle`

Use the `ls` command to see the docker environment. It should look like this: 

/opt\
├── ants-b43df4bfc8 \
├── data \
├── freesurfer-6.0.0-min \
├── mindboggle \
├── miniconda-latest \
└── vtk_cpp_tools \

It’s useful for our purposes to mount a local directory to our docker image. This will allow us to access local files and scripts from inside the docker image. To do this, use the following command: 

`docker run -it -v /local/directory:/destination/directory nipy/mindboggle`

For example, if I have a directory /home/username/subject_directory that I want to mount into my docker image at a location /working_directory, I would use the following command: 

`docker run -it -v /home/username/subject_directory:/working_directory nipy/mindboggle` 

The above tree would then be appended with /opt/working_directory

### Using Mindboggle

To use Mindboggle, you will need to be inside a Docker container interactive terminal.

When launching the terminal, mount a directory containing the Freesurfer and ANTs segmentation output. We'll need these to take advantage of Mindboggle's segmentation. 

Mindboggle's full functionality can be run using the following command: 

`mindboggle </opt/working_directory/freesurfer_output/Subject_ID> --ants </opt/working_directory/ANTs_output/antsBrainSegmentation.nii.gz --out </opt/working_directory/Mindboggle_output`

Note that the output is also in the mounted working_directory. Doing this will write the output to your local workspace. 

The command should take approximately 90 minutes to run.

