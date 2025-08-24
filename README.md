# Maritime AIS Data Prototype

## Project Overview
This project explores **AIS (Automatic Identification System)** data — the real-time signals that ships broadcast about their position, speed, direction, and status.  
Our goal is to build a **prototype** that takes raw AIS logs and transforms them into **useful insights about global maritime traffic**.

In simple words:
- Ships send out GPS-like signals.
- We collect these logs from datasets.
- We clean and organize them.
- We analyze patterns such as traffic density, ship types, and unusual movements.

This prototype focuses on **understanding and visualizing ship activity** rather than building a full-scale monitoring system.

---

## Why AIS Data?
AIS data is used worldwide for:
- Tracking ship routes and traffic flows.
- Monitoring safety and compliance (e.g., collisions, illegal fishing).
- Studying trade, shipping, and logistics.
- Detecting anomalies (suspicious or unusual movement).

---

## 📂 Dataset
We use the **NOAA AIS dataset** (2013–2023), available on [Kaggle](https://www.kaggle.com/datasets/bwandowando/2013-noaa-ais-dataset).  
The dataset comes in **Parquet files** (similar to CSV but optimized for big data).

Example columns include:
- `MMSI` → Unique ship ID
- `VesselName`, `IMO`, `CallSign` → Ship identifiers
- `VesselType` → Cargo, tanker, passenger, fishing, etc.
- `Status` → At anchor, underway, etc.
- `Length`, `Width`, `Draft` → Physical dimensions
- `SOG` → Speed over ground
- `COG` → Course over ground (direction)
- `BaseDateTime` → Timestamp of the signal
- `Latitude`, `Longitude` → Ship’s position

---

## 🛠️ Project Goals
1. **Load AIS data** from Parquet files.
2. **Clean and preprocess** (remove duplicates, handle missing values).
3. **Explore ship activity**, including:
   - Distribution of vessel types.
   - Typical speeds and movement patterns.
   - Heatmaps of ship density.
4. **Prototype anomaly detection** (e.g., vessels stopping in unusual areas).
5. (Optional) **Integrate ship metadata** for richer insights.

---

## 🚀 Getting Started
### Requirements
- Python 3.9+
- Libraries:
  - `pandas` → Data handling
  - `pyarrow` or `fastparquet` → Reading Parquet files
  - `matplotlib` / `seaborn` → Visualization
  - `geopandas` / `folium` (optional) → Mapping ship positions

### Example: Load a Parquet File
```python
import pandas as pd

# Load one month of AIS data
df = pd.read_parquet("2023_NOAA_AIS_logs_01.parquet")

print(df.head())
