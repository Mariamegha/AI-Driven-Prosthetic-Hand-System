# 🦾 AI-Driven Prosthetic Hand System

<p align="center">
  <strong>An intelligent EMG-based prosthetic hand control system with real-time 3D simulation</strong>
</p>

---

## 📖 Overview

This project implements an **AI-powered prosthetic hand system** that predicts finger joint angles from **Electromyography (EMG) signals**. It combines machine learning with real-time 3D visualization in Blender, enabling realistic simulation and control of a virtual prosthetic hand.

### ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🤖 **ML-Based Prediction** | XGBoost model predicts 14 finger joint angles from 8 EMG sensor inputs |
| 🎮 **Real-Time Control** | Socket-based communication for live data streaming |
| 🖥️ **3D Simulation** | Blender integration for realistic hand animation |
| 📊 **GUI Application** | User-friendly Tkinter interface for system control |
| 🔄 **Online Learning** | Supports incremental model fine-tuning with new data |
| ⚡ **ACK Protocol** | Reliable data transmission with acknowledgment system |

---

## 🏗️ System Architecture

```
┌─────────────────┐     Socket (TCP)     ┌─────────────────┐
│   Server App    │◄───────────────────►│  Blender Client │
│   (app.py)      │     Port: 64219      │  (client.py)    │
├─────────────────┤                      ├─────────────────┤
│ • Load XGBoost  │                      │ • Receive angles│
│ • EMG → Angles  │   JSON Data + ACK    │ • Animate bones │
│ • Queue-based   │◄───────────────────►│ • Keyframe pose │
│   transmission  │                      │ • Real-time 3D  │
└─────────────────┘                      └─────────────────┘
```

### Data Flow

1. **EMG Input** → 8-channel EMG sensor data (features)
2. **ML Prediction** → XGBoost model predicts 14 joint angles
3. **Data Transmission** → JSON-encoded angles sent via TCP socket
4. **3D Animation** → Blender renders real-time hand movements

---

## 📁 Project Structure

```
AI-Driven-Prosthetic-Hand-System/
│
├── 📂 arch/                          # Architecture diagrams
│   ├── communicationlayer arch.jpeg  # Socket communication architecture
│   └── core arch.jpeg                # Core system architecture
│
├── 📂 datasets/                      # Data files
│   ├── deploy_data.csv               # Deployment test data (1683 samples)
│   ├── new_data.csv                  # Additional training data
│   ├── new_sub.csv                   # Incremental learning dataset
│   └── X_test.csv                    # Test features
│
├── 📂 design/                        # 3D printable hand design (STL files)
│   ├── Finger_Hinge_Plate.stl        # Finger joint component
│   ├── hand+arm+body.stl             # Complete hand assembly
│   ├── LH_Finger_Plate.stl           # Left hand finger plate
│   └── LH_Hand_Body.stl              # Left hand body
│
├── 📂 libs/                          # Core library modules
│   ├── communicationlayer.py         # TCP socket server/client classes
│   └── modelpipeline.py              # ML prediction pipeline (XGBoost)
│
├── 📂 models/                        # Trained ML models
│   ├── Pretrained_xgbmodel.json      # Base pretrained model
│   └── finetuned_model.json          # Fine-tuned production model
│
├── 📄 app.py                         # Main GUI server application
├── 📄 client.py                      # Blender client script
└── 📄 README.md                      # Project documentation
```

---

## 🔬 Technical Details

### EMG Feature Space
The system processes **8 EMG channels** (EMG_1 through EMG_8), representing normalized electrical signals from different muscle groups.

### Joint Angle Outputs
The model predicts **14 joint angles** for finger control:

| Finger | Joints | Angle Range |
|--------|--------|-------------|
| **Thumb** | theta_1, theta_2, theta_3 | 0-60°, 0-60°, 0-90° |
| **Index** | theta_1, theta_2, theta_3 | 0-90°, 0-100°, 0-90° |
| **Middle** | theta_1, theta_2, theta_3 | 0-90°, 0-100°, 0-90° |
| **Ring** | theta_1, theta_2, theta_3 | 0-90°, 0-100°, 0-90° |
| **Little** | theta_1, theta_2, theta_3 | 0-90°, 0-100°, 0-90° |

### Machine Learning Model
- **Algorithm**: XGBoost (Gradient Boosting)
- **Objective**: Multi-output regression (`reg:squarederror`)
- **Post-processing**: Angle clipping to anatomical constraints

---

## 🛠️ Installation

### Prerequisites
- Python 3.8+
- Blender 2.8+ (for 3D simulation)

### Install Dependencies

```bash
pip install xgboost pandas numpy matplotlib
```

### Clone the Repository

```bash
git clone https://github.com/yourusername/AI-Driven-Prosthetic-Hand-System.git
cd AI-Driven-Prosthetic-Hand-System
```

---

## 🚀 Usage Guide

### Step 1: Launch the Server Application

```bash
python app.py
```

- Wait for the splash screen to initialize the AI model
- The main GUI window will appear with server options

### Step 2: Open Blender Simulation

1. Launch **Blender**
2. Open the provided `simulation.blend` file
3. Navigate to the **Text Editor** panel
4. Load `client.py` and `communicationlayer.py`
5. Click **Run Script** to start the client

### Step 3: Start Real-Time Prediction

1. Return to the Server GUI
2. Click **"Running"** to start streaming predictions
3. Watch the prosthetic hand animate in Blender!

### Optional: Model Fine-Tuning

- Click **"Learning"** in the GUI to retrain the model
- Uses `new_sub.csv` dataset for incremental learning
- Training runs in a background thread (UI remains responsive)

---

## 🖼️ GUI Features

| Button | Function |
|--------|----------|
| **Running** | Start prediction streaming to Blender |
| **Learning** | Trigger online model fine-tuning |

**Status Indicators:**
- 🔵 Prediction display (current joint angles)
- 🔴 Connection status (client IP addresses)

---

## 🔌 Communication Protocol

The system uses a **TCP socket** with acknowledgment protocol:

```
Server                          Client
   │                               │
   ├──── JSON(angles) ────────────►│
   │                               │
   │◄──────── "ACK" ───────────────┤
   │                               │
   ├──── JSON(angles) ────────────►│
   ...                            ...
```

- **Port**: 64219
- **Format**: JSON-encoded float arrays
- **Reliability**: ACK-based flow control

---

## 📊 Sample Data Format

### Input (EMG Features)
```csv
EMG_1,EMG_2,EMG_3,EMG_4,EMG_5,EMG_6,EMG_7,EMG_8
0.501,0.497,0.492,0.496,0.503,0.499,0.489,0.465
```

### Output (Joint Angles)
```csv
thumb_theta_1,thumb_theta_2,thumb_theta_3,index_theta_1,...,little_theta_3
30.0,51.0,69.0,64.0,79.0,64.0,62.0,64.0,70.0,60.0,63.0,88.0,69.0,68.0,64.0
```

---

## 🎯 Future Enhancements

- [ ] Real EMG sensor hardware integration
- [ ] Physical prosthetic hand control (servo motors)
- [ ] Enhanced gesture recognition
- [ ] Mobile app interface
- [ ] Multi-user support

---

## 📚 Technologies Used

| Category | Technology |
|----------|------------|
| Machine Learning | XGBoost |
| GUI Framework | Tkinter |
| 3D Simulation | Blender Python API |
| Networking | Python Sockets |
| Data Processing | Pandas, NumPy |

---

## 📄 License

This project is developed for educational purposes.

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

<p align="center">
  Made with ❤️ for advancing prosthetic technology
</p>
