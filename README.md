# 💍 ML-Powered Matrimony System

A full-stack matrimony matchmaking application that integrates a Node.js backend with a Python-based machine learning model to recommend compatible profiles based on user preferences and attributes.

This project focuses on combining web development fundamentals with applied machine learning for real-world recommendation scenarios.

---

## 📌 Project Overview

The ML-Powered Matrimony System simulates a modern matrimony platform where user data is stored in a database and processed using a trained machine learning model to predict compatibility between profiles.

The application demonstrates how backend services, databases, and ML models can work together in a production-style workflow.

---

## 🚀 Key Features

- User profile data storage using MongoDB
- Matchmaking and compatibility prediction using ML
- RESTful backend built with Node.js and Express
- Python-based model training and evaluation
- Dataset seeding and testing scripts
- Modular and extensible architecture

---

## 🛠️ Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB
- JavaScript

### Machine Learning
- Python
- Scikit-learn (model training & prediction)
- Pickle (model persistence)

### Utilities
- dotenv for environment variables
- Automated test scripts (Python & JavaScript)

---

## 📂 Project Structure

Matrimony-master
│
├── backend/
│ ├── server.js # Express server
│ ├── seedData.js # Database seeding
│ ├── matchmaking_model.py # ML training logic
│ ├── matrimony_match_predictor.pkl # Trained ML model
│ ├── requirements.txt # Python dependencies
│ ├── package.json # Node dependencies
│ └── test_* # Test & validation scripts
│
├── README.md
└── .env # Environment variables

## ▶️ Getting Started

### Prerequisites
- Node.js
- Python 3.x
- MongoDB (local or cloud)

### Setup Backend

1. Install Node dependencies
   ```bash
   cd backend
   npm install
Configure environment variables in .env

Start the server

node server.js
Setup Machine Learning Environment
Install Python dependencies
pip install -r requirements.txt
(Optional) Retrain the model

python matchmaking_model.py
🎯 Learning Outcomes
Building REST APIs using Node.js and Express
Integrating MongoDB with backend services
Applying machine learning to recommendation systems
Handling trained ML models in production workflows
Managing multi-language (JS + Python) projects

👤 Author
Priyansh Patel
Developed as a learning-focused project to explore full-stack development and machine learning-based recommendation systems.

📄 License
This project is intended for educational and personal use.
