# Z.A.C.K. — Edge AI & Embedded Systems Project (Showcase)

**Status:** Dean-Recognized Edge AI & Embedded Systems Project · Nahda University Certificate of Appreciation (2026)

---

## Overview
An offline Edge AI and embedded systems prototype combining real-time computer vision, asynchronous telemetry pipelines, local LLM reasoning agents, 3D web visualization, and microcontroller firmware—validated via Software-in-the-Loop (SITL) simulation.

## System Architecture

```mermaid
flowchart LR
    CAM["Camera Stream (30 FPS Prototype)"] --> CV["OpenCV + YOLOv8 + OpenVINO + Kalman Filter"]
    CV --> ZMQ["Python asyncio + ZeroMQ Telemetry Bus"]
    ZMQ --> AI["Local AI Agent (LangGraph + Ollama + ChromaDB)"]
    ZMQ --> WEB["Three.js Real-Time 3D Web HUD"]
    ZMQ --> HW["ESP32 / Arduino (C++ / FreeRTOS / UART)"]
```

## Verified Prototype Indicators
- **Real-Time Processing:** **30 FPS** reported during prototype camera streaming.
- **Simulation & Testing:** **1,712+ logged events** during Software-in-the-Loop (SITL) simulation and `pytest` integration runs.
- **Recognition:** Recognized by the Dean of the Faculty of Computer Science, Nahda University (2026).

## Visual Preview
![Z.A.C.K. Telemetry HUD](docs/images/hud_screenshot_final.png)

## Tech Stack
`Python` · `Flask` · `asyncio` · `ZeroMQ` · `OpenCV` · `YOLOv8` · `PyTorch` · `OpenVINO` · `Kalman Filtering` · `LangGraph` · `LangChain` · `Ollama` · `ChromaDB` · `Three.js` · `C++` · `ESP32` · `FreeRTOS` · `UART` · `pytest`
