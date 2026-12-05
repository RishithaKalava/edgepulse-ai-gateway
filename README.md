### ⚡ Featured Project: [EdgePulse OS — Containerized AI-Edge Gateway](https://github.com/RishithaKalava/edgepulse-ai-gateway)

> **Real-time IoT telemetry processing & edge anomaly detection platform containerized with Docker.**

- **Edge-First Architecture:** Simulates multi-sensor (`sensor_01`, `sensor_02`, `sensor_03`) temperature and humidity streams processed locally on a containerized Flask Edge Gateway (`edge-gateway:5000`) with sub-5ms inference latency.
- **Dual-Mode Edge AI Engine:** Switches dynamically between **Deterministic Rule Thresholding (`≥ 35.0°C`)** and a **Hybrid AI Engine** combining threshold checks with rolling **Z-Score drift detection** and **Heat Index** aggregation.
- **Interactive Supervisory Dashboard:** Live animated 3-layer data pipeline, real-time Chart.js streaming, interactive fault injection (thermal spikes & gradual drift), Offline-First vs. Hybrid Cloud bandwidth savings tracker, and one-click `.csv` telemetry export.
- **Tech Stack:** `Python 3.11` · `Flask` · `Docker & Docker Compose` · `JavaScript (ES6+)` · `Chart.js` · `Tailwind CSS`

🔗 **[Live Demo](https://rishithakalava.github.io/edgepulse-ai-gateway/)** · 📂 **[Source Code](https://github.com/RishithaKalava/edgepulse-ai-gateway)**
