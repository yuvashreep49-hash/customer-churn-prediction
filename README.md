Customer Churn Prediction System

Project Overview :

The Customer Churn Prediction System is a full-stack web application developed to predict whether a customer is likely to continue using a service or leave it. The application analyses customer details such as tenure, monthly charges, and contract type to predict customer churn and display the corresponding risk percentage.

Key Features :

Customer Details: Displays customer information.
Churn Prediction: Predicts whether a customer is likely to stay or leave.
Risk Percentage: Shows the estimated churn risk.
Prediction History: Stores and displays previous prediction records.
Database Integration: Retrieves and stores customer data using PostgreSQL.

How It Works

1. Customer details are provided through the frontend.
2. The information is sent to the FastAPI backend.
3. The backend processes the customer details and generates a prediction.
4. The prediction result and risk percentage are displayed.
5. Customer records and prediction history are stored in PostgreSQL.

Technology Used : 

Frontend - React, TypeScript, HTML, CSS
Backend	 - Python, FastAPI
Database - PostgreSQL
Database Integration - SQLAlchemy
Machine Learning - Scikit-learn
Data Processing - Pandas, NumPy

Work Done Behind the Project : 

Explored and analysed a customer churn dataset.
Performed data preprocessing and feature selection.
Developed a Random Forest classification model.
Built REST API endpoints using FastAPI.
Integrated PostgreSQL for storing customer records.
Developed a frontend for customer details and prediction results.
Connected the frontend and backend to build a working full-stack application.
  
Project Outcome :

Developed a full-stack customer churn prediction application that combines machine learning, API development, database integration, and frontend development to generate customer churn predictions and maintain prediction history.

Live Demo : http://localhost:5174/
