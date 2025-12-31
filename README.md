# 🛑 APEX Plate Detect  
### AI-Powered Number Plate Recognition System

APEX Plate Detect is a **deep learning–based number plate detection and classification system** developed for vehicle monitoring within **NIBM premises**.

The system identifies whether a vehicle belongs to **NIBM** or **Non-NIBM** using number plate images and provides real-time predictions through a FastAPI backend and web interface.

📘 Developed as part of **Deep Learning Course Work 2 – NIBM**

---

## 🚀 Project Overview

This project is a **complete end-to-end AI solution**, covering:

- Data preprocessing
- Model training
- Model deployment
- API-based inference
- Logging & reporting

The trained model is included in this repository for **academic evaluation and testing purposes**.

---

## 🧠 Core Features

- 🔍 Number plate classification (NIBM / Non-NIBM)
- ⚡ Real-time inference using FastAPI
- 🖥️ Simple web-based interface for predictions
- 🗂️ SQLite database for prediction logs
- 📊 Excel/CSV export for analysis
- 🔧 End-to-end AI pipeline (Data → Model → API → Output)

## 📂 Project Structure

APEX-Plate-Detect/
│
├── model/
│ ├── APEXAI.pth # Trained ResNet18 model (~47 MB)
│ └── classes.txt # Class labels
│
├── notebooks/
│ ├── finaltest7.ipynb # Model training notebook
│ └── log_test.ipynb # Log & evaluation notebook
│
├── api/
│ └── numberplate_api.py # FastAPI backend
│
├── requirements.txt
├── README.md
└── .gitignore


---

## 📊 Dataset

### Data Sources
- Public **Sri Lankan Number Plate Dataset (Kaggle)**
- Custom dataset collected inside **NIBM premises**

### Labeling Tool
- Label Studio

### Preprocessing Steps
- Resize images to **224 × 224**
- ImageNet normalization
- Data augmentation:
  - Horizontal flip
  - Rotation
  - Brightness adjustment
  - Noise injection

---

## 🧪 Model Training

- **Architecture**: ResNet18 (Transfer Learning)
- **Backbone**: Frozen
- **Classifier**: Custom Fully Connected Layer
- **Loss Function**: CrossEntropyLoss (with class weights)
- **Optimizer**: Adam (learning rate = 0.0005)

### Regularization & Optimization
- WeightedRandomSampler
- Dropout (0.5)
- Early stopping (patience = 20)
- Learning rate scheduler (ReduceLROnPlateau)

### 📈 Performance
- **Final Accuracy**: 92%
- **Evaluation Metrics**:
  - Accuracy
  - Precision
  - Recall
  - F1-Score
  - Confusion Matrix

---

## ⚙️ API Endpoints (FastAPI)

### `/predict`
**Input**: Image file  
**Output**:
```json
{
  "class": "NIBM",
  "confidence": 0.92,
  "inference_time": "0.03s"
}



