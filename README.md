# Liver Tumor Segmentation

## Description
This repository contains a Python-based medical image processing project for liver tumor segmentation from 3D medical images (CT/MRI).  
The project applies image processing techniques to extract tumor regions and estimate tumor volume.

This work is intended for educational and research purposes only.

## Features
- Liver tumor segmentation from volumetric images
- Region growing segmentation (Neighborhood Connected)
- Watershed-based segmentation
- Tumor volume estimation
- Comparison with expert ground truth

## Methods
The following image processing techniques are used:
- Intensity thresholding
- Neighborhood Connected (seed-based region growing)
- Watershed segmentation
- Morphological operations

## Requirements
- Python 3.x
- SimpleITK
- NumPy
- Matplotlib (optional)

## Installation
pip install simpleitk numpy matplotlib
ipython Segment_Tumor.py Patient_MRI.mha Result.mha 50 90 2545 2550 Validated_Seg.mha

## Parameters
- **Patient_MRI.mha**: input medical image  
- **Result.mha**: output segmentation file  
- **50 90**: preprocessing intensity thresholds  
- **2545 2550**: tumor intensity range  
- **Validated_Seg.mha**: ground truth segmentation of an expert 

## Segmentation Modules

### neighborhood_connected_algorithm.py
Seed-based region growing segmentation.  
Expands the tumor region starting from a seed voxel using intensity similarity.

### watershed_algorithm.py
Gradient-based watershed segmentation.  
Used to separate touching anatomical structures and refine tumor boundaries.

## Output
- Binary tumor segmentation mask (.mha)
- Tumor volume estimation
- Basic comparison with expert segmentation

## Limitations
- Sensitive to threshold and seed selection
- Classical image processing only
- Limited robustness for heterogeneous tumors

## Disclaimer
This project is for educational and research purposes only.  
It is not intended for clinical diagnosis or medical use.