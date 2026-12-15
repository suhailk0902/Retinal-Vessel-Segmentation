# Retinal-Vessel-Segmentation
A Multi-stage Retinal Vessel Segmentation pipeline on High-Resolution Fundus (HRF) images using green-channel extraction, FOV estimation, CLAHE contrast enhancement, multiscale Frangi vesselness filtering and hysteresis thresholding.

I developed this project during my first semester of MSc Advanced Artificial Intelligence at Newcastle University. It is a part of Image Processing module. I was given a dataset consisting 15 HRF retina images combined with Ground Truth. My task was to detect and segment retinal blood vessels from the provided fundus images and analyse how good the results match with the provided Ground Truth. The purpose of this project is to reinforce image processing fundamentals, enabling me to apply and advance these skills in industry, research or independent study.

I created a pipeline by using Green-channel extraction and I divided 15 images into 5 test imaages and 10 train images. I then tuned filter scales and thresholds via grid search on held-out training scans and evaluated on 10 test images, achieving 0.821 mIoU, 0.813 Dice, 0.819 sensitivity, and 0.965 AUC while conducting ablation and significance analyses.

The tools that I used during this project are Python, OpenCV, NumPy, Pandas, Matplotlib, scikit-image, and SciPy. And, I executed this complete project on VS Code and Jupyter. 
