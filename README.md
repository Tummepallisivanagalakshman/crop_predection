# 🌾 Crop Production Statistics India - Yield Predictor

![Crop Prediction Banner](https://img.shields.io/badge/Machine%20Learning-Random%20Forest-10b981?style=for-the-badge)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge)
![React](https://img.shields.io/badge/Frontend-React%20Vite-61DAFB?style=for-the-badge)

A highly optimized, full-stack Machine Learning web application designed to predict agricultural crop yields across India based on historical data. 

## 🌟 The "Wow" Factor
This project goes beyond a simple machine learning model. It is a fully realized **Smart Dashboard**:
* **Intelligent Dropdowns:** Location dropdowns are contextually aware. Selecting a State dynamically updates the available Districts, preventing impossible combinations.
* **Historical Context Engine:** Raw numbers don't provide value. The backend dynamically calculates the absolute historical average for every crop. When a prediction is made, the UI generates a dynamic colored badge indicating the exact percentage the prediction is above or below the national average.
* **Optimized Model Footprint:** The underlying Random Forest Regressor was manually optimized (`max_depth=20`) to compress the model file size from an unmanageable 3.8GB down to just ~300MB, maintaining a spectacular **97.5% Accuracy**.

---

## 🛠️ Tech Stack
* **AI / ML**: Scikit-Learn (`RandomForestRegressor`, `KNNImputer`, `TargetEncoder`, `StandardScaler`), Pandas.
* **Backend**: FastAPI (Python), Uvicorn.
* **Frontend**: React.js (Vite), Vanilla CSS (Glassmorphism Dark Theme).

---

## 🚀 How to Run Locally

### 1. Prerequisites
Ensure you have Python 3.10+ and Node.js installed on your machine.

### 2. Backend Setup
Navigate to the application folder and install the dependencies:
```bash
cd Crop-Production-Statistics---India
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

### 3. The Dataset
Download the [Crop Production in India](https://www.kaggle.com/datasets/sadia159/crop-production-in-india/data) dataset from Kaggle.
Rename the dataset to `APY.csv` and place it in the `Crop-Production-Statistics---India` directory.

### 4. Train the Model (Optional)
If you need to generate the `.pkl` model file:
```bash
python train_model.py
```

### 5. Start the Application
Run the FastAPI server (which also serves the React frontend statically):
```bash
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```
Visit `http://127.0.0.1:8000` in your browser to access the Smart Dashboard!

---

## 🧠 Machine Learning Pipeline Breakdown
The prediction engine relies on an automated scikit-learn Pipeline:
1. **Cleaning**: Missing data is imputed via **K-Nearest Neighbors**.
2. **Encoding**: Categorical text data (States, Crops) are encoded mathematically using **Target Encoding**.
3. **Scaling**: Large numerical values (Area, Production) are normalized via a **Standard Scaler**.
4. **Prediction**: The data is fed into an ensemble of 100 Decision Trees via the **Random Forest Regressor** to determine the final `Tonnes / Hectare` yield.
