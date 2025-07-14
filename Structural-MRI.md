# Structural MRI

Examine **raw** structural MRI files

## Tools

[FreeSurfer](https://surfer.nmr.mgh.harvard.edu): various binaries and `freeview` to examine data

## Data

Data are collected from a MP-RAGE sequence on a 3T MRI scanner (Prisma, Siemens).

## Topic 1: file format, image examination, coordinate systems, file conversion

Dicom files are the most likely files when you get your data off an MRI scanner. Here is a lis

## Topic 2: Brain model reconstruction

FreeSurfer reconstruction

### 2.0 Setup
```
setenv SUBJECTS_DIR 
```

### 2.1 Dicom to mgz file conversion

```
mri_convert 
```

### 2.2 Reconsruction

```
recon-all -subjid xxxx -all
```

## Topic 3: Examination of cortical labels and segmentation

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


