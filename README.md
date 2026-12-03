# 🌊 FloodWatch AI – Flood Detection and Alert System

### Geospatial Intelligence for Disaster Management

FloodWatch AI is a satellite-based flood detection and monitoring system designed to identify newly flooded areas using Sentinel-2 multispectral satellite imagery and Google Earth Engine (GEE).

The system combines dual water indices (NDWI and MNDWI), a triple-layer permanent water filtering mechanism, flood severity classification, interactive geospatial visualization, and automated reporting to support flood analysis and disaster management.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Objectives](#-objectives)
- [Key Features](#-key-features)
- [System Workflow](#-system-workflow)
- [Methodology](#-methodology)
- [Water Detection Algorithms](#-water-detection-algorithms)
- [Triple-Layer Filtering](#-triple-layer-filtering)
- [Flood Severity Classification](#-flood-severity-classification)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [How to Use](#-how-to-use)
- [Testing and Results](#-testing-and-results)
- [Applications](#-applications)
- [Future Scope](#-future-scope)
- [Project Team](#-project-team)
- [References](#-references)

---

## 🌍 Overview

Floods are among the most destructive natural disasters, often resulting in loss of life, infrastructure damage, and disruption to communities.

Traditional flood monitoring methods can be time-consuming and may not provide timely information about affected regions.

FloodWatch AI addresses this challenge through satellite-based flood analysis.

It uses Google Earth Engine to retrieve and process Sentinel-2 Level-2A satellite imagery for two periods:

- **Baseline Period:** Before the flood event.
- **Current Period:** During or after the flood event.

By comparing water coverage across these periods, the system identifies newly inundated areas while filtering out permanent water bodies and ocean regions.

The platform also provides interactive maps, statistical visualizations, severity classification, and automated email reporting.

## 🎯 Problem Statement

Existing flood monitoring approaches face several challenges:

- Delayed response from traditional ground-based surveys.
- Manual intervention in satellite image processing.
- False-positive detection caused by permanent water bodies.
- Limited automated flood alerting mechanisms.
- Difficulty interpreting raw flood extent measurements.
- Challenges in scaling flood analysis across multiple geographical regions.

**Proposed Solution:** FloodWatch AI provides an automated satellite-based approach for detecting newly flooded areas, estimating flood extent, classifying severity, and generating analysis reports.

## 🎯 Objectives

1. Acquire and preprocess Sentinel-2 satellite imagery using Google Earth Engine.
2. Implement NDWI and MNDWI for water body detection.
3. Apply triple-layer filtering to reduce false-positive detections.
4. Identify newly flooded areas through pre-flood and post-flood comparison.
5. Classify flood severity into five levels.
6. Generate interactive flood maps and statistical visualizations.
7. Expose flood analysis functionality through a FastAPI REST backend.
8. Automate weekly flood monitoring and email reporting.

---

## ✨ Key Features

### 1. Satellite-Based Flood Detection
- Uses Sentinel-2 Level-2A multispectral imagery.
- Retrieves satellite data through Google Earth Engine.
- Compares baseline and current water coverage.

### 2. Dual Water Index Approach
- NDWI – Normalized Difference Water Index.
- MNDWI – Modified Normalized Difference Water Index.
- Combines both indices for improved water identification.

### 3. Triple-Layer Permanent Water Filtering
- Permanent water exclusion using JRC Global Surface Water.
- Elevation-based ocean and sea exclusion.
- Baseline water exclusion.

### 4. Flood Severity Classification

Automatically categorizes detected flooding into:
- NONE
- LOW
- MEDIUM
- HIGH
- CRITICAL

### 5. Interactive Flood Visualization
- Folium-based interactive flood maps.
- Colour-coded flood extent overlays.
- Map layer controls and legends.

### 6. Numerical and Statistical Analysis
- Water coverage comparison.
- Newly flooded area calculation.
- Percentage change analysis.
- Matplotlib and Seaborn visualizations.

### 7. REST API and Cloud Deployment
- FastAPI-based backend.
- Cloud deployment using Render.
- Web-based access to flood analysis.

### 8. Automated Monitoring and Alerts
- Scheduled monitoring using APScheduler.
- Severity-based alert triggering.
- Automated email reports using Gmail SMTP.

---

## ⚙️ System Workflow

The system follows this processing pipeline:

1. **Location Selection:** User selects an Indian city or geographical region.
2. **Date Selection:** User specifies baseline and current date ranges.
3. **Satellite Data Acquisition:** Sentinel-2 imagery is retrieved through Google Earth Engine.
4. **Preprocessing:** Cloud masking and image filtering are performed.
5. **Water Index Calculation:** NDWI and MNDWI are calculated.
6. **Permanent Water Filtering:** Three filtering layers are applied.
7. **Flood Detection:** Newly flooded areas are identified by comparing both periods.
8. **Severity Classification:** Flood extent is categorized into five severity levels.
9. **Visualization:** Interactive maps and statistical charts are generated.
10. **Reporting and Alerting:** Reports are generated and significant flooding can trigger email alerts.
11. **Automated Monitoring:** Scheduled analysis runs through APScheduler.

---

## 🛰️ Methodology

### 1. Satellite Data Acquisition

FloodWatch AI uses Sentinel-2 Level-2A multispectral imagery obtained through Google Earth Engine.

The imagery is collected for both baseline and current date ranges.

Cloud masking is performed using the Sentinel-2 QA60 band to filter cloudy and cirrus-affected pixels.

### 2. Water Index Calculation

Two spectral indices are used to identify water-covered areas.

### 3. Triple-Layer Filtering

The system removes permanent water bodies, ocean regions, and water already present in the baseline period.

### 4. Flood Detection

The processed water extent from the current period is compared with the baseline period to identify newly flooded areas.

The estimated new flood extent is calculated in square kilometres.

### 5. Severity Classification

The newly detected flood extent is categorized into five severity levels.

### 6. Visualization and Reporting

Folium generates interactive flood maps, while Matplotlib and Seaborn provide statistical visualizations.

---

## 📐 Water Detection Algorithms

### NDWI – Normalized Difference Water Index

NDWI uses Green and Near-Infrared (NIR) spectral bands to identify water bodies.

**Formula:**

NDWI = (Green - NIR) / (Green + NIR)

NDWI helps distinguish water surfaces from vegetation and other land features.

### MNDWI – Modified Normalized Difference Water Index

MNDWI uses Green and Short-Wave Infrared (SWIR) bands.

**Formula:**

MNDWI = (Green - SWIR) / (Green + SWIR)

MNDWI helps suppress interference from built-up surfaces and improves water detection in urban environments.

**Why both indices?**

Using NDWI and MNDWI together provides complementary water detection information and helps improve the reliability of flood mapping.

---

## 🛡️ Triple-Layer Filtering

One of the key components of FloodWatch AI is its three-layer filtering mechanism.

| Layer | Filtering Technique | Purpose |
|---|---|---|
| Layer 1 | JRC Global Surface Water | Excludes permanent water pixels with occurrence greater than 30% |
| Layer 2 | Elevation-Based Filtering | Excludes ocean and sea areas |
| Layer 3 | Baseline Water Exclusion | Removes water already present before the flood period |

After applying these filters, the system identifies newly inundated areas for further analysis.

---

## 🚨 Flood Severity Classification

FloodWatch AI categorizes detected flood extent into five levels.

| Severity | Description |
|---|---|
| NONE | No significant new flooding detected |
| LOW | Minor flooding |
| MEDIUM | Moderate flooding requiring monitoring |
| HIGH | Significant flooding requiring response |
| CRITICAL | Severe flooding requiring immediate emergency action |

The classification is based on the extent of newly detected flooding.

---

## 🗺️ Visualization

The system generates interactive maps using Folium.

### Map Colour Representation

| Colour | Representation |
|---|---|
| Cyan | Water present during the baseline period |
| Red | Newly detected flooded areas |
| Yellow | Area difference overlay |

### Numerical Analysis

The dashboard provides:

- Water Before (km²)
- Water After (km²)
- New Flooded Area (km²)
- Change Percentage (%)

### Statistical Charts

- Water coverage comparison bar charts.
- Flood severity breakdown pie charts.
- Numerical and visual analysis summaries.

---

## 🏗️ System Architecture

FloodWatch AI consists of multiple integrated subsystems:

1. User Interface Subsystem
2. Satellite Data Processing Subsystem
3. Flood Detection and Classification Subsystem
4. Geospatial Analysis Subsystem
5. Visualization and Mapping Subsystem
6. Report Generation Subsystem
7. Alert and Notification Subsystem

### Simplified Architecture

```text
           USER INPUT
       (City and Date Range)
                |
                v
          FASTAPI BACKEND
                |
                v
       GOOGLE EARTH ENGINE
                |
                v
       SENTINEL-2 IMAGERY
                |
                v
       IMAGE PREPROCESSING
         (Cloud Masking)
                |
                v
       NDWI + MNDWI CALCULATION
                |
                v
       TRIPLE-LAYER FILTERING
                |
                v
        FLOOD DETECTION
                |
                v
       SEVERITY CLASSIFICATION
                |
          +-----+------+
          |            |
          v            v
     FLOOD MAPS     ANALYSIS
     & CHARTS       REPORTS
                       |
                       v
                ALERT MANAGER
                       |
                       v
                  EMAIL ALERTS

       APSCHEDULER
       (Weekly Monitoring)
```

---

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming and data processing |
| Google Earth Engine | Satellite imagery processing |
| Sentinel-2 MSI | Multispectral satellite data |
| NDWI | Water body detection |
| MNDWI | Improved urban water detection |
| JRC Global Surface Water | Permanent water filtering |
| FastAPI | REST API backend |
| Folium | Interactive flood mapping |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| APScheduler | Automated scheduling |
| Gmail SMTP | Email reporting and alerts |
| Render | Cloud deployment |
| GitHub | Version control |

---

## 📁 Project Structure

The project includes the following documented components:

```text
FloodWatch-AI/
│
├── main.py
├── alarm_system.py
├── email_reporter.py
├── scheduler.py
│
├── README.md
│
├── requirements.txt
│
└── Other application modules and assets
```

*Note: This is a simplified overview of the documented components. Update the structure to match the actual files and folders in your GitHub repository.*

---

## 🚀 Installation and Setup

### Prerequisites

- Python 3.x
- Git
- Google Earth Engine account and project access
- Internet connection
- Required Python dependencies

### Step 1: Clone the Repository

```bash
git clone https://github.com/bhavikakanathe/FloodWatch-AI.git
```

### Step 2: Navigate to the Project Directory

```bash
cd FloodWatch-AI
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Configure Google Earth Engine

Configure Google Earth Engine authentication and ensure that the required Earth Engine project access is available.

### Step 6: Configure Email Settings

For automated email reporting, configure the required Gmail SMTP credentials securely.

Do not commit passwords, app passwords, API keys, or other secrets to GitHub.

### Step 7: Run the Application

Use the actual FastAPI application entry point configured in the repository.

For example, if the FastAPI instance is named `app` inside `main.py`:

```bash
uvicorn main:app --reload
```

---

## 🖥️ How to Use

1. Open the FloodWatch AI web application.
2. Select a city or enter a geographical location.
3. Choose the baseline date range.
4. Choose the current date range.
5. Launch flood analysis.
6. Wait for satellite data processing.
7. View the interactive flood map.
8. Examine the flood extent and severity classification.
9. Review the numerical analysis and statistical charts.
10. Receive automated reports when the configured alert conditions are met.

---

## 🧪 Testing and Results

Testing covered functional, integration, performance, and automation components.

The project report documents:

| Test Result | Reported Outcome |
|---|---|
| Test cases | 20 test cases executed successfully |
| Flood detection accuracy | Approximately 90% |
| Spatial resolution | 10 metres |
| City coverage | 50+ Indian cities |
| Chennai validation | 18.20 km² newly flooded area |
| Mumbai analysis | 10.82 km² newly flooded area |
| Dry-period analysis | 0.00 km² new flooding |

### Validation Examples

**Chennai – July 2024 Monsoon Event**

- Newly detected flooded area: 18.20 km²
- Severity classification: MEDIUM

**Mumbai Analysis**

- Newly detected flooded area: 10.82 km²

The report also documents successful testing of the API endpoints, map generation, charts, scheduled execution, and email reporting.

*Note: These are results documented in the project report. Accuracy figures depend on the validation methodology and reference data.*

---

## 🌱 Applications

FloodWatch AI has potential applications in:

### 1. Disaster Management
- Flood extent mapping.
- Emergency response planning.
- Severity-based resource allocation.
- Post-flood damage assessment.

### 2. Agriculture
- Crop damage estimation.
- Waterlogging assessment.
- Flood-related agricultural insurance verification.

### 3. Urban Planning
- Flood-prone zone identification.
- Drainage infrastructure planning.
- Urban flood-risk assessment.

### 4. Environmental Monitoring
- River basin monitoring.
- Wetland mapping.
- Water body change detection.

### 5. Government and Policy Making
- Flood-risk assessment.
- Evidence-based resource allocation.
- Disaster management planning.

---

## 🔮 Future Scope

Potential enhancements include:

- Real-time or more frequent satellite monitoring.
- Machine learning-based flood prediction using Random Forest, LSTM, and CNN.
- Integration of IMD rainfall forecasts.
- Expansion to 500+ cities and towns.
- Android and iOS mobile applications.
- SMS and WhatsApp flood notifications.
- Integration of UAV and drone imagery.
- High-resolution multi-source geospatial data integration.

These are proposed improvements and not claims about currently implemented functionality.

---

## 👥 Project Team

**Academic Minor Project – Session 2025–2026**

Department of Computer Science and Engineering

Prestige Institute of Engineering, Management and Research, Indore

TEAM MEMBERS:
- Bhavika Kanathe
- Aabha Shukla
- Dhairya Sen
- Dhruv Chaurasia

**Project Guide:** Prof. Avijeet Vyas

---

## 📚 References

1. McFeeters, S. K. (1996) – The use of the Normalized Difference Water Index (NDWI) in the delineation of open water features.
2. Xu, H. (2006) – Modification of the Normalized Difference Water Index (MNDWI) to enhance open water features in remotely sensed imagery.
3. Pekel, J-F. et al. (2016) – High-resolution mapping of global surface water and its long-term changes.
4. Gorelick, N. et al. (2017) – Google Earth Engine: Planetary-scale geospatial analysis for everyone.
5. Google Earth Engine Documentation.
6. Sentinel-2 Multispectral Instrument Documentation.
7. JRC Global Surface Water Dataset.

---

**FloodWatch AI – Transforming Satellite Data into Actionable Flood Intelligence.** 🌊
