# Medical Recommendation System

A Flask-based web application that predicts a likely disease from user-reported
symptoms and returns a short description, precautions, medications, diet
suggestions, and recommended workouts for the predicted condition.

## Overview

The user selects/enters a set of symptoms on the web form. The trained
Support Vector Classifier (SVM) maps the symptom vector to one of **41
diseases**, and the app looks up supporting medical information (description,
precautions, medication, diet, workout) from CSV reference tables to present
a complete recommendation.

> **Disclaimer:** This project is built for academic/learning purposes only.
> It is **not** a certified medical diagnostic tool and should not be used as
> a substitute for professional medical advice.

## Features

- Symptom-based disease prediction using a pre-trained SVM model
- Disease description, precautions, medication, diet, and workout suggestions
- Simple multi-page Flask web app (Home, About, Blog, Contact, Developer)

## Tech Stack

- **Backend:** Python, Flask
- **ML:** scikit-learn (SVM classifier), NumPy, Pandas
- **Frontend:** HTML/CSS (Jinja2 templates)

## Project Structure

```
Medical Recommendation System/
├── main.py                 # Flask app and prediction logic
├── requirements.txt
├── models/
│   └── svc.pkl              # Pre-trained SVM classifier
├── Datasets/
│   ├── Training.csv         # Symptom-disease training data
│   ├── Symptom-severity.csv
│   ├── symtoms_df.csv
│   ├── description.csv
│   ├── precautions_df.csv
│   ├── medications.csv
│   ├── diets.csv
│   └── workout_df.csv
├── templates/                # HTML pages (index, about, blog, contact, developer)
└── static/                   # Static assets (images)
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Tasneem0331/medical-recommendation-system.git
cd medical-recommendation-system
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the app

```bash
python main.py
```

The app will start at `http://127.0.0.1:5000/`.

## How It Works

1. The user submits a comma-separated list of symptoms through the web form.
2. `main.py` converts the symptoms into a binary feature vector matching the
   132 symptoms used during training.
3. The pre-trained SVM model (`models/svc.pkl`) predicts the most likely
   disease from 41 possible classes.
4. The app looks up the predicted disease in the reference CSV files and
   renders the description, precautions, medications, diet, and workout
   recommendations back to the user.

## Dataset

The model was trained on a symptom–disease dataset covering 132 symptoms
and 41 diseases, with supporting reference tables for descriptions,
precautions, medications, diets, and workouts.

## Author

**Jahin Tasneem**
B.Sc. in Computer Science & Engineering, Rajshahi University of Engineering & Technology (RUET)
