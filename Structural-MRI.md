# Structural MRI

Process and examine **raw** structural MRI files.

Lecture 2: Structural Imaging - Acquisition and Applications

## Tools

[FSL](https://fsl.fmrib.ox.ac.uk/fsl/docs/#/): An open-source toolkit which has tools to process and analyze fMRI, MRI, and diffusion brain imaging data.
[MRIcoGL](https://www.nitrc.org/projects/mricrogl): Lightweight MR image viewer

## Data

Data for the tutorial demos and exercises can be downloaded from [here](https://zenodo.org/records/16755883). The data from tutorial 2 was gathered from [FSL course data](https://open.win.ox.ac.uk/pages/fslcourse/website/downloads.html)

## Topic 1: file format, image examination, coordinate systems, file conversion

<details> <summary>Topic 1</summary>

### Dicom files


</details>

## Topic 2: 
<details> <summary>Topic 2</summary>



### 2.0 Setup







</details>

## Tutorial 2: Segmentation and Tissue Volumes

<details> <summary>Tutorial 2</summary>

### 2.1: Brain Extraction

Data is located in: data_distribute/tutorial2_data/exercise1_BRAIN-EXTRACT

2.1.1 - Brain extraction using GUI

2.1.2 - Brain extraction using command line. Changing output name and outputting: brain mask; skull estimate image; and image with brain estimate outline.

### 2.2: Tissue Segmentation and Getting Volume Estimates

Data is located in: data_distribute/tutorial2_data/exercise2_SEGMENT

2.2.1 - Trimming down image size using FSLROI and running Tissue segmentation using FAST in GUI.

2.2.2 - Running FAST in command line. Getting GM, WM, and CSF volumes.

### 2.3: Bias Fields and Segmentation at 7T

Data is located in: data_distribute/tutorial2_data/exercise3_BIAS

2.3.1 - Segmenting 7T data in GUI and command line, with and without bias field correction. Comparing volumes.

### 2.4: Subcortical Segmentation and Subcortical Volume Estimates.

Data is located in: data_distribute/tutorial2_data/exercise4_SUBCORT

2.4.1 - Subcortical segmentation and viewing of outputs.

2.4.2 - Getting volume estimates from specific subcortical structures.

</details>


