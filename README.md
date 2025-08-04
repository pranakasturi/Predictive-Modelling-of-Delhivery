# 🏍️ Delhivery ETA Prediction API (CatBoost + FastAPI + Docker)

This project predicts **Estimated Time of Arrival (ETA)** for logistics delivery using a **CatBoost model**, with a RESTful API built in **FastAPI**, containerized using **Docker**, and designed for scalable deployment and monitoring.

---

## 📌 Features

- ✅ ETA prediction using a trained CatBoost pipeline
- ⚡ FastAPI-powered REST API with endpoints:
  - `POST /predict` for prediction
  - `GET /health` for status check
- 🐳 Docker support for seamless containerized deployment
- 🧪 Postman testing support with sample requests
- 🔍 Prometheus & Grafana integration for monitoring
- 🚀 Deployment on platform **Render**

---

## 🧠 1. Model Finalization & Serialization

Train and serialize the CatBoost pipeline with preprocessing:

```python
import pickle

with open('model/catboost_pipeline_v1.pkl', 'wb') as f:
    pickle.dump(full_pipeline, f)
```

📁 Ensure the model is saved to a `model/` directory **outside** the `app/` folder for Docker compatibility.

---

## ⚙️ 2. API Development (FastAPI)

### 🔌 Endpoints:

- `POST /predict` → Accepts input features and returns ETA prediction.
- `GET /health` → Checks API and model status.

---

## 🐳 3. Containerization with Docker

### 🔧 Build Docker Image:

```bash
docker build -t delhivery-api .
```

### ▶️ Run Docker Container:

```bash
docker run -p 8000:8000 delhivery-api
```

Access the API at: [http://localhost:8000/docs](http://localhost:8000/docs)

---

## ✅ 4. Testing

### ✔️ Unit Test (Example on 'Postman'):

- Ensure `/health` returns `200 OK`
- Ensure `/predict` returns valid prediction with proper input

### 📩 Postman Sample Payload

```json
{
  "source_name": "Chennai",
  "destination_name": "Bangalore",
  "route_type": "standard",
  "start_scan_to_end_scan": 15.2,
  "cutoff_factor": 1.1,
  "actual_distance_to_destination": 250.0,
  "osrm_distance": 260.5,
  "segment_actual_time": 45.0,
  "segment_osrm_distance": 50.2,
  "segment_factor": 1.05
}
```

Import the Postman collection provided in the repo to test endpoints.

---

## 📈 5. Monitoring & Logging

### 🔍 Prometheus (metrics collection)

- Default port: `http://localhost:9090`

### 📊 Grafana (dashboard visualization)

- Access: `http://localhost:3000`
- Default credentials: `admin / admin`

---

## 🚀 6. Deployment (Render)

1. Push your code to GitHub
2. Connect your GitHub repo on [https://render.com](https://render.com)
3. Choose **Docker** service
4. Set build command: `docker build -t delhivery-api .`
5. Set start command: `uvicorn app.main:app --host 0.0.0.0 --port 8000`

---

## 🗃️ Project Structure

```
├── app/
│   ├── main.py                 # FastAPI app
│   ├── catboost_model.py       # Model training and saving
│   ├── preprocessing.py        # Feature engineering
├── model/
│   └── catboost_pipeline_v1.pkl
├── data/
│   └── delhivery.csv
├── Dockerfile
├── requirements.txt
├── README.md
```

---

## 👩‍💻 Contributing

Pull requests and feature suggestions are welcome. Please open an issue first to discuss changes.

---

