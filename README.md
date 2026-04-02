# ASL Hand Gesture Recognition using CNN

## 📌 Introduction

This project presents a deep learning-based approach for recognizing American Sign Language (ASL) hand gestures using Convolutional Neural Networks (CNN). The system is designed to identify hand gestures representing alphabets and convert them into readable text, helping bridge the communication gap between hearing-impaired individuals and others.

---

## 🎯 Objective

* To build an image classification model for ASL hand gestures
* To apply deep learning techniques for gesture recognition
* To develop a real-time prediction system using webcam input
* To create an efficient and scalable solution for assistive communication

---

## 🧠 Methodology

### 1. Data Collection

The dataset consists of labeled images representing different ASL alphabets. Each class corresponds to a specific hand gesture.

### 2. Data Preprocessing

* Images resized to 64x64 pixels
* Pixel values normalized (0 to 1)
* Invalid or corrupted images removed
* Labels converted into one-hot encoded format

### 3. Data Augmentation

To improve model performance and generalization:

* Width and height shifting
* Zooming
* Image transformations applied using ImageDataGenerator

### 4. Model Architecture

A Convolutional Neural Network (CNN) is used with the following layers:

* Convolutional Layers (feature extraction)
* Batch Normalization (stabilization)
* Max Pooling (dimensionality reduction)
* Flatten Layer
* Dense Layers (fully connected)
* Dropout (overfitting prevention)
* Output Layer with Softmax activation

### 5. Model Training

* Optimizer: Adam
* Loss Function: Categorical Crossentropy
* Evaluation Metric: Accuracy
* Train-test split: 80:20

The model achieved high accuracy on both training and validation datasets.

### 6. Model Saving

The trained model is saved in `.keras` format for future use and deployment.

### 7. Prediction System

* Image-based prediction function implemented
* Real-time gesture recognition using webcam
* Outputs predicted class with confidence score

---

## 🚀 Features

* Image-based ASL gesture recognition
* Real-time webcam prediction
* Deep learning-based classification
* Data augmentation for better accuracy
* Clean and modular code structure

---

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* OpenCV
* NumPy
* Matplotlib
* Scikit-learn

---

## 📂 Project Structure

```
ASL-Hand-Gesture-Recognition/
│
├── ASL_Hand_Gesture_CNN.ipynb   # Model training notebook
├── webcam_live.py              # Real-time prediction script
├── classes.json                # Class labels
├── README.md                   # Project documentation
```

---

## 📊 Results

* High training accuracy (~99%)
* Strong validation performance
* Real-time predictions working successfully

---

## ⚠️ Limitations

* Performance depends on lighting conditions
* Requires proper hand positioning
* Limited to trained gesture classes

---

## 🔮 Future Improvements

* Add more gesture classes (words/sentences)
* Improve robustness using larger datasets
* Deploy as a web application
* Integrate with mobile applications

---

## 🏁 Conclusion

This project demonstrates the effectiveness of Convolutional Neural Networks in image-based gesture recognition. The system successfully identifies ASL hand gestures and provides real-time predictions, showcasing the potential of deep learning in assistive technologies.

---

## 👩‍💻 Author

**Yashasvee Masani**

---

## 💡 Note

Dataset and model files are excluded from this repository to keep it lightweight.
