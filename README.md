🌱 ECOTRACK – Smart Waste Monitoring and Collection

📌 Complete Project Overview

EcoTrack is a Smart Waste Management System that integrates IoT, Machine Learning, and real-time monitoring to improve urban waste collection efficiency.

The complete system includes:

🗑️ Smart bins with Ultrasonic, Moisture, Gas, and Rain sensors

🔔 Buzzer-based on-site alert system

📱 Mobile application (MIT App Inventor) for authorities

🔵 Bluetooth communication (HC-05 module)

🧠 ARIMA-based Machine Learning prediction model

🌐 FastAPI backend

📊 Streamlit dashboard for visualization

The system enables real-time bin monitoring and predictive waste collection planning to reduce overflow, fuel wastage, and operational inefficiencies.


📂 About This Repository

⚠️ This repository contains only:

Machine Learning (ARIMA model)

FastAPI backend

Streamlit dashboard

Hardware implementation(Arduino and sensors) and mobile application are developed separately as part of the complete EcoTrack system.

🚀 Complete Project Features

🗑️ IoT & Hardware Features

Real-time bin fill detection

Wet/Dry waste monitoring

Harmful gas detection

Rainwater detection

On-site buzzer alerts

📱 Mobile Application Features

Bluetooth-based real-time monitoring

Instant alert notifications

User-friendly interface for authorities

🧠 Machine Learning Features

ARIMA-based time series forecasting

Bin fill duration prediction

Trend analysis & visualization

Proactive waste collection planning

🛠️ Technologies Used

Hardware:

Arduino

Ultrasonic Sensor

Gas Sensor

Moisture Sensor

Rain Sensor

HC-05 Bluetooth

Software:

Python

FastAPI

Streamlit

Pandas

Statsmodels

pmdarima

Scikit-learn

⚙️ Setup Instructions

1️⃣ Create Virtual Environment (One-Time Setup)
python -m venv venv

2️⃣ Activate Virtual Environment

Windows – Command Prompt

.\venv\Scripts\activate.bat


VS Code – PowerShell

.\venv\Scripts\Activate.ps1

3️⃣ Install Required Libraries
pip install fastapi uvicorn streamlit pandas statsmodels matplotlib scikit-learn
pip install pmdarima

Required Versions

NumPy → 1.26.0

pmdarima → 2.0.4 (for Python 3.12)

▶️ Running the Application
Step 1: Run FastAPI Backend
uvicorn main_api:app --reload


OR

python -m uvicorn main_api:app --reload

Step 2: Run Streamlit Interface

(Open a new terminal → activate venv → then run:)

streamlit run app_streamlit.py


⚠️ Important:

FastAPI must be running in one terminal

Streamlit must run in another terminal

Virtual environment must be activated in both

📝 Notes:

Closing terminal deactivates the virtual environment

Libraries remain installed inside venv

Reactivate venv whenever reopening the project


👥 Project Team – EcoTrack

Sneha M D

Harshitha R Gowda

Prajwal B S

Shashank Harihar

Bachelor of Engineering
Artificial Intelligence & Machine Learning
SJB Institute of Technology
Visvesvaraya Technological University
