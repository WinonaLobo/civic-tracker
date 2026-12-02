# Civic Tracker – MyVoice

**Civic Tracker – MyVoice** is a web-based application designed to help citizens report, support, and track local civic issues. It provides a platform where users can raise concerns about problems such as potholes, garbage accumulation, water supply disruptions, and streetlight failures.

The application also includes a machine learning component that predicts the priority of complaints based on their descriptions and categories, helping administrators review and manage reported issues.

## Features

- **User Authentication:** User signup and login.
- **Report Civic Issues:** Submit complaints with descriptions, images, and location details.
- **Community Support:** Support complaints raised by other users.
- **Search and Filter:** Find complaints based on relevant criteria.
- **Admin Dashboard:** Manage complaints and monitor reported issues.
- **Complaint Tracking:** Track complaint status from submission to resolution.
- **ML-Based Priority Prediction:** Predict complaint priority using machine learning.

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, JavaScript, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Machine Learning | Python, Flask, Scikit-learn, TF-IDF, Random Forest |

## How It Works

```text
Citizen Reports an Issue
          ↓
Complaint Is Stored in MongoDB
          ↓
ML Model Predicts Complaint Priority
          ↓
Administrator Reviews the Complaint
          ↓
Complaint Status Is Updated
          ↓
Issue Is Tracked Until Resolution
```

## Getting Started

### Prerequisites

- Node.js and npm
- Python 3
- MongoDB Atlas account or a local MongoDB instance

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
cd civic-tracker
```

### 2. Set Up the Backend

```bash
cd backend
npm install
```

Create a `.env` file using `.env.example` as a template and configure your environment variables.

Start the backend:

```bash
npm run dev
```

### 3. Set Up the Frontend

Open a new terminal:

```bash
cd frontend
npm install
npm start
```

### 4. Set Up the Machine Learning Component

Open another terminal:

```bash
cd model_training
pip install -r requirements.txt
python app.py
```

Make sure MongoDB is configured and all required services are running before using the application.

## Project Goal

The goal of Civic Tracker – MyVoice is to make civic issue reporting more accessible, encourage community participation, and help administrators manage complaints more effectively through a centralized platform with machine learning-based priority prediction.