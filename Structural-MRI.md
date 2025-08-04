# Structural MRI

Process and examine **raw** structural MRI files.

## Tools

[FSL](https://fsl.fmrib.ox.ac.uk/fsl/docs/#/): An open-source toolkit which has tools to process and analyze fMRI, MRI, and diffusion brain imaging data.

## Data

Data for the tutorial was gathered from ____ and FSL.

## Topic 1: file format, image examination, coordinate systems, file conversion

<details> <summary>Topic 1</summary>

### Dicom files

### View Dicom files with freeview

### Radiological vs. neurological convention, scanner coordinate system

### Convert images to Nifti (.nii) format

</details>

## Topic 2: Brain model reconstruction by FreeSurfer
<details> <summary>Topic 2</summary>
FreeSurfer reconstruction


### 2.0 Setup
- Understand the folder structure of FreeSurfer


- Environment setup

```
setenv SUBJECTS_DIR 
```


### 2.1 Dicom to mgz file conversion

```
mri_convert 
```

### 2.2 Reconstruction

```
recon-all -subjid xxxx -all
```
</details>

## Tutorial 2: Segmentation and Tissue Volumes

<details> <summary>Tutorial 2</summary>

### 2.1: Brain Extraction

Data is located in: tutorial2_data/exercise1_BRAIN-EXTRACT

2.1.1 - Brain extraction using GUI

2.1.2 - Brain extraction using command line. Changing output name and outputting: brain mask; skull estimate image; and image with brain estimate outline.

### 2.2: Tissue Segmentation and Getting Volume Estimates


### 2.3: Bias Fields and Segmentation at 7T

### 2.4: Subcortical Segmentation and Subcortical Volume Estimates

</details>


