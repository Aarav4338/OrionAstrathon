# Astra-Aurora
# 🌌 Astra-Aurora

**Next-Gen Space Weather & Aurora Targeting Engine** *A real-time 3D telemetry, predictive physics, and localized tracking dashboard for astrophotographers.*

[![Live Demo](https://img.shields.io/badge/Live_Demo-Online-success?style=for-the-badge)](https://uroraforcasting.netlify.app)
[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

---

## 🌍 Live Application
**Access the live command center here:** [https://auroraforcasting.netlify.app](https://auroraforcasting.netlify.app)

---

## 🚀 The Problem
Aurora hunters and astrophotographers often rely on delayed, generic data (like the planetary Kp index). This leads to missed substorms, driving hours into the dark only to be ruined by local light pollution, or fumbling with camera settings while the aurora fades. 

## 💡 Our Solution
Astra-Aurora is a physics-driven, event-based tracking system. By monitoring live Interplanetary Magnetic Field telemetry and scraping localized meteorological/light pollution data, we predict magnetic substorm strikes *before* they hit the atmosphere and fire asynchronous alerts to users when their local skies are optimal.

---

## 🔥 Core Features

* **Live 3D Visualization:** A WebGL interactive globe (`react-globe.gl`) mapping real-time NOAA probability data into a dynamic 3D hexagonal heatmap.
* **Predictive Substorm Detection:** We monitor the $B_z$ component of the solar wind in real-time. By calculating $dB_z/dt$, the system detects sharp negative deflections ($< -10$ nT) to predict magnetic reconnection events, flashing imminent warnings on the UI.
* **The Visibility Engine:** High probability means nothing under city lights. Our backend scrapes live **Bortle Scale** (light pollution) data for the user's exact coordinates and uses **PyEphem** for celestial mechanics (moon phase/altitude) to calculate a true `0-100` Visibility Score.
* **Smart Photography Advisor:** An auto-pilot UI that calculates exact DSLR settings (ISO, Shutter Speed, Aperture) dynamically based on live magnetic intensity.
* **Asynchronous Alert Pipeline:** Users set a minimum visibility threshold. A non-blocking `asyncio` background worker constantly evaluates their local conditions and fires an SMTP email alert the precise second the sky is ready.

---

## 🏗️ Architecture & Tech Stack

**Data Flow:** `[Data Sources]` ➡️ `[Cloud Backend]` ➡️ `[Edge Frontend]`

### 1. Frontend (The Client)
* **Framework:** React.js + Vite
* **3D Engine:** `react-globe.gl` (Three.js/WebGL)
* **Hosting:** Netlify Edge Network

### 2. Backend (The Brain)
* **Server:** Python, FastAPI, Uvicorn
* **Database:** SQLite3
* **Data Processing:** `pydantic`, `requests`, `beautifulsoup4`, `ephem`
* **Hosting:** Dockerized container running on Hugging Face Spaces

### 3. Production Security & Fail-Safes
* **Satellite Redundancy:** Automatic fallback to secondary satellite streams (like ACE) if the primary DSCOVR feed drops.
* **Async Error Boundaries:** The email worker is wrapped in strict `try/except/finally` blocks to prevent database locks during scrape timeouts.
* **Secure Environment Injection:** All SMTP and API keys are injected at runtime; no hardcoded secrets.

---

## ⚙️ Local Installation & Setup

If you want to run Astra-Aurora locally, follow these steps:

### Prerequisites
* Node.js (v16+)
* Python (3.9+)

### 1. Backend Setup
```bash
# Navigate to the backend directory
cd backend

# Install dependencies
pip install -r requirements.txt

# Start the FastAPI server
uvicorn main:app --reload
