1. Introductory Information
Dataset Title: Comparative Meteorological Datasets for Algeria and Tunisia: Key Data for Wind Speed and Power Prediction.

Description:
This dataset contains two time series from two distinct regions:

Dataset 1: Spans from 2015 to 2023 and originates from Adrar, Sebaa in Algeria.
Dataset 2: Covers the period from 2016 to 2021 and is acquired from Chenini in Tataouine, Tunisia.
Both datasets include hourly recordings of:

Wind speed (in meters per second) measured at both 50 meters and 10 meters
Atmospheric pressure (P in Pascal)
Temperature (T in °C)
The Adrar dataset contains 70,128 samples, while the Tataouine dataset has 61,343 samples.
File Naming Convention:
Each dataset is named according to its region and content, e.g., data adrar.csv, data tataouine.csv.

File Format: CSV (.csv)

Contact Information:
For any questions regarding this dataset, please contact:

l.melalkia@univ-soukahras.dz

2. Methodological Information
Data Collection Method:
Data were gathered from meteorological stations located in Sebaa (Adrar, Algeria) and Chenini (Tataouine, Tunisia). The datasets were sourced from the national meteorological agencies and processed to ensure consistency across time periods.

Location Coordinates:

Sebaa, Adrar, Algeria: 28°12′43″N, 0°10′30″W
Chenini, Tataouine, Tunisia: 32°54′37″N, 10°15′44″E
Instruments:
Wind speed was measured using anemometers at 50 meters and 10 meters above ground level. Pressure and temperature were measured using standard meteorological instruments.

Software Used:
The datasets were processed using Python (version 3.9), with libraries such as Pandas for data manipulation and Matplotlib for visualization.

Data Processing:
Missing or incorrect values were identified and removed using interpolation techniques. Outliers were flagged based on statistical thresholds and manually reviewed.

3. Data-Specific Information
Column Headings:

date: Date and time of the measurement (YYYY-MM-DD HH:MM
)
Wind Speed 50M: Wind speed recorded at 50 meters (m/s)
Temperature: Temperature (°C)
Pressure: Atmospheric pressure (Pa)
Wind Speed 10M: Wind speed recorded at 10 meters (m/s)
Units of Measurement:

Wind speed: meters per second (m/s)
Pressure: Pascal (Pa)
Temperature: degrees Celsius (°C)


4. Sharing and Access Information
License:
This dataset is licensed under the Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0).
You are free to share, adapt, and use the dataset for non-commercial purposes, provided proper attribution is given.


