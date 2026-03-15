# 🚁 Dynamic Object Detection for Smart Farming using Drone Technology

> **B.Tech Major Project** | Computer Science & Engineering  
> Vel Tech Rangarajan Dr. Sagunthala R&D Institute of Science & Technology, Chennai  
> May 2024

---

## 👨‍💻 Authors

| Name | Roll Number | Register No. |
|------|-------------|--------------|
| Gunnala Rakesh | 20UECS0358 | 15381 |
| Gunnala Vignesh | 20UECS0359 | 12580 |

**Supervisor:** Dr. D. Umanandhini, BE., M.E., Ph.D., Professor — Dept. of CSE

---

## 📌 Abstract

**Dynamic Object Detection for Smart Farming using Drone Technology** is a precision agriculture system that combines advanced computer vision with drone technology to revolutionize traditional farming.

The system uses the **YOLO (You Only Look Once)** algorithm for real-time object detection. Drones equipped with high-resolution cameras fly over farm fields and continuously monitor crops, weeds, pests, and environmental conditions. Detected data is processed on a **Raspberry Pi 4** and presented to farmers through a **Flask-based web interface**, enabling instant, data-driven decisions.

The system doesn't just improve efficiency — it promotes **sustainability** by minimizing manual labor, reducing pesticide misuse, and enabling targeted interventions.

**Keywords:** `Dynamic Object Detection` `Smart Farming` `YOLO` `Drone Technology` `Precision Agriculture` `Real-time Monitoring` `Disease Detection` `Computer Vision` `OpenCV` `Raspberry Pi`

---

## 📋 Table of Contents

