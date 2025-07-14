# Structural MRI

Process and examine **raw** structural MRI files.

## Tools

[FreeSurfer](https://surfer.nmr.mgh.harvard.edu): various binaries and `freeview` to examine data

## Data

Data are collected from a MP-RAGE sequence on a 3T MRI scanner (Prisma, Siemens).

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

## Topic 3: Examination of cortical labels and segmentation

<details> <summary>Topic 3</summary>

### 3.1 Reconstructed volumes
```

ls $SUBJECT/mri

```

### 3.2 Reconstructed surfaces
```
ls $SUBJECT/surf
```
### 3.3 Reconstructed labels and segmentation

label, annotation, and aseg.

```
```

### 3.4 Overlay 

examine the cortical thickness

```
```

### 3.5 Template

The `fsaverage` brain (and MNI coordinate system)
```
```
</details>


