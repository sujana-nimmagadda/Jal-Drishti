# Jal-Drishti
Smart Urban Lake Monitoring and Conservation System
## Data Sources and Provenance

JalDrishti integrates satellite-derived information, geospatial boundary data, simulated IoT sensor readings, and citizen-submitted observations to demonstrate a multi-source lake monitoring system.

### 1. Satellite Data – Sentinel-2

- **Source:** [Copernicus Sentinel-2 – European Space Agency (ESA)](https://www.copernicus.eu/en)
- **Purpose:** Analyse changes in lake water spread over time.
- **Method:** Normalized Difference Water Index (NDWI).
- **Bands used:** Band 3 (Green) and Band 8 (Near Infrared).

The NDWI is calculated using:

\[
NDWI = \frac{B3-B8}{B3+B8}
\]

This index helps identify water-covered areas from satellite imagery.

**Implementation note:** Durgam Cheruvu is configured as the Sentinel-2 pilot profile. Other lake profiles currently use demonstration datasets and should not be interpreted as verified satellite observations.

### 2. Lake Boundary Data – OpenStreetMap

- **Source:** [OpenStreetMap](https://www.openstreetmap.org/)
- **Format:** GeoJSON
- **Purpose:** Represent lake boundary geometries for geospatial visualisation.
- **Visualisation:** Folium and Streamlit-Folium.

OpenStreetMap provides community-mapped geographic features. The extracted boundary geometries are stored as GeoJSON files and displayed as polygon overlays on the interactive map.

These boundaries are reference geometries and are not substitutes for official cadastral or field-survey boundaries.

### 3. IoT Sensor Data – ESP32 and Wokwi

- **Microcontroller:** ESP32
- **Simulation platform:** [Wokwi](https://wokwi.com/)
- **Parameters monitored:**
  - Water level
  - Turbidity

The ESP32 sensor system is simulated using Wokwi to demonstrate the collection of water-level and turbidity readings.

**Important:** The current prototype uses simulated sensor readings, not measurements collected from physical lake installations.

### 4. IoT Cloud Platform – ThingSpeak

- **Platform:** [ThingSpeak](https://thingspeak.com/)
- **Purpose:** Intended cloud platform for receiving, storing, and visualising IoT sensor data.
- **Configured channel:** JalDrishti ESP32
- **Channel ID:** `3626540`

The channel is configured with:
- Field 1: `water_level_m`
- Field 2: `turbidity_ntu`

ThingSpeak is used as the cloud integration component of the prototype. Continuous live integration with the dashboard is not yet claimed.

### 5. Citizen Reports – SQLite Database

- **Database:** SQLite
- **Purpose:** Store citizen-submitted observations about lake conditions.
- **Information stored:** Lake name, report category, description, location coordinates, submission time, status, and photo path.

Citizen reports help demonstrate community participation in lake monitoring. Reports are user-submitted observations and require verification before being treated as confirmed environmental incidents.

### 6. Data Integration Overview

| Component | Data Source | Application |
|---|---|---|
| Satellite monitoring | Sentinel-2 | NDWI and water-spread analysis |
| Lake boundaries | OpenStreetMap | GeoJSON-based mapping |
| Geospatial visualisation | Folium | Interactive lake maps |
| IoT monitoring | ESP32 via Wokwi | Simulated water-level and turbidity readings |
| Cloud IoT platform | ThingSpeak | Sensor-data storage and integration |
| Citizen observations | Dashboard submissions | SQLite database |

### Data Transparency and Limitations

JalDrishti is currently a prototype. Its data sources have different levels of implementation and validation:

- Sentinel-2-based analysis is configured for the Durgam Cheruvu pilot; the underlying satellite scenes and processing workflow require further traceability and validation.
- Other lake profiles may contain demonstration values rather than verified satellite-derived measurements.
- IoT readings are simulated using Wokwi.
- Physical sensor calibration and field deployment are future work.
- ThingSpeak cloud integration and continuous dashboard synchronisation require further validation.
- OpenStreetMap boundaries are community-mapped reference data.
- Citizen reports require independent verification.
- The prototype's risk scores are indicative and are not an officially validated lake-health classification.

**JalDrishti aims to demonstrate how remote sensing, IoT, geospatial technologies, and citizen participation can be brought together in one lake-monitoring dashboard.**
<img width="3024" height="1708" alt="image" src="https://github.com/user-attachments/assets/2cd94a0c-122f-4c1d-94f9-78a208e33c70" />

<img width="3024" height="1708" alt="image" src="https://github.com/user-attachments/assets/a85e04b6-9da5-42fd-a91a-e31709a8fad4" />

<img width="3024" height="1708" alt="image" src="https://github.com/user-attachments/assets/d5afceab-cd8a-4308-8a45-4b0f41261fb3" />

<img width="3024" height="1708" alt="image" src="https://github.com/user-attachments/assets/eae7e619-abdb-46a0-b8fc-af04abd89ae9" />

<img width="3024" height="1708" alt="image" src="https://github.com/user-attachments/assets/bb0f8ce6-4988-4593-860f-55ba9b184583" />

<img width="3024" height="1708" alt="image" src="https://github.com/user-attachments/assets/da5a7277-392a-4819-b72d-2eced95acbfa" />

<img width="3024" height="1708" alt="image" src="https://github.com/user-attachments/assets/bda891b3-4286-4260-b64d-45eb06f6db9b" />

<img width="3024" height="1708" alt="image" src="https://github.com/user-attachments/assets/d9ec11a3-9324-4276-b099-8a2e8b6aa6a2" />

<img width="3024" height="1708" alt="image" src="https://github.com/user-attachments/assets/ffbfb76a-90be-4de0-99f8-f2ee49518191" />

<img width="3024" height="1708" alt="image" src="https://github.com/user-attachments/assets/f1a847de-3dd7-44f3-b796-5d71657b16dc" />




