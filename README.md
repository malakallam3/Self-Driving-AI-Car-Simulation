# Self-Driving AI Car Simulation (CARLA 0.9.8 + Python 3.7)

Deep Q-Learning (DQN) project for learning lane-following/steering behavior in the CARLA simulator.

## Stack

- **Simulator:** CARLA **0.9.8**
- **Python:** **3.7**
- **RL:** DQN with replay memory + target network
- **Model backbone:** Xception-based CNN

## Project Files

- `car_spawning.py` - minimal CARLA connection/spawn/camera smoke test
- `demo.py` - runs a trained model in CARLA for live inference
- `RL_DQNAgent.py` - training script (environment + agent + training loop)
- `epsilon.svg`, `reward_avg.svg`, `reward_max.svg`, `reward_min.svg` - sample training curves

## Prerequisites

1. **Install CARLA 0.9.8** (Windows build).
2. Ensure CARLA server runs on default host/port: `localhost:2000`.
3. Install **Python 3.7** and create a virtual environment.

## Setup (Windows)

```powershell
# 1) Create and activate Python 3.7 venv
py -3.7 -m venv .venv
.venv\Scripts\Activate.ps1

# 2) Upgrade pip tooling
python -m pip install --upgrade pip setuptools wheel

# 3) Install core Python deps
pip install numpy opencv-python tqdm

# 4) Install CARLA Python API pinned to 0.9.8
pip install carla==0.9.8
```

> `RL_DQNAgent.py` uses TensorFlow in v1-compat mode. For Python 3.7, use a TensorFlow build compatible with your OS/CUDA setup (commonly `tensorflow==1.15.*` on CPU/GPU setups that support it).

## CARLA Path Note

These scripts try to load CARLA from:

`..\carla\dist\carla-<python-version>-<platform>.egg`

If that path is not valid in your machine, either:
- keep your CARLA folder layout compatible with that relative path, or
- rely on `pip install carla==0.9.8` (recommended).

## How to Run

1. Start CARLA (`CarlaUE4.exe`) and wait until the map fully loads.
2. In your activated Python 3.7 environment, run one of:

```powershell
# Quick simulator smoke test (spawn + camera stream)
python car_spawning.py

# Train DQN agent
python RL_DQNAgent.py

# Run inference using a saved model
python demo.py
```

## Training Output

- Saved models are written to `models/`.
- TensorBoard logs are written to `logs/`.
- Reward and epsilon trend charts are provided as SVG files in the repo root.

## Common Issues

- **`Could not connect to CARLA at localhost:2000`**  
  CARLA server is not running or not fully loaded yet.

- **`No module named carla`**  
  Install `carla==0.9.8` in the same active Python environment.

- **OpenCV preview window not showing**  
  Install `opencv-python`; scripts can still run without preview in headless style.

- **TensorFlow install mismatch**  
  Use a TensorFlow version that supports Python 3.7 and matches your hardware/runtime.

## License

This repository is distributed under the license in `LICENSE`.
