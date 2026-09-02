# 🫁 Pneumonia Detection Using AI & Machine Learning

> **An AI/ML-based system for detecting pneumonia from chest X-ray images using Deep Learning.**

## 📌 About the Project

Pneumonia Detection is a Deep Learning project that analyzes **chest X-ray images** and classifies them into two categories:

* 🟢 **Normal**
* 🔴 **Pneumonia**

The project uses a Convolutional Neural Network (CNN) based approach to automatically learn visual patterns from chest X-ray images and predict whether an image indicates pneumonia.

The dataset used in the project is organized into `NORMAL` and `PNEUMONIA` image classes. The notebook also performs model evaluation using a confusion matrix and classification report.

---

## 🎯 Project Objective

The main objective of this project is to build a Deep Learning model that can assist in the **automated classification of chest X-ray images** as Normal or Pneumonia.

### Key Goals

* Detect pneumonia from chest X-ray images
* Apply Deep Learning for medical image classification
* Train a CNN-based image classification model
* Evaluate model performance using multiple classification metrics
* Visualize and analyze model performance

---

## 🧠 Technologies Used

| Technology            | Purpose              |
| --------------------- | -------------------- |
| 🐍 Python             | Programming Language |
| 🧠 TensorFlow / Keras | Deep Learning        |
| 🔢 NumPy              | Numerical Operations |
| 🐼 Pandas             | Data Processing      |
| 📊 Matplotlib         | Data Visualization   |
| 📈 Seaborn            | Visualization        |
| 🔬 OpenCV             | Image Processing     |
| 🤖 Scikit-learn       | Model Evaluation     |

The notebook imports Keras/TensorFlow components including `Conv2D`, `MaxPool2D`, `Flatten`, `Dropout`, `BatchNormalization`, and image data generators.

---

## 🏗️ Model Architecture

The project uses a CNN-based architecture containing layers such as:

```text
Input Chest X-ray Image
          ↓
       Conv2D
          ↓
Batch Normalization
          ↓
     Max Pooling
          ↓
       Conv2D
          ↓
      Dropout
          ↓
Batch Normalization
          ↓
     Max Pooling
          ↓
   Additional CNN Layers
          ↓
        Flatten
          ↓
        Dense
          ↓
       Sigmoid
          ↓
 Normal / Pneumonia
```

The model uses **Binary Cross-Entropy** as the loss function and **Accuracy** as a training metric.

---

## 🔄 Project Workflow

```text
Chest X-ray Dataset
        ↓
Data Loading
        ↓
Image Preprocessing
        ↓
Data Augmentation
        ↓
Train / Validation Split
        ↓
CNN Model
        ↓
Model Training
        ↓
Prediction
        ↓
Model Evaluation
        ↓
Normal / Pneumonia
```

---

## 📂 Dataset Structure

The dataset contains separate directories for Normal and Pneumonia X-ray images:

```text
Data/
└── chest_xray/
    └── chest_xray/
        ├── train/
        │   ├── NORMAL/
        │   └── PNEUMONIA/
        │
        ├── test/
        │   ├── NORMAL/
        │   └── PNEUMONIA/
        │
        └── val/
            ├── NORMAL/
            └── PNEUMONIA/
```

The notebook accesses chest X-ray images from `NORMAL` and `PNEUMONIA` directories.

---

## ⚙️ Model Training

The model is trained using image data generators with validation data. Training is configured for **10 epochs** with callbacks for learning-rate adjustment and early stopping.

```python
epochs = 10
batch_size = 64
```

The training process monitors both training and validation performance.

---

## 📊 Model Evaluation

The project evaluates the trained model using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix
* Classification Report

The notebook generates predictions on the validation data and converts prediction probabilities into binary classes using a threshold of `0.5`.

### Evaluation Metrics

```text
Accuracy
Precision
Recall
F1-Score
Confusion Matrix
Classification Report
```

---

## 📈 Training Results

During training, the model achieved increasing training accuracy across the early epochs. For example, the recorded training accuracy reached approximately **94.44% by Epoch 6**.

However, the validation accuracy shown in the notebook remained around **50%**, indicating that the model may require further improvement and tuning for better generalization.

> ⚠️ **Note:** This project is intended for educational and research purposes and should not be used as a substitute for professional medical diagnosis.

---

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/pneumonia-detection.git
cd pneumonia-detection
```

### 2. Install Dependencies

```bash
pip install tensorflow keras numpy pandas matplotlib seaborn opencv-python scikit-learn
```

### 3. Prepare the Dataset

Place the chest X-ray dataset in the expected directory structure:

```text
Data/
└── chest_xray/
    └── chest_xray/
        ├── train/
        ├── test/
        └── val/
```

### 4. Run the Notebook

Open:

```text
ND_project.ipynb
```

You can run it using:

* Google Colab
* Jupyter Notebook
* JupyterLab

---

## 🔮 Future Improvements

Some possible improvements for this project include:

* Transfer Learning using pretrained models
* Better data augmentation
* Hyperparameter tuning
* Improving validation performance
* Adding Grad-CAM for model explainability
* Deploying the model as a web application
* Creating a simple user interface for X-ray prediction
* Testing the model on a larger and more diverse dataset

---

## 📌 Disclaimer

This project is developed for **educational and research purposes only**.

The predictions generated by this model should **not be considered a medical diagnosis**. A qualified healthcare professional should always be consulted for medical evaluation.

---

## 👨‍💻 Author

**Sukhamay Bera**

🎓 MCA Student
💻 AI/ML & Computer Science Enthusiast

---

## ⭐ If You Like This Project

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub!
