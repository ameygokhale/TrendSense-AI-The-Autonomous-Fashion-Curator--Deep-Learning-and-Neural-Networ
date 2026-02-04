# TrendSense AI: The Autonomous Fashion Curator

*End-to-End AI Application for Fashion E-Commerce*

## Project Overview
**TrendSense AI** is a comprehensive Deep Learning project designed to simulate a real-world scenario at a fashion startup. The goal is to automate the categorization of inventory using both **Computer Vision** (for product images) and **Natural Language Processing** (for product descriptions).

This project was built to satisfy the requirements of the **"Deep Learning & Neural Networks"** module syllabus, covering everything from basic perceptrons to deployment-ready models.

---

## The Scenario
You have been hired as the **Lead AI Engineer** at *TrendSense*, a rising e-commerce platform. The company is overwhelmed by thousands of new arrivals daily. 

**The Challenge:** Manual tagging of items (e.g., "Is this a shoe or a shirt?") is too slow.
**The Solution:** An intelligent "Dual-Brain" system:
1.  **The Visual Cortex (CNN):** "Sees" the product image to classify it.
2.  **The Language Center (LSTM):** "Reads" the product name to understand context.

---

## Coverage

| Phase | Module / Topic | Implementation Details |
| :--- | :--- | :--- |
| **Phase 1** | **Intro to DL & Basics** | Data Preprocessing, Single Neuron (Perceptron) from scratch, Basic MLP. |
| **Phase 2** | **Building & Training NNs** | CNN Architecture, ReLU/Softmax, Dropout, Batch Normalization, Adam Optimizer. |
| **Phase 3** | **Architectures (CNN/RNN)** | Sequence Modeling, Text Tokenization, Embedding Layers, LSTM/Bi-LSTM. |
| **Phase 4** | **Tools & Deployment** | Model Evaluation, Saving Weights (`.h5`), Simulating an Inference API. |

---

## Tech Stack

* **Language:** Python 3.x
* **Deep Learning Framework:** TensorFlow / Keras
* **Computer Vision:** OpenCV (`cv2`)
* **Data Manipulation:** NumPy, Pandas
* **Visualization:** Matplotlib
* **Environment:** Jupyter Notebook / Google Colab

---

## Dataset
We utilize the **Fashion Product Images (Small)** dataset.
* **Source:** [Kaggle](https://www.kaggle.com/paramaggarwal/fashion-product-images-small)
* **Content:** * `images/`: Folder containing thousands of product images (40k+).
    * `styles.csv`: Metadata containing categories and product names.

---

## Model Architectures

### 1. The Visual Cortex (CNN)
Designed to process 28x28 grayscale images.
* **Input:** (28, 28, 1)
* **Layers:** * 2x Convolutional Layers (`Conv2D`) for feature extraction.
    * 2x Max Pooling Layers (`MaxPooling2D`) for dimensionality reduction.
    * Batch Normalization for stability.
    * Dense Layer with Dropout (0.5) to prevent overfitting.
* **Output:** Softmax probability distribution across categories.

### 2. The Language Center (RNN/LSTM)
Designed to process text descriptions.
* **Input:** Tokenized sequences (padded to length 20).
* **Layers:**
    * Embedding Layer (Vocab size: 5000).
    * Bidirectional LSTM (64 units) for context understanding.
* **Output:** Softmax probability distribution.

---

## How to Run

1.  **Clone/Download this repository.**
2.  **Download the Dataset:**
    * Place `styles.csv` in the root folder.
    * Extract the images into an `images/` folder in the root.
3.  **Install Dependencies:**
    ```bash
    pip install tensorflow pandas numpy opencv-python matplotlib scikit-learn
    ```
4.  **Launch the Notebook:**
    ```bash
    jupyter notebook TrendSense_AI.ipynb
    ```
5.  **Execute Phase 1 to 4:** Run the cells sequentially to preprocess data, train models, and test the API simulation.

---

## Results

The notebook concludes with a visual **"Report Card"** showing:
* **Visual Accuracy:** A grid of test images with Green (Correct) or Red (Incorrect) labels.
* **Text Accuracy:** A comparison table of product descriptions vs. predicted categories.

---

## License
The dataset belongs to its respective owners on Kaggle.