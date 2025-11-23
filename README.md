# KV7006 – Machine Learning (2024–25)  
### Deep Learning Model Design, Development, Analysis and Performance Evaluation

This repository summarises my work for the **KV7006 Machine Learning** module at Northumbria University. The assessment required the design, development, training, evaluation, and critical analysis of a **deep learning model** applied to one of three medical datasets (malaria cell images, ECG heartbeat classification, or breast cancer images).  
The project was implemented entirely within a **single Jupyter Notebook** integrating code, results, visualisations, and a 1600–2000 word technical report.  
(Ref: Assessment Brief) :contentReference[oaicite:1]{index=1}

---

# 📘 **Project Overview**

Deep learning plays a crucial role in medical decision support, disease detection, and clinical diagnosis.  
For this assignment, I selected **one of the health-related datasets** provided on the module Blackboard site and built a complete deep learning pipeline that includes:

- Exploratory Data Analysis (EDA)  
- Data preprocessing  
- Model design (from scratch or fine-tuned pre-trained model)  
- Training and hyperparameter tuning  
- Quantitative and visual evaluation  
- Benchmark comparisons  
- Critical reflection and discussion  

The project demonstrates both practical implementation skills and theoretical understanding of deep learning concepts.

---

# 📂 **Dataset Options (one selected)**

The assignment provides three medical datasets. One dataset is selected for full analysis:

1. **Malaria Cell Images** – binary classification  
2. **ECG Heartbeat Classification** – multi-class classification  
3. **Breast Cancer Image Classification** – binary classification  

The chosen dataset is analysed through EDA, modelling, training, and final evaluation.

---

# 🧪 **1. Exploratory Data Analysis & Preprocessing (20 marks)**

The notebook begins with EDA to understand dataset characteristics:

- Class distribution & imbalance  
- Example images / signals  
- Dimensions, shapes, metadata  
- Health relevance & problem definition  
- Binary or multi-class classification task  

**Preprocessing steps include:**

- Normalisation  
- Train/validation/test split  
- Image resizing or signal filtering  
- Data augmentation (rotation, flips, zoom, etc.)  
- Handling class imbalance (oversampling, undersampling, weighting)

This section establishes a robust foundation for the model.

---

# 🧠 **2. Model Design, Training & Fine-Tuning (35 marks)**

A deep learning model is constructed using one of two approaches:

### ✔ **Option A: Build model from scratch**  
(e.g., CNN with convolutional, pooling, dropout, dense layers)

### ✔ **Option B: Fine-tune a pre-trained model**
Examples:
- VGG16  
- ResNet50  
- MobileNetV2  
- EfficientNet  

**Model design decisions are justified**, covering:  
- Architecture choice  
- Activation functions  
- Loss function  
- Optimiser  
- Regularisation  
- Hyperparameters (learning rate, batch size, epochs)  

**Training process includes:**
- Training vs validation curves  
- Callbacks (early stopping, model checkpointing)  
- Hyperparameter tuning  
- Overfitting analysis  

---

# 📊 **3. Evaluation & Benchmark Comparison (25 marks)**

Model performance is evaluated using:

- Accuracy  
- Precision  
- Recall  
- F1-score  
- ROC curve  
- AUC  
- Confusion matrix  

The results are compared against:

- Classical ML baselines (SVM, RF, KNN)  
- Alternative deep learning architectures  
- Reported benchmarks in literature  

This demonstrates critical understanding of the model’s strengths and limitations.

---

# 📝 **4. Presentation & Critical Reflection (20 marks)**

The notebook includes:

### ✔ Visualisations  
- Training/validation curves  
- ROC curves  
- Sample predictions  
- Misclassified samples  
- Confusion matrices  

### ✔ Critical Reflection  
- What worked well in the model  
- Identified limitations  
- Data issues (e.g., imbalance, noise)  
- Potential improvements (architecture changes, more data, augmentation)  
- Ethical considerations in medical AI:  
  - fairness  
  - bias  
  - explainability  

### ✔ Clarity & Documentation  
- Every code block is explained with Markdown  
- Technical decisions are justified  
- Results are interpreted logically  

---

# 🖥️ **Technologies Used**

- Python  
- TensorFlow / Keras or PyTorch  
- NumPy, Pandas  
- Matplotlib, Seaborn  
- Scikit-Learn  
- Jupyter Notebook  

---



