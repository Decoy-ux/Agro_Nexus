# 🌾 Agro_Nexus – AI Smart Agriculture Ecosystem

Agro_Nexus is an AI + IoT + Computer Vision powered smart agriculture platform that helps farmers make real-time decisions, predict yield, detect plant diseases, and sell produce through a transparent digital marketplace.

A core innovation, **Krishi Bajar**, transforms agriculture into a data-driven marketplace where farmers directly connect with buyers without needing marketing, SEO, or technical skills.

---

## 🚀 Features

### 📊 Smart Farm Dashboard
- Live IoT sensor monitoring (moisture, temperature, humidity, pH)
- AI crop recommendation system
- Yield prediction calculator
- Farm health insights

### 🤖 AI Chat Assistant
- Farming guidance in English & Nepali
- Real-time contextual answers

### 🌱 Plant Disease Detection
- Upload leaf images
- CNN-based AI prediction
- Instant disease + treatment output

### 🛒 Krishi Bajar (Marketplace)
- Feed-style produce listing system
- AI-generated quality score
- Sensor-backed farm verification
- Direct buyer access (hotels, retailers, consumers)

---

## 🧠 Tech Stack
- Frontend: HTML, CSS, JavaScript
- Backend: FastAPI
- AI/ML: TensorFlow / Keras CNN
- Visualization: Chart.js
- IoT: REST APIs
- Image Processing: OpenCV

---

## ⚙️ Architecture

IoT Sensors → FastAPI Backend → AI Processing → Dashboard  
Leaf Image → CNN Model → Disease Prediction  
Farm Data → Krishi Bajar → Buyer Marketplace Feed  

---

## 📦 Setup

```bash
git clone https://github.com/your-username/agro-nexus
cd agro-nexus
pip install -r requirements.txt
uvicorn main:app --reload
