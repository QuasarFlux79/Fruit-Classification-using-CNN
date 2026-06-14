# Automated Fruit Classification System using CNN

A custom Deep Learning computer vision pipeline designed to automate multi-class image recognition and quality grading across 33 distinct fruit categories.

## 🚀 Key Features
* **Deep CNN Architecture:** Built a 4-layer Convolutional Neural Network utilizing sequential Conv2D layers for spatial feature extraction and MaxPooling2D for dimensionality reduction.
* **Overfitting Mitigation:** Incorporated aggressive Dropout layers to ensure robust generalization on unseen validation image data.
* **High-Accuracy Performance:** Achieved a **95.77% validation accuracy** and 99.96% training accuracy using the Adam optimization algorithm over 10 epochs.
* **Data Preprocessing Grid:** Automated the ingestion, color-scale normalization, and batch grid resizing of high-resolution images down to a uniform $48 \times 48$ dataset dimension.

## 🛠️ Tech Stack & Libraries
* **Core Framework:** TensorFlow, Keras
* **Image Processing:** OpenCV (cv2)
* **Data Visualization:** Matplotlib, JSON (for metric logging)

## 📊 Performance Visualization
*Final model weights are serialized into standard legacy `.h5` files.*
