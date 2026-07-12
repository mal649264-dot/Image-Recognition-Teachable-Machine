# Image-Recognition-Teachable-Machine

A practical Artificial Intelligence project focused on image recognition and classification. This model is trained to recognize and distinguish between fitness equipment: **Jump Ropes** and **Dumbbells** using Google's Teachable Machine and Python.

---

## 📌 Task Overview & Instructions

This repository contains the complete implementation of the assigned task, structured as follows:

1. **Model Training:** Trained an image recognition model using Google's Teachable Machine with two distinct classes.
2. **Model Export:** Downloaded the trained weights in **TensorFlow ➔ Keras format** (`keras_model.h5` and `labels.txt`).
3. **Python Implementation:** Developed a Python script to load the model, process an input image, and predict its respective class.
4. **Deployment & Documentation:** Uploaded all project components to GitHub alongside a comprehensive documentation guide.

---

## 🛠️ Project Steps & Methodology

### 1. Dataset & Training (Teachable Machine)
* **Classes Configured:**
  * `Class 1: Jump_Rope` — Captured/uploaded various angles, orientations, and states of a jump rope.
  * `Class 2: Dumbbells` — Gathered diverse images of dumbbells under different lighting conditions.
* **Evaluation:** The model was trained and evaluated on-site to ensure optimal classification accuracy before export.

### 2. Model Files
The exported files included in this repository are:
* `keras_model.h5`: The trained deep learning model containing weights and architecture.
* `labels.txt`: The text file mapping the index to the class names (`Jump_Rope` and `Dumbbells`).

### 3. Python Script Workflow
The Python environment requires `tensorflow`, `pillow`, and `numpy`. The script performs the following steps:
1. Loads the pre-trained Keras model and labels.
2. Accepts an input image and resizes it to `224x224` pixels to fit the model's expected shape.
3. Normalizes the image array data.
4. Executes a prediction (`model.predict`) and prints the predicted class along with its **Confidence Score**.

---

## 📊 Evaluation & Output Screenshot

Below is a screenshot demonstrating the execution of the Python script, confirming that the model successfully loads and classifies the test input with high confidence:

![Project Output Screenshot](your_screenshot_name_here.png)

*(Note: Replace `your_screenshot_name_here.png` with the actual filename of your uploaded screenshot to display it here automatically).*
