# SFA-Autonomous 🤖🥊

An external, purely vision-based reinforcement learning agent for testing MDP combat environments. Built strictly for educational and AI research purposes.

[![GitHub License](https://img.shields.io/github/license/ayushbharti-git/SFA-Autonomous?style=flat-square&color=blue)](LICENSE)
[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue?style=flat-square&logo=python)](https://www.python.org/)
[![C++](https://img.shields.io/badge/c++-17-red?style=flat-square&logo=c%2B%2B)](https://isocpp.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?style=flat-square&logo=fastapi)](https://fastapi.tiangolo.com/)

A high-performance, production-grade autonomous combat engine designed for **Shadow Fight Arena**. The system integrates real-time Computer Vision, Reinforcement Learning, and low-level Windows input automation to orchestrate intelligent, adaptive, and human-like combat gameplay.

---

## 🌟 Core Technology Stack & Pillars

The engine's reactivity and intelligence are driven by three integrated subsystems:

### 1. Visual Perception (OpenCV & YOLOv8)
* **Object Detection:** A custom-trained **YOLOv8** model processes high-speed screen captures to detect and locate the player and enemy fighters, outputting precise bounding boxes and relative spatial coordinates.
* **HUD Parsing & State Extraction:** Custom **OpenCV** masking operations parse the screen's Head-Up Display (HUD) in real time. Using HSV thresholding, it computes the health percentages of both fighters and estimates shadow energy meters.
* **Telemetry Pipeline:** Integrates a multi-threaded frame capture wrapper (`mss`) running asynchronously to feed the perception pipeline without blocking the main combat execution loop.

### 2. Decision Making (Reinforcement Learning & Strategy Memory)
* **Gymnasium Environment:** A custom-designed `AutonomousFighterEnv` models combat as a Markov Decision Process (MDP) with a 10-dimensional continuous observation space and a discrete action space mapping to combat moves.
* **PPO Training:** Employs **Stable-Baselines3** to train Proximal Policy Optimization (PPO) policies. Reward shaping is designed around aggression, damage ratios, combo streaks, and pressure metrics.
* **Adaptive Combo Learner:** A strategy memory system (`strategy_memory.py`) dynamically analyzes match results, tracks opponent styles (e.g., zoning, rushdown, aerial), and selects optimal combo sequences to punish opponent patterns in real time.

### 3. Input Injection (C++ SendInput DLL)
* **High Performance:** Standard Python keyboard simulation libraries suffer from high latency and predictability. This project uses a custom C++ DLL compiled with the Windows `SendInput` API for low-latency input execution.
* **Anti-Detection Mechanics:** The Python ctypes wrapper (`InputExecutor`) injects microsecond-level randomized delays and jitter (human-like tap timings) to mimic human reactions and avoid anti-cheat pattern detection.

---

## 📂 Core Architecture

The workspace is organized into modular components that separate concerns across the perception-action loop:

```text
AutonomousFighter/
├── api/                    # FastAPI WebSocket server for real-time telemetry streaming
│   ├── server.py           # Core FastAPI server setting up endpoints and WebSocket handlers
│   ├── run.py              # Server execution entry point
│   └── schemas.py          # Pydantic data schemas for telemetry data
├── brain/                  # Reinforcement learning, policy wrappers, and strategy memory
│   ├── env.py              # Gymnasium environment implementation for offline/simulation tasks
│   ├── live_env.py         # Gymnasium environment binding to live gameplay telemetry
│   ├── reward.py           # Reward shaping logic (damage ratio, combos, pressure metrics)
│   ├── policy_runtime.py   # Runs the trained model inference in the live loop
│   ├── strategy_memory.py  # Adaptive combo learning and style recognition
│   ├── train_ppo.py        # Policy training orchestrator script
│   ├── evaluate.py         # Policy evaluation and analytics utility
│   ├── models/             # Directory for trained PPO models (.zip format)
│   └── learning/           # Persisted strategy memory state and fight telemetry histories
├── muscles/                # Low-level C++ input automation DLL and ctypes wrapper
│   ├── src/ & include/     # C++ SendInput implementation details
│   ├── python_wrapper.py   # ctypes bridge mapping Python commands to C++ DLL calls
│   └── CMakeLists.txt      # Build configuration for CMake
├── perception/             # Vision pipeline (Screen capture, YOLO detector, HUD parser)
│   ├── capture.py          # Fast screen capture using the mss library
│   ├── detector.py         # YOLOv8 model loader and inference wrapper
│   ├── state_extractor.py  # OpenCV-based health/energy/state estimators
│   ├── pipeline.py         # Threaded vision pipeline combining capture and extraction
│   └── visualize.py        # HUD debug overlays and visualization tools
├── common/                 # Shared settings loader and logging configurations
│   ├── settings.py         # Environment-based global configuration settings
│   └── logging_config.py   # Unified application logging
├── scripts/                # Launch, test, build, and bootstrap automation utilities
├── main.py                 # Core orchestrator loop binding perception, brain, and muscles
├── ui_app.py               # PyQt6 control panel dashboard displaying live telemetry
├── requirements.txt        # Python dependency list
└── .env.example            # Environment configuration template
```

---

## 🛠️ Installation & Setup

Follow these steps to configure the environment and compile the native modules on Windows:

### 1. Clone & Set Up the Python Environment
Initialize a Python virtual environment and install the dependencies from [requirements.txt](file:///c:/Users/Ayush/Desktop/Projects/AutonomousFighter/requirements.txt):
```powershell
# Create a virtual environment
python -m venv .venv

# Activate the virtual environment
.\.venv\Scripts\Activate.ps1

# Install requirements
pip install -r requirements.txt
```
*Alternatively, you can run the bootstrap script:*
```powershell
.\scripts\bootstrap.ps1
```

### 2. Configure Environment Variables
Copy the template configuration file [.env.example](file:///c:/Users/Ayush/Desktop/Projects/AutonomousFighter/.env.example) to a live `.env` file:
```powershell
copy .env.example .env
```
Open `.env` in your editor and adjust the settings:
* **`AF_LOG_LEVEL`**: Logging verbosity (e.g., `INFO`, `DEBUG`).
* **`AF_API_HOST` & `AF_API_PORT`**: Hostname and port for the FastAPI telemetry server.
* **`AF_YOLO_MODEL`**: The filename of your YOLOv8 weights (e.g., `yolov8n.pt` or `yolov8m.pt`).
* **`AF_CAPTURE_LEFT`, `AF_CAPTURE_TOP`, `AF_CAPTURE_WIDTH`, `AF_CAPTURE_HEIGHT`**: Dimensions of the target region matching your game window.
* **`AF_TARGET_FPS`**: The target execution rate of the perception-action loop (e.g., 30).
* **`AF_KEY_TAP_MIN_MS` & `AF_KEY_TAP_MAX_MS`**: Range of duration (in milliseconds) for key tap operations.
* **`NEXT_PUBLIC_WS_URL`**: WebSocket URL for the front-end dashboard connection.

### 3. Download Model Weights
> [!IMPORTANT]
> Model weights are **not** tracked in this repository due to file size limits and must be downloaded separately.

* Download the desired **YOLOv8** model weights (e.g., `yolov8n.pt` or `yolov8m.pt`) from the [Ultralytics Releases page](https://github.com/ultralytics/assets/releases).
* Place the `.pt` file(s) directly into the root directory of this project (`AutonomousFighter/`).

### 4. Compile the Muscles DLL (C++)
The low-level input automation requires compiling the native C++ DLL. Ensure you have CMake and Visual Studio (with C++ build tools) installed:
```powershell
cd muscles
cmake -S . -B build
cmake --build build --config Release
```
This compilation step generates the library file:
`muscles/build/Release/autonomous_fighter_muscles.dll`

---

## 🚀 Running the Engine

The engine provides automated scripts to search for the game window and start both backend and frontend processes.

### Launching the PyQt6 Dashboard
Run the launcher script:
```powershell
python launcher.py
```
This launcher automatically:
1. Locates the active **Shadow Fight Arena** game window.
2. Starts the backend combat orchestrator loop.
3. Launches the FastAPI WebSocket server (`api/`).
4. Runs the PyQt6 native Control Panel displaying:
   * **Live Gameplay Feed:** Live frame rendering with YOLO bounding boxes and HUD ROI overlays.
   * **Perception Confidence:** Target lock status bar.
   * **Active Commands:** Live combat actions executed by the agent.
   * **Strategy Metrics:** Combo sequences and strategy styles chosen by the adaptive learner.

---

## 🧠 Training & Evaluation

To retrain the PPO brain policy on custom combat scenarios:

```powershell
# Train the PPO agent
python -m brain.train_ppo --timesteps 1000000 --output-dir brain/models --n-envs 4 --device cuda

# Evaluate a trained policy model
python -m brain.evaluate --model brain/models/ppo_aggressive_fighter.zip --episodes 20 --max-steps 1500
```

---

## 🧪 CI & Verification

Unit and integration tests are located in the `tests/` directory. Run them to verify telemetry, settings, and state extraction:
```powershell
# Run tests
pytest -q
```
*Alternatively, execute the test script:*
```powershell
.\scripts\test.ps1
```
⚠️ Legal Disclaimer & Educational Intent
For Academic & Educational Purposes Only
This repository contains experimental code developed solely for academic research and educational exploration in the fields of Deep Reinforcement Learning (DRL), Computer Vision (YOLOv8), and low-latency systems engineering. It serves as a proof-of-concept for training autonomous agents in dynamic, continuous-state environments.

No Affiliation or IP Infringement
This project is completely independent and is not affiliated with, endorsed by, or connected to Nekki, Banzai Games, or any entities associated with Shadow Fight Arena.

This repository does not contain, distribute, or host any proprietary game code, assets, or intellectual property.

The engine operates entirely externally. It does not hook into the game's internal memory, decrypt network packets, or modify game files. All perception is done via external screen capture (pixel data), and all actions are executed via standard OS-level peripheral simulation.

Terms of Service Warning
Automating gameplay in live, multiplayer environments violates the Shadow Fight Arena Terms of Service and Game Rules. Using this software in public matchmaking will likely result in a permanent account ban. This project is intended to be run exclusively in private training modes, offline environments, or against AI bots for algorithmic observation. The developer does not endorse using this tool to disrupt the competitive integrity of the game.

Liability
The source code is provided "as is" without warranty of any kind. The author assumes no liability for any direct or indirect consequences, account bans, or damages arising from the use of this repository. By downloading or interacting with this code, you accept full responsibility for your actions.
