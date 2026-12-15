# Traffic Sign Recognition Using Deep Learning

## Project Overview

This project implements a Convolutional Neural Network (CNN) to recognize and classify traffic signs using the German Traffic Sign Recognition Benchmark (GTSRB) dataset.

The model classifies traffic signs into 43 categories and achieves a test accuracy of 98.71%. This project demonstrates the application of computer vision and deep learning in intelligent transportation systems and driver assistance technologies.

## Project Objectives

- Recognize and classify traffic signs from images.
- Perform image preprocessing and normalization.
- Develop a CNN-based image classification model.
- Improve model generalization using data augmentation.
- Evaluate model performance using classification metrics.
- Predict traffic sign categories from individual images.

## Dataset

German Traffic Sign Recognition Benchmark (GTSRB)

| Parameter | Value |
| --- | ---: |
| Original Training Images | 39,209 |
| Training Split | 27,446 |
| Validation Split | 11,763 |
| Testing Images | 12,630 |
| Traffic Sign Classes | 43 |
| Image Dimensions | 30 x 30 x 3 |
| Training Ratio | 70% |
| Validation Ratio | 30% |

The dataset contains traffic signs such as speed limits, stop signs, no-entry signs, pedestrian crossings, traffic signals and directional signs.

## Tools and Technologies

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Pillow
- Kaggle
- Jupyter Notebook

## Project Workflow

### 1. Dataset Exploration

- Identification of traffic sign categories.
- Visualization of class distributions.
- Visualization of sample traffic sign images.

### 2. Image Preprocessing

- Loading images using OpenCV.
- Resizing images to 30 x 30 pixels.
- Converting images into NumPy arrays.
- Normalizing pixel values.
- Shuffling and splitting the dataset.
- One-hot encoding of class labels.

### 3. Data Augmentation

- Image rotation
- Zoom transformation
- Width and height shifting
- Shear transformation

Data augmentation is used to improve model generalization and reduce overfitting.

### 4. CNN Model Architecture

| Layer | Configuration |
| --- | --- |
| Input | 30 x 30 x 3 |
| Conv2D | 16 filters, ReLU |
| Conv2D | 32 filters, ReLU |
| MaxPooling2D | 2 x 2 |
| Batch Normalization | Applied |
| Conv2D | 64 filters, ReLU |
| Conv2D | 128 filters, ReLU |
| MaxPooling2D | 2 x 2 |
| Batch Normalization | Applied |
| Flatten | Feature vector |
| Dense | 512 neurons, ReLU |
| Batch Normalization | Applied |
| Dropout | 0.5 |
| Output | 43 neurons, Softmax |

### 5. Model Training

- Optimizer: Adam
- Initial Learning Rate: 0.001
- Loss Function: Categorical Crossentropy
- Epochs: 30
- Batch Size: 32
- Evaluation Metric: Accuracy

## Model Performance

| Metric | Result |
| --- | ---: |
| Final Training Accuracy | 99.74% |
| Final Validation Accuracy | 99.93% |
| Test Accuracy | 98.71% |
| Macro Average Precision | 97% |
| Macro Average Recall | 97% |
| Macro Average F1-Score | 97% |
| Weighted Average F1-Score | 99% |

The CNN achieved strong classification performance across the 43 traffic sign categories on the benchmark test dataset.

## Model Evaluation

The model is evaluated using:

- Training and validation accuracy curves
- Training and validation loss curves
- Confusion matrix
- Classification report
- Precision, recall and F1-score
- Actual versus predicted traffic sign visualizations

## Traffic Sign Prediction

The notebook includes a prediction function that accepts an individual traffic sign image, preprocesses it, predicts its category and displays the predicted traffic sign label.

The notebook also includes code to save the trained model in H5 format.

## Applications

- Advanced Driver Assistance Systems (ADAS)
- Autonomous vehicle research
- Intelligent transportation systems
- Traffic sign recognition systems
- Computer vision research

## How to Run

1. Clone or download this repository.
2. Obtain the GTSRB dataset.
3. Install the required Python libraries.
4. Open the Jupyter Notebook.
5. Update the dataset paths according to your environment.
6. Run the notebook cells sequentially.
7. Evaluate the model and test individual traffic sign predictions.

## Compatibility and Limitations

- The original notebook uses Kaggle-specific dataset paths.
- Some TensorFlow and Keras methods may require updates when using newer library versions.
- The project performs image classification rather than real-time object detection or tracking.
- Performance on real-world driving footage has not been evaluated in this notebook.

## Future Improvements

- Real-time traffic sign detection using YOLO.
- Video-based traffic sign recognition and tracking.
- Deployment using Streamlit or Flask.
- Model optimization for embedded systems.
- Evaluation under different weather and lighting conditions.

## Author

Theiva A

Python | Machine Learning | Deep Learning | Computer Vision

GitHub: https://github.com/Theiva-png
