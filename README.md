# Human Emotion Detection Using Images

### Emotions: Angry | Sad | Happy

## Project Overview

This project implements a **Human Emotion Detection system using facial images**. The deep learning model classifies human emotions into **Angry**, **Sad**, and **Happy** by analyzing facial expressions from images.

The project was developed using **Google Colab**, **Jupyter Notebook**, and a **Kaggle dataset**, following a **LeNet-inspired Convolutional Neural Network (CNN)** architecture enhanced with modern deep learning techniques.

---

## Tools and Technologies

* Python
* TensorFlow / Keras
* OpenCV
* NumPy
* Matplotlib
* Google Colab
* Jupyter Notebook

---

## Dataset

* Source: **Kaggle**
* Data Type: Facial expression images
* Emotion Classes:

  * Angry
  * Sad
  * Happy

### Preprocessing Steps

* Image resizing and rescaling
* Pixel value normalization
* Data split into training and validation sets

---

## Model Architecture (LeNet-based CNN)

The model is based on a **customized LeNet architecture**, designed for image-based emotion classification. It incorporates **Batch Normalization**, **Dropout**, and **L2 regularization** to improve training stability and reduce overfitting.

### Architecture Details

* **Input Layer**

  * Accepts RGB images with dynamic height and width `(None, None, 3)`

* **Preprocessing Layer**

  * Image resizing and rescaling

* **Convolution Block 1**

  * Conv2D with configurable filters and kernel size
  * ReLU activation
  * L2 kernel regularization
  * Batch Normalization
  * Max Pooling
  * Dropout

* **Convolution Block 2**

  * Conv2D with increased filters
  * ReLU activation
  * L2 kernel regularization
  * Batch Normalization
  * Max Pooling

* **Flatten Layer**

  * Converts feature maps into a 1D vector

* **Fully Connected Layers**

  * Dense layer with ReLU activation
  * Batch Normalization
  * Dropout
  * Second Dense layer with ReLU activation
  * Batch Normalization

* **Output Layer**

  * Dense layer with **Softmax activation**
  * Outputs probabilities for **Angry, Sad, and Happy**

This architecture enables the model to effectively learn facial features such as eye shape, eyebrow movement, and mouth curvature for accurate emotion classification.

---

## Features

* Image-based emotion detection
* Supports three emotion classes: Angry, Sad, Happy
* Uses Batch Normalization and Dropout for better generalization
* Configurable architecture using centralized parameters
* Scalable and extendable design

---

## How to Run the Project

### Step 1: Clone the Repository

### Step 2: Open the Notebook

* Upload the notebook to **Google Colab**
  OR
* Run it locally using **Jupyter Notebook**

### Step 3: Install Dependencies

```bash
pip install tensorflow opencv-python numpy matplotlib
```

### Step 4: Execute the Notebook

* Run all cells sequentially
* Train the model
* Evaluate emotion predictions on test images

---

## Results

The model successfully classifies facial images into **Angry**, **Sad**, and **Happy** emotions with reliable performance. Accuracy improves with proper lighting conditions and clear facial visibility.

---

## Applications

* Human–Computer Interaction
* Emotion-aware AI systems
* Mental health analysis
* Smart surveillance
* Academic and learning projects

---

## Future Enhancements

* Add more emotion categories (Neutral, Fear, Surprise, etc.)
* Improve performance using data augmentation
* Optimize architecture for real-time inference
* Deploy as a web or mobile application

---

## Author

**Vineesh Lee**

---
## License

This project is developed for learning purposes. Dataset credits belong to the original Kaggle contributors.
