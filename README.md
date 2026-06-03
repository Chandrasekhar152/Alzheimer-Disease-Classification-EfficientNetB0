# Alzheimer Disease Classification Using EfficientNetB0

## Overview

Alzheimer’s Disease is a progressive neurological disorder that affects memory, thinking, and behavior. Early diagnosis plays a crucial role in slowing disease progression and improving patient care. This project leverages the power of Deep Learning and Transfer Learning using EfficientNetB0 to classify brain MRI scans into different stages of Alzheimer’s Disease.

The model is trained on MRI images and can automatically identify the disease stage based on patterns learned from brain scan data. EfficientNetB0 was selected due to its excellent balance between accuracy and computational efficiency.

---

## Dataset

### Dataset Link

https://drive.google.com/drive/folders/1Jj2uEq5Aab7KqeB7M0GrmvML6AiaKkrF?usp=sharing

### Dataset Classes

The dataset consists of MRI brain images categorized into four classes:

- Mild Demented
- Moderate Demented
- Non Demented
- Very Mild Demented

These categories represent different stages of Alzheimer’s Disease and are widely used in medical image classification research.

---

## Problem Statement

Manual analysis of MRI scans requires expert medical knowledge and can be time-consuming. The objective of this project is to develop an automated system capable of classifying MRI brain images into Alzheimer's Disease stages, assisting healthcare professionals in early diagnosis and decision-making.

---

## Objectives

- Develop a Deep Learning model for Alzheimer's Disease Classification.
- Utilize Transfer Learning with EfficientNetB0.
- Improve MRI image classification accuracy.
- Support early detection of Alzheimer's Disease.
- Reduce dependency on manual diagnosis.

---

## Technologies Used

- Python
- TensorFlow
- Keras
- EfficientNetB0
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- OpenCV
- Jupyter Notebook

---

## Model Architecture

### EfficientNetB0

EfficientNetB0 is a state-of-the-art Convolutional Neural Network (CNN) architecture that achieves high performance with fewer parameters compared to traditional CNN models.

### Key Advantages

- High classification accuracy
- Faster training process
- Efficient feature extraction
- Lower computational cost
- Strong transfer learning capability

The pretrained EfficientNetB0 model is fine-tuned using MRI brain images to classify Alzheimer's Disease stages effectively.

---

## Project Workflow

### 1. Data Collection

MRI brain scan images are collected and organized into four disease categories.

### 2. Data Preprocessing

- Image resizing
- Normalization
- Data cleaning
- Label encoding

### 3. Data Augmentation

To improve model generalization and reduce overfitting:

- Rotation
- Zoom
- Horizontal Flip
- Width Shift
- Height Shift

### 4. Model Development

- Load pretrained EfficientNetB0 weights
- Freeze base layers
- Add custom classification layers
- Configure optimizer and loss function

### 5. Model Training

The model learns disease-specific MRI features from the training dataset.

### 6. Model Evaluation

Performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

### 7. Prediction

The trained model predicts the Alzheimer's stage for new MRI brain scan images.

---

## Project Structure

```text
Alzheimer-Disease-Classification-EfficientNetB0/
│
├── Dataset/
│   ├── MildDemented/
│   ├── ModerateDemented/
│   ├── NonDemented/
│   └── VeryMildDemented/
│
├── Models/
│
├── Results/
│
├── Alzheimer_Disease_Classification.ipynb
│
├── requirements.txt
│
├── README.md
│
└── Saved_Model/
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/Chandrasekhar152/Alzheimer-Disease-Classification-EfficientNetB0.git
```

### Navigate to Project Directory

```bash
cd Alzheimer-Disease-Classification-EfficientNetB0
```

### Install Required Libraries

```bash
pip install tensorflow keras numpy pandas matplotlib scikit-learn seaborn opencv-python
```

---

## Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
Alzheimer_Disease_Classification.ipynb
```

Run all notebook cells sequentially.

---

## Evaluation Metrics

### Accuracy
Measures the percentage of correctly classified MRI images.

### Precision
Measures the accuracy of positive predictions.

### Recall
Measures the model's ability to identify all relevant cases.

### F1 Score
Provides a balance between Precision and Recall.

### Confusion Matrix
Visualizes classification performance across all classes.

---

## Applications

- Medical Image Analysis
- Computer-Aided Diagnosis (CAD)
- Healthcare AI Systems
- Early Alzheimer's Detection
- Clinical Research Support
- Intelligent Healthcare Solutions

---

## Future Enhancements

- Streamlit Web Application Deployment
- Real-Time MRI Prediction System
- Explainable AI using Grad-CAM
- Hyperparameter Optimization
- Larger MRI Dataset Integration
- Cloud Deployment
- Mobile Healthcare Application

---

## Results

The EfficientNetB0-based classification model successfully learns complex MRI image features and classifies Alzheimer's Disease stages effectively. Transfer Learning significantly improves performance while reducing training time and computational requirements.

---

## Conclusion

This project demonstrates the effectiveness of Deep Learning and Transfer Learning using EfficientNetB0 for Alzheimer's Disease Classification. By analyzing MRI brain images, the model can accurately identify disease stages and contribute to early diagnosis and healthcare decision support systems.

---

## Author

**Chandrasekhar Sadhu**

GitHub: https://github.com/Chandrasekhar152

Project Repository: https://github.com/Chandrasekhar152/Alzheimer-Disease-Classification-EfficientNetB0

Dataset: https://drive.google.com/drive/folders/1Jj2uEq5Aab7KqeB7M0GrmvML6AiaKkrF?usp=sharing

---

## License

This project is intended solely for educational and research purposes. It is not a substitute for professional medical diagnosis or clinical decision-making.
