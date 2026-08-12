# 🧠 MRI Brain Tumor Detection System using Deep Learning

## 📌 Project Overview
This project is an automated **MRI Brain Tumor Detection System** built using **Deep Learning and Transfer Learning**. It classifies brain MRI images into four categories: **Glioma**, **Meningioma**, **Pituitary Tumor**, and **No Tumor** with very high accuracy.

A pre-trained **Xception CNN model** is used as the backbone, followed by custom dense layers for classification. The system achieves **~99% accuracy** on the test dataset.

---

## 🎯 Objectives
- Detect the presence of brain tumors from MRI images
- Classify tumor type accurately
- Reduce manual diagnosis effort
- Provide a reliable decision-support system

---

## 🧪 Dataset
The dataset is organized into folder-based class labels:

training/
├── glioma/
├── meningioma/
├── pituitary/
└── notumor/

testing/
├── glioma/
├── meningioma/
├── pituitary/
└── notumor/

- Total Classes: **4**
- Data split into **Training, Validation, and Testing**
- Images resized to **299×299**

---

## 🧠 Model Architecture
- **Base Model:** Xception (pre-trained on ImageNet)
- **Custom Layers:**
  - Flatten
  - Dense (128, ReLU)
  - Dropout
  - Dense (Softmax – 4 classes)

---

## ⚙️ Technologies Used
- **Python**
- **TensorFlow & Keras**
- **NumPy, Pandas**
- **Matplotlib, Seaborn**
- **Scikit-learn**
- **Google Colab**

---

## 🚀 Training Details
- Optimizer: **Adamax**
- Loss Function: **Categorical Crossentropy**
- Metrics: **Accuracy, Precision, Recall**
- Epochs: **10**
- Data Augmentation applied for better generalization
- Model checkpoints saved for every epoch

---

## 📊 Performance
| Metric | Accuracy |
|------|---------|
| Training | 99.88% |
| Validation | 98.65% |
| Testing | 99.10% |

- Excellent generalization
- Minimal overfitting
- High precision & recall

---

## 📈 Evaluation
- Classification Report
- Confusion Matrix
- Epoch-wise performance comparison
- Test set evaluation for each saved epoch

---

## 🔍 Prediction
The system can predict tumor type from a single MRI image and display:
- Tumor category
- Confidence score
- MRI image with prediction

---

## 💾 Model Saving
The trained model is saved using:
```python
model.save("my_model.keras")

## 🏥 Applications
- Automated brain tumor detection from MRI scans  
- Clinical decision support for radiologists and doctors  
- Medical image analysis and diagnostics  
- AI-assisted healthcare systems  
- Research and academic projects in medical imaging  

---

## 👨‍💻 Author
**Promit Saha**  
B.Tech (CSE) | Machine Learning & Deep Learning Enthusiast  
Focused on building AI-driven solutions for real-world problems.
