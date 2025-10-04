# Attention-Driven U-Net for Improved Water Body Segmentation from Satellite Imagery

This repository contains the implementation and research paper titled "Attention-Driven U-Net for Improved Water Body Segmentation from Satellite Imagery," accepted at the CICN Conference. It presents an enhanced U-Net architecture designed to accurately segment water bodies from satellite imagery using attention mechanisms and multi-scale feature fusion.

## Research Overview

Accurate segmentation of water bodies from satellite images is important for water resource management, flood monitoring, and environmental studies. Traditional models often struggle with issues such as class imbalance, poor contrast, and loss of fine details.  
This work introduces an improved U-Net model that integrates residual connections, a Dual Attention Block (DAB), and a Multi-Scale Fusion Block (MSFB) to address these limitations.

## Key Contributions

- Improved spatial and contextual feature extraction using attention mechanisms  
- Enhanced ability to detect small and fragmented water bodies  
- Robust segmentation performance on Sentinel-2 satellite images  
- Achieved 91.71 percent accuracy and 81.29 percent IoU, outperforming baseline U-Net and Swin-U-Net models  

## Dataset

- Source: Satellite Images of Water Bodies from Kaggle  
- Total images: 2841 RGB image and mask pairs  
- Resolution: 256 x 256 pixels  
- Split: 80 percent training, 10 percent validation, 10 percent testing  

## Model Architecture

The proposed model is based on the standard U-Net but includes the following improvements:

1. Residual Block to stabilize training and preserve spatial information  
2. Dual Attention Block (DAB) combining channel and spatial attention  
3. Multi-Scale Fusion Block (MSFB) at the bottleneck for capturing fine and broad contextual details  

Skip connections are refined with attention to improve reconstruction of segmentation maps.

## Results

| Model | Accuracy | Precision | Recall | F1-Score | IoU |
|--------|-----------|------------|---------|-----------|------|
| U-Net | 82.92 | - | - | - | 60.22 |
| Swin-U-Net | 88.39 | 94.85 | 80.98 | 87.37 | 77.57 |
| Proposed Model | 91.71 | 95.45 | 84.56 | 89.68 | 81.29 |

The proposed model achieves high accuracy and precision while maintaining a lightweight structure compared to transformer-based architectures.
