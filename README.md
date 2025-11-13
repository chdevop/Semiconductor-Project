# 🧠 SECOM: Detecting Defective Semiconductor Items

## 📄 Overview

Semiconductor manufacturing is one of the most technologically advanced and highly complex industrial processes. Any defect in the chips can lead to serious financial and operational consequences, making early detection of faults critical. The SECOM dataset provides a valuable real-world scenario for developing machine learning models to detect such defects during wafer fabrication.

In this project, we focus on **anomaly detection** and **fault classification** using a highly imbalanced dataset, where defective chips (failures) are significantly underrepresented. We address this imbalance through data sampling techniques and evaluate various classification models to build a robust fault detection system.

---

## 🎯 Project Objective

The primary goal is to develop a machine learning pipeline that can **predict defective semiconductor chips** during the manufacturing process based on sensor readings. We aim to:

* Identify and engineer relevant features from over 590 sensor readings.
* Apply machine learning models for classification.
* Handle the **class imbalance problem** using over-sampling, under-sampling, and ensemble methods.
* Evaluate and compare the performance of models using appropriate metrics for imbalanced classification.

---

## 🧪 Dataset Description

* **Dataset Name:** SECOM (Semiconductor Manufacturing)
* **Source:** UCI Machine Learning Repository
* **Observations:** 1567 samples
* **Features:** 590 numeric sensor readings for each manufacturing step
* **Labels:**

  * `1`: Defective chip (Fail case) – 104 samples
  * `-1`: Non-defective chip (Pass case) – 1463 samples
* **Imbalance Ratio:** 1:14 (fail to pass)

---

## ⚙️ Methodology

To build an effective detection model for defective semiconductors, the following techniques were explored:

### 1. **Preprocessing**

* Handled missing values
* Standardized features
* Performed exploratory data analysis (EDA) to identify key sensor signals

### 2. **Feature Engineering**

* Applied dimensionality reduction techniques (e.g., PCA)
* Selected the most informative sensors contributing to the fault patterns

### 3. **Addressing Class Imbalance**

* **Over-Sampling:** SMOTE (Synthetic Minority Over-sampling Technique)
* **Under-Sampling:** Random under-sampling
* **Ensemble Techniques:** Balanced Random Forests and XGBoost with class weights

### 4. **Model Evaluation**

Tested the performance of several models including:

* Logistic Regression
* Random Forest
* XGBoost
* SVM
* KNN
* Neural Networks

Metrics used for evaluation:

* Accuracy (with caution due to imbalance)
* Precision, Recall, and F1-score
* ROC-AUC

---

## 🧐 Key Takeaways

* Traditional accuracy is not reliable for highly imbalanced datasets like SECOM. Metrics like **Recall** and **F1-score** were better indicators of performance.
* SMOTE combined with XGBoost showed **promising results** in identifying fail cases.
* Feature selection helped in reducing noise from irrelevant sensors and boosted model performance.

---

## 📚 Future Work

* Explore **unsupervised anomaly detection** approaches such as Isolation Forests and Autoencoders.
* Apply **temporal analysis** if sensor readings are available over time.
* Deploy the model into a real-time pipeline using stream-processing tools.

---

## 🔗 References

* SECOM Dataset: [UCI Repository](https://archive.ics.uci.edu/ml/datasets/secom)
* Research on fault detection in semiconductor manufacturing
* SMOTE for imbalanced classification: Chawla et al. (2002)

---

## ✅ Status

✅ Initial testing complete with multiple models
🚧 Deployment and further optimization in progress
