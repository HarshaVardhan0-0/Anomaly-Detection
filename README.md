 <div align="center">

<table>
<tr>
<td width="240" align="center">
<img src="https://res.cloudinary.com/dfzdsdoa5/image/upload/v1792135101/network_p66mje.png" alt="NetSentinel logo" width="220">
</td>
<td>
<h1>NetSentinel</h1>
<h3>Network Anomaly Detection Using Machine Learning</h3>
<p><b>Upload data • Train six models • Compare results • Detect threats</b></p>
<p>An end-to-end ML platform with a Flask backend and an interactive SOC-style dashboard for classifying network traffic as normal or anomalous.</p>
</td>
</tr>
</table>

<br>

[![Live App](https://img.shields.io/badge/Live%20App-Online-brightgreen?style=for-the-badge)](https://network-anomaly-detection-using-ml-1.onrender.com/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Backend-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Render](https://img.shields.io/badge/Deployed%20on-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://render.com/)

<br>

**[🚀 Live Demo](https://network-anomaly-detection-using-ml-1.onrender.com/)** · **[📂 View Source](https://github.com/HarshaVardhan0-0/Anomaly-Detection)** · **[🐞 Report a Bug](https://github.com/HarshaVardhan0-0/Anomaly-Detection/issues)**

</div>

---

## 📑 Table of Contents

- [Live Demo](#-live-demo)
- [Overview](#-overview)
- [Features](#-features)
- [How It Works](#-how-it-works)
- [Tech Stack](#️-tech-stack)
- [Project Structure](#️-project-structure)
- [Getting Started](#️-getting-started)
- [Deployment on Render](#️-deployment-on-render)
- [Configuration](#️-configuration)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

---

## 🌐 Live Demo

🚀 **Live Application:** [NetSentinel](https://network-anomaly-detection-using-ml-1.onrender.com/)

📂 **GitHub Repository:** [HarshaVardhan0-0/Anomaly-Detection](https://github.com/HarshaVardhan0-0/Anomaly-Detection)

---

## 📌 Overview

Network intrusions and abnormal traffic are hard to spot by hand. **NetSentinel** demonstrates how machine learning can support network security analysis: users upload a dataset, the platform preprocesses it, trains and compares multiple classifiers, and performs predictions through a dark, SOC-themed web dashboard.

It combines a **Flask API** that runs the full ML pipeline with an **interactive frontend** featuring a circuit-grid backdrop, radar sweep, and live pipeline-rail visualization.

The project serves as a foundation for future cybersecurity and intelligent threat-detection applications.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📤 **Dataset Upload** | Upload custom network traffic datasets through the dashboard |
| 🧹 **Automated Preprocessing** | Data cleaning and preparation handled by the backend pipeline |
| 🤖 **Six-Model Training** | Train six machine learning classifiers in one run |
| 📊 **Model Comparison** | Compare model performance side by side |
| 🎯 **Prediction** | Classify new traffic records as normal or anomalous |
| 🖥️ **SOC-Style Dashboard** | Dark interface with circuit-grid backdrop, radar sweep, and pipeline rail |
| ☁️ **One-Click Deployment** | Render Blueprint deploys backend and frontend together |

---

## 🚀 How It Works

```mermaid
flowchart LR
    A[📤 Upload Dataset] --> B[🧹 Preprocessing]
    B --> C[🤖 Train 6 Models]
    C --> D[📊 Compare Results]
    D --> E[🎯 Predict Anomalies]
```

The dashboard's pipeline rail mirrors these stages so users can follow progress from dataset upload to anomaly prediction.

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | HTML5, CSS3, JavaScript |
| **Backend** | Python 3.12, Flask, Gunicorn |
| **Machine Learning** | Python ML stack, scikit-learn-style pipeline, six classifiers |
| **Hosting** | Render (Static Site + Web Service) |

---

## 🗂️ Project Structure

```text
Anomaly-Detection/
│
├── Backend/            # Flask API and ML pipeline
│   ├── app.py
│   └── requirements.txt
│
├── Frontend/           # Static dashboard (HTML/CSS/JS)
│   ├── index.html
│   └── dashboard.html
│
├── render.yaml         # Render Blueprint
├── start.bat           # Windows startup helper
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

- Python 3.12 (recommended)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/HarshaVardhan0-0/Anomaly-Detection.git

cd Anomaly-Detection
```

### 2. Run the backend

```bash
cd Backend

python -m venv venv
```

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the Flask application:

```bash
flask --app app run
```

The API starts at:

```text
http://127.0.0.1:5000
```

A health check is available at `/api/health`.

### 3. Run the frontend

Open a new terminal:

```bash
cd Frontend

python -m http.server 5500
```

Open:

```text
http://localhost:5500
```

Point the dashboard to your local backend URL if it isn't configured automatically.

> 💡 **Windows shortcut:** The `start.bat` script in the project root is provided to start the application locally.

---

## ☁️ Deployment on Render

**Live URL:** [NetSentinel](https://network-anomaly-detection-using-ml-1.onrender.com/)

The repository includes a `render.yaml` Blueprint that creates two services from one repository.

| Service | Type | Root Directory | Notes |
|---|---|---|---|
| `anomaly-detection-backend` | Web Service (Python) | `Backend` | Runs Gunicorn, health check at `/api/health` |
| `anomaly-detection-frontend` | Static Site | `Frontend` | Backend URL injected at build time |

### Deployment Steps

1. Push the repository to GitHub.
2. Open Render.
3. Select **New + → Blueprint**.
4. Connect the `HarshaVardhan0-0/Anomaly-Detection` repository.
5. Click **Apply**.
6. Render builds and deploys both services.

Backend start command:

```bash
gunicorn app:app --workers 1 --threads 4 --timeout 120 --bind 0.0.0.0:$PORT
```

---

## 🔧 Configuration

| Variable | Service | Purpose |
|---|---|---|
| `PYTHON_VERSION` | Backend | Python runtime version (`3.12.3`) |
| `SECRET_KEY` | Backend | Flask secret key (auto-generated on Render) |
| `CORS_ORIGINS` | Backend | Allowed origins (set to `*` by default; restrict in production) |
| `BACKEND_HOST` | Frontend | Backend URL injected during the frontend build |

---

## 🔮 Roadmap

- [ ] 📡 Real-time network traffic monitoring
- [ ] 🔔 Automated alerts for detected anomalies
- [ ] 💾 Model saving and reuse
- [ ] 📈 Enhanced model evaluation and visualization
- [ ] 🧠 Deep learning model integration
- [ ] 🔐 User authentication and prediction history

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Commit your changes:

   ```bash
   git commit -m "Add your feature"
   ```

4. Push to your branch:

   ```bash
   git push origin feature/your-feature
   ```

5. Open a Pull Request.

---

## 📄 License

No license has been added yet. Consider adding an appropriate open-source license, such as MIT, if you want others to reuse this project.

---

## 👨‍💻 Author

**Harsha Vardhan**

- GitHub: [@HarshaVardhan0-0](https://github.com/HarshaVardhan0-0)
- Repository: [NetSentinel – Anomaly Detection](https://github.com/HarshaVardhan0-0/Anomaly-Detection)
- LinkedIn: [Harsha Vardhan](https://www.linkedin.com/in/harshavardhan-namana-321i/)

---

<div align="center">

Built with Flask, Python, Machine Learning, and Render.

⭐ If you find this project useful, consider giving the repository a star!

</div>
