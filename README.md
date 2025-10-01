# 🎓 SVM Pass/Fail Classifier

This project implements a **Support Vector Machine (SVM)** model to predict whether a student will **Pass** or **Fail** based on their exam scores and other input features.

---

## 📌 Project Overview
The goal of this project is to:
- Train an **SVM classifier** on student exam data.
- Predict whether a student will **pass or fail**.
- Provide visualization of decision boundaries (if applicable).
- Evaluate model performance using standard metrics.

---

## 📂 Dataset
The dataset contains features such as:
- **Student ID**
- **Exam Scores**
- **Study Hours**
- **Pass/Fail Label**

📄 Example dataset: `student_exam_tree.csv`

---

## ⚙️ Installation & Requirements
Make sure you have the following installed:

```bash
python 3.8+
numpy
pandas
scikit-learn
matplotlib
seaborn
```

Install dependencies with:

```bash
pip install -r requirements.txt
```

---

## 🚀 Usage
1. Clone this repository:
   ```bash
   git clone https://github.com/Gokul-bit165/SVM-pass-fail.git
   cd SVM-pass-fail
   ```

2. Run the training script:
   ```bash
   python svm_classifier.py
   ```

3. Results will include:
   - Accuracy, Precision, Recall, F1-score
   - Confusion Matrix
   - (Optional) Decision boundary visualization

---

## 📊 Model Evaluation
The SVM model is evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

---

## 📝 Future Improvements
- Add hyperparameter tuning with GridSearchCV.
- Compare SVM with Logistic Regression, Decision Trees, and Random Forest.
- Deploy model using Flask or Streamlit for interactive predictions.

---

## 🤝 Contributing
Contributions are welcome! Please open an issue or submit a pull request.

## Desision tree:
![desision tree](decision_tree_plot.png)
---

## 📜 License
This project is licensed under the MIT License.
