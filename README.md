# Civic Tracker – MyVoice

**Civic Tracker – MyVoice** is a web-based civic issue reporting and tracking platform designed to bridge the gap between citizens and local administrators.

The application enables citizens to report everyday civic problems such as potholes, garbage accumulation, drainage issues, water supply disruptions, and streetlight failures. It provides a centralized platform for complaint management, status tracking, and administrative monitoring.

The project also explores Machine Learning techniques to estimate complaint priority based on textual descriptions and categories.

## Features

- **User Authentication:** User registration and login.
- **Civic Issue Reporting:** Submit complaints with descriptions, categories, locations, and supporting images.
- **Complaint Management:** Store and manage submitted civic complaints.
- **Admin Dashboard:** View complaint statistics and manage reported issues.
- **Complaint Status Tracking:** Monitor complaint progress through status updates.
- **Experimental ML Priority Prediction:** Estimate complaint priority using a trained machine learning model.

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, JavaScript, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas, Mongoose |
| Machine Learning | Python, Flask, Scikit-learn |
| Text Processing | TF-IDF Vectorization |
| ML Algorithm | Random Forest Regressor |

## Machine Learning Component

The project includes an experimental text-based complaint priority prediction system.

**Workflow:**
1. Generate a synthetic dataset containing civic complaints.
2. Convert complaint descriptions into numerical features using TF-IDF.
3. Train a Random Forest regression model.
4. Predict a complaint priority score between 1 and 10.
5. Map the predicted score to Low, Medium, High, or Critical priority.

### Model Evaluation

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 1.258 |
| Root Mean Squared Error (RMSE) | 1.494 |
| R² Score | 0.373 |

**Note:** The model was trained and evaluated using synthetically generated data. These results demonstrate experimental performance and do not establish real-world prediction accuracy. Backend integration is still being validated.

## Project Structure

```text
civic-tracker/
├── backend/
├── frontend/
├── model_training/
│   ├── app.py
│   ├── generate_dataset.py
│   ├── train_model.py
│   ├── civic_complaints_india.csv
│   ├── model.pkl
│   └── vectorizer.pkl
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- Python 3
- MongoDB Atlas account or local MongoDB instance
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/WinonaLobo/civic-tracker.git
cd civic-tracker
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory and configure the required environment variables, including your MongoDB connection string.

Start the backend:

```bash
npm run dev
```

Backend URL: `http://localhost:5000`

### 3. Frontend Setup

Open a separate terminal:

```bash
cd frontend
npm install
npm start
```

Frontend URL: `http://localhost:3000`

### 4. Machine Learning Setup

Open another terminal:

```bash
cd model_training
pip install flask numpy pandas scikit-learn
```

To regenerate the dataset and model artifacts:

```bash
python generate_dataset.py
python train_model.py
```

Start the Flask API:

```bash
python app.py
```

ML API URL: `http://localhost:5001`

The frontend, backend, and Flask service should be run in separate terminals.

## Future Enhancements

- Validate ML predictions using real-world civic complaint data.
- Complete and test backend integration with the ML service.
- Improve complaint search and filtering.
- Expand community participation features.
- Introduce additional analytics for administrators.

## Project Objective

Civic Tracker – MyVoice aims to improve civic issue reporting, encourage transparency in complaint management, and explore the use of machine learning to assist administrators in prioritizing public service issues.
