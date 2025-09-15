# Item Identification in Supermarket

This README provides detailed information about the dataset and experimental results using Object Detection models in the thesis project.

## Dataset

### Image Collection of Dataset
The dataset is collected from retail stores and supermarkets. Product dataset includes 2,463 Train, 267 Validation and 399 Test Images with 100 known classes + "unknown" class.

### Labeling Images
Images were labeled using the Label Studio application.

Example of labeling images:

![Ex_of_label](picREADME/Labeling%20Dataset.png)

## Results

### Detection
YOLOv8s achieved the highest mAP50-95 (0.549), mAP50 (0.865) and Recall metrics (0.786). The Precision metric reached a significant score (0.849).

### Classification
**Transfer Learning ViT B16** reached the highest accuracy 0.7887 in **Validation**, and 0.7732 in **Test**.

More information in [Detailed Results](#detailed-results)

## Detailed Results

**Detection Results**
![detection_results](picREADME/detection_result.png)

**Classification Results**
![classification_results](picREADME/classification_result.png)