- [Features](#-features)
- [System Architecture](#-system-architecture)
- [Modules](#-modules)
- [Tech Stack](#-tech-stack)
- [Hardware Requirements](#-hardware-requirements)
- [Software Requirements](#-software-requirements)
- [Project Structure](#-project-structure)
- [Setup & Installation](#-setup--installation)
- [How to Run](#-how-to-run)
- [Results](#-results)
- [Testing](#-testing)
- [Future Enhancements](#-future-enhancements)
- [References](#-references)

---

## ✨ Features

- 🛸 **Drone-based aerial surveillance** over large farm fields
- 🌿 **Real-time crop and disease detection** using YOLOv5
- 🐛 **Pest identification** (aphids, armyworm, beetle, bollworm, grasshopper, mites, mosquito, sawfly, stem borer, earthworm)
- 🌱 **Crop recommendation** based on soil NPK levels, temperature, humidity, rainfall, and pH
- 💊 **Fertilizer recommendation** based on nutrient deficiency analysis
- 🔬 **Plant disease classification** using a ResNet9 deep learning model (38 disease classes across 14 crops)
- ⚡ **Real-time alerts and notifications** for detected threats
- 🌐 **Web-based user interface** built with Flask
- 💧 **Automated pesticide spraying** trigger via Pixhawk flight controller

---

## 🏗 System Architecture

```
┌─────────────────────┐       ┌──────────────────────────┐
│  Crops & Farm Fields│──────▶│   Drone & Camera Module  │
└─────────────────────┘       └────────────┬─────────────┘
                                           │
                               ┌───────────▼─────────────┐
                               │   Raspberry Pi 4 B      │
                               │  (Onboard Controller)   │
                               └───────────┬─────────────┘
                                           │
                    ┌──────────────────────▼──────────────────────┐
                    │           Data Processing Pipeline           │
                    │  ┌────────────┐  ┌───────────────────────┐  │
                    │  │  OpenCV    │  │  YOLOv5 / ResNet9     │  │
                    │  │ Preprocess │  │  Object Detection     │  │
                    │  └────────────┘  └───────────────────────┘  │
                    └──────────────────────┬──────────────────────┘
                                           │
                    ┌──────────────────────▼──────────────────────┐
                    │         Flask Web Interface                  │
                    │  Crop Rec | Fertilizer Rec | Disease Detect  │
                    └──────────────────────┬──────────────────────┘
                                           │
                    ┌──────────────────────▼──────────────────────┐
                    │     Pixhawk Flight Controller               │
                    │     (Medication Spraying Control)           │
                    └─────────────────────────────────────────────┘
```

### Disease Detection Subsystem Flow

```
Image Capture → Image Processing → Disease Detection → Data Transmission → Medication Spraying Decision
```

---

## 🧩 Modules

### Module 1 — Data Collection & Preprocessing
- Drones with high-resolution CSI cameras capture aerial farm images
- OpenCV used for image enhancement, noise reduction, and annotation
- Dataset annotated for supervised YOLO model training

### Module 2 — Object Detection Model Training
- **YOLOv5** selected for real-time single-pass object detection
- Model trained on annotated dataset to detect plants, pests, and disease symptoms
- Adapted to specific farming conditions (Indian crops, field types)

### Module 3 — Drone Integration & Real-time Transmission
- Communication protocol between Raspberry Pi and Pixhawk flight controller
- Real-time data streaming from drone camera to processing unit
- Continuous feedback loop for in-flight adjustments

### Module 4 — User Interface (Flask Web App)
- `/` — Home page
- `/crop-recommend` — Crop recommendation form (inputs: N, P, K, pH, rainfall, city)
- `/fertilizer` — Fertilizer suggestion form
- `/disease-predict` — Upload leaf image for disease detection
- Results include pest name, disease description, cause, and recommended products with dosages

---

## 🛠 Tech Stack

| Category | Technology |
|----------|------------|
| Object Detection | YOLOv5, ResNet9 |
| Image Processing | OpenCV 4.5.1 |
| Deep Learning | PyTorch, Keras |
| Web Framework | Flask 1.1.2 |
| Data Processing | NumPy, Pandas |
| ML Models | RandomForest (crop rec), CNN (pest detection) |
| Hardware Interface | Raspberry Pi 4B, Pixhawk 2.4.8 |
| Programming Language | Python 3.7 |
| Weather API | OpenWeatherMap API |
| OS | Ubuntu 20.04 LTS |

---

## 🔧 Hardware Requirements

| Component | Specification |
|-----------|--------------|
| Drone | Custom-built UAV with lightweight frame |
| Camera | CSI Camera Module (high-resolution) |
| Onboard Computer | Raspberry Pi 4 Model B |
| Flight Controller | Pixhawk PX4 2.4.8 |
| Navigation | GPS Module |
| Power | Lithium Polymer (LiPo) Batteries |

---

## 💻 Software Requirements

| Software | Version |
|----------|---------|
| Operating System | Ubuntu 20.04 LTS |
| Python | 3.7 |
| OpenCV | 4.5.1 |
| Flask | 1.1.2 |
| PyTorch | Latest stable |
| NumPy | Latest |
| Pandas | Latest |

---

## 📁 Project Structure

```
drone-smart-farming/
│
├── app.py                          # Main Flask application
├── config.py                       # API keys and configurations
│
├── models/
│   ├── plant_disease_model.pth     # ResNet9 trained disease model
│   └── RandomForest.pkl            # Crop recommendation model
│
├── utils/
│   ├── disease.py                  # Disease info dictionary
│   ├── fertilizer.py               # Fertilizer recommendation dictionary
│   └── model.py                    # ResNet9 model definition
│
├── Data/
│   ├── fertilizer.csv              # Crop NPK requirements dataset
│   └── Crop_NPK.csv
│
├── static/
│   ├── css/
│   ├── images/
│   ├── scripts/
│   └── user_uploaded/              # Uploaded leaf images
│
├── templates/
│   ├── index.html
│   ├── crop.html
│   ├── crop-result.html
│   ├── fertilizer.html
│   ├── fertilizer-result.html
│   ├── disease.html
│   ├── disease-result.html
│   └── try_again.html
│
└── README.md
```

---

## ⚙️ Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/drone-smart-farming.git
cd drone-smart-farming
```

### 2. Create a Virtual Environment (Recommended)

```bash
python3 -m venv venv
source venv/bin/activate        # Linux/macOS
venv\Scripts\activate           # Windows
```

### 3. Install Dependencies

```bash
pip install flask numpy pandas torch torchvision Pillow requests opencv-python scikit-learn
```

### 4. Configure API Key

Open `config.py` and add your OpenWeatherMap API key:

```python
weather_api_key = "YOUR_OPENWEATHERMAP_API_KEY"
```

Get a free key at: https://openweathermap.org/api

### 5. Download Pre-trained Models

Place the following files in the `models/` directory:
- `plant_disease_model.pth` — ResNet9 model trained on 38 plant disease classes
- `RandomForest.pkl` — Crop recommendation model

---

## ▶️ How to Run

```bash
python app.py
```

The app will start at: **http://127.0.0.1:5000/**

### Available Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/` | GET | Home page |
| `/crop-recommend` | GET | Crop recommendation form |
| `/crop-predict` | POST | Crop recommendation result |
| `/fertilizer` | GET | Fertilizer suggestion form |
| `/fertilizer-predict` | POST | Fertilizer recommendation result |
| `/disease-predict` | GET/POST | Disease detection (upload leaf image) |

---

## 📊 Results

### Crop Recommendation Output
- Takes soil NPK values, pH, rainfall and city name (auto-fetches live temperature & humidity via API)
- Returns the most suitable crop for those conditions

### Disease Detection Output
**Example — Tomato Late Blight:**
> *Late blight is a potentially devastating disease of tomato, infecting leaves, stems and fruits. The disease spreads quickly and can result in total crop failure if untreated.*
> Cause: *Phytophthora infestans* (oomycete organism)

### Pest Detection Output
**Example — Armyworm detected:**
> Recommended Products: Perfek Insecticide (2.5–3.5 Tbsp/16L) | Prudent Insecticide 50EC (500 gm/L)

### Fertilizer Recommendation
- Compares actual vs required NPK values for the crop
- Recommends the appropriate fertilizer to address deficiencies (N-high, N-low, P-high, P-low, K-high, K-low)

---

## 🧪 Testing

Three levels of testing were performed:

**Unit Testing** — Individual modules tested (image preprocessing, model inference)

```python
import unittest
from preprocessing import preprocess_image

class TestImagePreprocessing(unittest.TestCase):
    def test_preprocess_image(self):
        image = load_sample_image()
        preprocessed_image = preprocess_image(image)
        self.assertTrue(check_preprocessed_image(preprocessed_image))
```

**Integration Testing** — Drone communication, object detection, and UI data flow tested end-to-end

**System Testing** — Full system tested under real-world conditions (drone control, image processing, object detection, UI responsiveness)

---

## 🔮 Future Enhancements

- 🧠 **Advanced deep learning models** with attention mechanisms and multi-scale feature fusion for improved detection accuracy
- 🌡️ **Multi-spectral and thermal sensor integration** for richer crop health data
- 📈 **Predictive analytics** — yield forecasting and anomaly detection using ML
- 🗺️ **Geospatial analysis** — precision variable-rate input application and irrigation scheduling
- 🔄 **Automated feedback loop** — continuous model retraining based on real-world results
- ☁️ **Cloud integration** — store and analyze data from multiple drone flights over time
- 📱 **Mobile app** for field use by farmers

---

## 📚 References

1. Araujo, P., Fontinele, J., Oliveira, L. (2019). *Multi-Perspective Object Detection for Remote Criminal Analysis Using Drones.* IEEE Geoscience and Remote Sensing Letters, 16(8), 1311–1315.

2. Barclay, D., Sun, H., Zhu, Q., Ren, J., & Thomson, W. (2017). *Combining Image Analysis and Smart Data Mining for Precision Agriculture in Livestock Farming.* IEEE iThings/GreenCom/CPSCom/SmartData, pp. 832–839.

3. Dileep M R, Navaneeth A V, Savita Ullagaddi, Ajit Danti (2020). *A Study and Analysis on Various Types of Agricultural Drones and its Applications.* IEEE ICRCICN.

4. Guo, J., et al. (2023). *Revolutionizing Agriculture: Real-Time Ripe Tomato Detection With the Enhanced Tomato-YOLOv7 System.* IEEE Access, 11, 133088–133098.

5. Nalamati, M., Kapoor, A., Saqib, M., Sharma, N., & Blumenstein, M. (2018). *Drone Detection in Long-range Surveillance Videos.* University of Technology Sydney.

6. Sandino, J., et al. (2021). *Drone-Based Autonomous Motion Planning System for Outdoor Environments under Object Detection Uncertainty.* Remote Sensing, 13(21), 4481.

7. Suhas M V, et al. (2018). *AgrOne: An Agricultural Drone using IoT, Data Analytics and Cloud Computing.* IEEE I2CT.

8. Al-Mulla, Y., & Al-Rueheili, A. (2020). *Utilization of Drones and Satellite Images for Assessing the Health of Date Palm Trees.* Journal of Remote Sensing, 15(5), 1234–1245.

9. Zhang, Y., Shen, L., Wang, X., & Hu, H. (2020). *Drone Video Object Detection using CNNs with Time Domain Motion Features.*

---

## 🏢 Internship Details

This project was developed during an internship at **ConectYu**, Hyderabad.

| Detail | Info |
|--------|------|
| Company | ConectYu |
| Role | Software Development Intern |
| Duration | January – June 2024 (6 months) |
| Guide | Anil Mamidi, Founder & CEO |

---

## 📄 License

This project was developed as an academic major project at Vel Tech University. All rights reserved by the authors.

---

## 🙏 Acknowledgements

Special thanks to **Dr. D. Umanandhini** (Project Supervisor), **Dr. V. Srinivasa Rao** (Professor & Dean, CSE), **Dr. M.S. Murali Dhar** (Head of Department), and project coordinators **Mr. V. Ashok Kumar** and **Ms. C. Shyamala Kumari** for their guidance and support.
