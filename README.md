# Arrhythmia-Detection-Project
Machine Learning project for arrhythmia detection using ECG data and Python.

# ECG Arrhythmia Detection Using 1D CNN

### Deep Learning-Based Automated Multi-Class Heartbeat Classification

**Amity University Rajasthan, Jaipur**  
**Course:** M.Sc. Data Science  
**Research Area:** Biomedical Deep Learning & Signal Processing

---

## Project Overview

This project focuses on detecting and classifying cardiac arrhythmias from raw ECG signals using a 1D Convolutional Neural Network (1D-CNN).

The model automatically classifies ECG heartbeats into five different categories, helping analyze abnormal cardiac rhythms.

## Research Objectives

- Detect different types of heartbeats from ECG signals.
- Apply signal processing and noise removal techniques.
- Develop a 1D-CNN deep learning model.
- Evaluate multi-class heartbeat classification performance.

## Dataset

**PhysioNet MIT-BIH Arrhythmia Database**

- Patient records: 11
- Sampling frequency: 360 Hz
- Total segmented beats: 24,683
- Training samples: 19,746
- Testing samples: 4,937
- Input window: 360 samples

## Data Preprocessing

1. ECG signal loading
2. 4th-order Butterworth bandpass filtering (0.5–45 Hz)
3. Z-score normalization
4. R-peak centered segmentation
5. Stratified train-test splitting (80:20)

## Model Architecture

**1D Convolutional Neural Network**

- Conv1D (32 filters, kernel size 5, ReLU)
- Batch Normalization
- MaxPooling1D
- Conv1D (64 filters, kernel size 5, ReLU)
- Batch Normalization
- MaxPooling1D
- Conv1D (128 filters, kernel size 3, ReLU)
- MaxPooling1D
- Flatten
- Dense (128 neurons, ReLU)
- Dropout (0.5)
- Dense (5 neurons, Softmax)

Total parameters: 724,485

## Classification Categories

1. Normal (N)
2. Premature Ventricular Contraction (PVC)
3. Left Bundle Branch Block (LBBB)
4. Right Bundle Branch Block (RBBB)
5. Atrial Premature Contraction (APC)

## Model Results

According to the project poster:

- Test Accuracy: 99.6%
- Weighted F1-score: 0.99
- Macro F1-score: 0.95
- Test samples: 4,937

## Technologies Used

- Python
- Google Colab
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- SciPy

## Project Poster

![ECG Arrhythmia Detection Project Poster](Arrhythmia%20Detection%20Project%20Poster.png)

## Project Files

- `Arrhythmia_Detection_Project_.ipynb` – Jupyter Notebook containing the project implementation.
- `Arrhythmia Detection Project Poster.png` – Research project poster.
- `README.md` – Project documentation.

## Conclusion

This project demonstrates the application of deep learning and signal processing techniques for automated ECG heartbeat classification using a 1D-CNN model.

---

**Developed by:** Aastha Bajiya  
**Course:** M.Sc. Data Science  
**University:** Amity University Rajasthan, Jaipur
