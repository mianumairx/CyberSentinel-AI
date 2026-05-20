# CyberSentinel-AI

CyberSentinel-AI is a modern Web Application Firewall (WAF) and Intrusion Detection System (IDS) platform designed for cybersecurity learning, SOC simulation, threat detection, and defensive security research.

## Features

- Real-Time Threat Detection
- AI-Based Anomaly Detection
- SOC Security Dashboard
- IP Reputation & Risk Scoring
- Live Attack Simulation
- JWT Authentication
- Secure File Validation
- Structured Security Logging

## Tech Stack

### Backend
- FastAPI
- Python 3.11
- MongoDB
- scikit-learn
- JWT Authentication

### Frontend
- React
- TailwindCSS
- Recharts

## Installation

### Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/CyberSentinel-AI.git
cd CyberSentinel-AI
```

### Backend Setup

```bash
cd backend

python -m venv venv

source venv/bin/activate

pip install -r ../requirements.txt

uvicorn server:app --host 0.0.0.0 --port 8000 --reload
```

### Frontend Setup

```bash
cd frontend

npm install --legacy-peer-deps

npm start
```

## Future Improvements

- SIEM integrations
- Threat intelligence feeds
- Cloud deployment support
- Real-time monitoring

## Author

Muhammad Umair Shahid

Cybersecurity Researcher | Security Automation Enthusiast | DevSecOps Learner
