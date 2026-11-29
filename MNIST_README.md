# Handwritten Digit Recognition Using Neural Networks (MNIST Dataset)

**Submitted by:** Mansi Sheoran  
**Domain:** Artificial Intelligence Internship (October 2026)  
**Organization:** Naviotech Solution Pvt. Ltd.

## Project Overview
This project implements a Multi-Layer Perceptron (MLP) Neural Network using TensorFlow and Keras to classify handwritten digits (`0–9`) from the MNIST dataset with over **97% test accuracy**.

## Dataset Information
* **Dataset:** MNIST Handwritten Digits Dataset
* **Total Samples:** 70,000 grayscale images (`28 × 28` pixels)
* **Training Set:** 60,000 images
* **Testing Set:** 10,000 images
* **Classes:** 10 digits (`0` through `9`)

## Neural Network Architecture
* **Input Layer:** 784 flattened pixel features (normalized to `[0, 1]`)
* **Hidden Layer 1:** 128 neurons (`ReLU` activation) + `Dropout(0.2)`
* **Hidden Layer 2:** 64 neurons (`ReLU` activation) + `Dropout(0.2)`
* **Output Layer:** 10 neurons (`Softmax` activation)
* **Optimizer & Loss:** `Adam` optimizer with `sparse_categorical_crossentropy`

## Setup & Execution
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run the training and evaluation script:
   ```bash
   python mnist_digit_classification.py
   ```

## Repository Contents
* `mnist_digit_classification.py` – Complete Python source code for preprocessing, training, and evaluation
* `requirements.txt` – Required Python packages
* `MNIST_Digit_Classification_Presentation-v2.pptx` – 10-slide project presentation
* `MNIST_Digit_Classification_Project_Report.docx` – Detailed project documentation
* `README.md` – Repository overview and usage instructions
