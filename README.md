# 📱 Spam SMS Detector  
![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-Text%20Classification-brightgreen)
![License](https://img.shields.io/badge/License-Academic-blue)

---

## 🧠 Project Title
**AI-Based Spam SMS Detector**

---

## 📘 Overview
This project aims to detect **spam SMS messages** using **Machine Learning** and **Deep Learning** techniques.  
It classifies text messages as:
- ✅ **Ham** – legitimate messages  
- 🚫 **Spam** – unwanted or fraudulent messages  

Developed as part of the **AI Mini Project (BCA Honors)** at  
📍 *Nitte Institute of Professional Education, Mangalore (2025–26)*

---

## 🎯 Objectives
- Build a reliable **AI-driven SMS spam classifier**  
- Compare multiple **ML/DL models** for performance  
- Handle **class imbalance** effectively  
- Create an **interactive prediction interface** using IPyWidgets  

---

## 🧩 Dataset
- **Name:** SMS Spam Collection Dataset  
- **Records:** 5,572 messages  
- **Distribution:** 86.6% Ham, 13.4% Spam  
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/sms+spam+collection)

---

## ⚙️ Methodology

### 🔹 Data Preprocessing
- Removed unnecessary columns  
- Label-encoded target (`ham` → 0, `spam` → 1)  
- Tokenized and vectorized text  
- Split into **train (80%)** and **test (20%)** sets  

### 🔹 Models Implemented

| Model | Description | F1-Score | Accuracy |
|-------|--------------|----------|-----------|
| **Multinomial Naive Bayes (MNB)** | TF-IDF + Probabilistic Baseline | 0.8404 | 0.9632 |
| **Custom Embedding Model** | Simple Neural Net | 0.6134 | - |
| **Bi-LSTM** | Contextual sequence learning | 0.9166 | 0.9785 |
| **Universal Sentence Encoder (USE)** | Transfer Learning model | ⭐ **0.9518** | ⭐ **0.9847** |

---

## 🧮 Technologies Used
- **Languages:** Python  
- **Libraries:**  
  - 🧰 `pandas`, `numpy`, `matplotlib`, `seaborn`  
  - 🤖 `scikit-learn`, `tensorflow`, `keras`  
  - 🔤 `tensorflow_hub`, `nltk`  
  - 🎛️ `ipywidgets` (for interactive testing)  

---

## 💡 Key Features
- 📊 Comparative analysis of ML & DL models  
- 🧠 Transfer Learning via **Universal Sentence Encoder (USE)**  
- 🎛️ Interactive SMS classifier with live predictions  
- 📈 Evaluation based on **Accuracy**, **Precision**, **Recall**, **F1-score**

---

## 🧠 Learning Outcomes
- Deep understanding of **NLP and Sequential Models** (Bi-LSTM)  
- Proficiency in **Transfer Learning for Text Classification**  
- Practical experience handling **imbalanced data**  
- Model performance analysis & overfitting prevention  

---

## 🚀 Future Enhancements
- Add **Early Stopping** and **Hyperparameter Tuning** for Bi-LSTM  
- Integrate **meta-features** like URL count or symbol frequency  
- Deploy using **Docker** or **TensorFlow Lite**  
- Apply **data augmentation (SMOTE)** to improve recall  

---


Under the guidance of  
👩‍🏫 **Amrithkala Shetty**  
Assistant Professor, Department of Computer Applications  
Nitte Institute of Professional Education, Mangalore  

---

## 🖼️ Example Output

```python
Enter your message: "Congratulations! You have won a free iPhone!"
Prediction: 🚫 Spam
Enter your message: "Hi, are we meeting at 5 PM tomorrow?"
Prediction: ✅



