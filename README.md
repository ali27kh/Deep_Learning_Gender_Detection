# 👤 Deep Learning Gender Detection

## 📌 Project Overview
This project focuses on detecting gender (Male/Female) from face images using a Convolutional Neural Network (CNN) trained on the UTKFace dataset. The model processes grayscale images resized to 128×128 and predicts gender with high accuracy.

---

## 📂 Dataset
- **UTKFace dataset**: over 20,000 images labeled with age, gender, and ethnicity.  
- In this project, only the gender label is used.  
- Dataset link: [UTKFace on Kaggle](https://www.kaggle.com/datasets/jangedoo/utkface-new)

---

## 🔍 Project Workflow

### 1. Data Preparation
- Extract age and gender from filenames.
- Convert images to grayscale, resize to 128×128, normalize pixel values.

### 2. CNN Model
**Architecture:**
- 3 convolutional layers (64, 128, 256 filters)
- MaxPooling, Batch Normalization, Dropout
- Fully connected layer → Sigmoid output  
- Loss: Binary Crossentropy  
- Optimizer: Adam  
- Early stopping to avoid overfitting.

### 3. Evaluation
- Model performance measured with accuracy and confusion matrix.
- Final model saved as `model_gender.keras`.

### 4. Prediction Example
Test on multiple images:
```python
image_paths = ["test.png", "test5.jpg", "test2.jpg", "test3.jpg", "test4.jpg"]
```
Output: Predicted gender labels displayed above images.

---

## 📊 Results
- Final test accuracy: ~XX.XX%
- Final result for the test:
  ![Result](final_result.png)

---

## 📦 Requirements
```bash
pip install tensorflow numpy pandas matplotlib seaborn pillow scikit-learn
```

---

## ▶️ How to Run
1. Clone the repository:
```bash
git https://github.com/ali27kh/Deep_Learning_Gender_Detection.git
cd Deep_Learning_Gender_Detection
```
2. Place the UTKFace dataset in the project folder.  
3. Run the training script.  
4. Test with custom images.

---

## 📌 Key Insights
- CNNs can achieve high accuracy in gender classification from facial images.
- Preprocessing (grayscale conversion, normalization) improves performance.
- The model can be easily extended to predict age or ethnicity.

---

## 📜 License
MIT License
