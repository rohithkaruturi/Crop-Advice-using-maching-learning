# 🌱 CropAdvice – Smart Crop Recommendation System

CropAdvice is a machine learning-based crop recommendation system that helps farmers identify suitable crops based on soil nutrients and environmental conditions. It analyzes agricultural parameters and recommends an appropriate crop to support better farming decisions.

🌐 **Live Demo:** https://cropadvice.vercel.app/

## 🚀 Features

- Crop recommendation based on soil and environmental conditions.
- Machine learning-based prediction using Random Forest.
- User-friendly interface for entering agricultural data.
- Weather information integration.
- Flask-based REST API for prediction.
- Responsive web interface.

## 🛠️ Tech Stack

**Machine Learning**
- Python
- Scikit-learn
- Pandas
- NumPy
- Random Forest Classifier

**Backend**
- Flask
- REST API

**Frontend**
- HTML
- CSS
- JavaScript

**Deployment**
- Vercel

## ⚙️ How It Works

1. Users enter agricultural parameters.
2. Input data is sent to the prediction API.
3. The trained machine learning model processes the input.
4. The model predicts a suitable crop.
5. The recommendation is displayed to the user.

## 📊 Input Parameters

- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- Temperature
- Humidity
- Soil pH
- Rainfall

## 💻 Installation and Setup

### Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
python app.py
```

Open your browser:

```text
http://127.0.0.1:5000
```

## 🎯 Objective

The objective of CropAdvice is to leverage machine learning to assist farmers in selecting suitable crops based on soil and climatic conditions, helping them make informed agricultural decisions.

## 📌 Future Improvements

- Integration of real-time weather data.
- Improved prediction accuracy.
- Regional language support.
- Fertilizer recommendation system.
- Enhanced user experience.

## 📄 Disclaimer

Crop recommendations are predictive suggestions based on model inputs and training data. Actual crop suitability may vary depending on local soil conditions, agricultural practices, and other factors.
