# Air Quality Datasets - Kazakhstan / Almaty

Open repository of historical air quality datasets collected from multiple monitoring networks across Kazakhstan.

## Data Coverage

The repository currently includes data for the following cities:

- **Almaty** — historical measurements from Kazhydromet and the Open Sensors network operated by Almaty Air Initiative.
- **Karaganda** — monthly air quality datasets (coming soon).
- **Konaev** — monthly air quality datasets (coming soon).

## Data Sources
- [Kazhydromet](https://www.kazhydromet.kz/en/ecology/ezhemesyachnyy-informacionnyy-byulleten-o-sostoyanii-okruzhayuschey-sredy) - the national environmental monitoring network of Kazakhstan.
- Open sensors - crowdsourced low-cost sensor measurements from the Almaty Air Initiative network and others.

All datasets are distributed in CSV format and are periodically updated as new data becomes available.

## 📊 Data

Depending on the monitoring network and data availability, datasets may include the following pollutants:
* PM2.5
* PM10
* NO₂
* SO₂
* CO
* O₃

## 🗂 Structure

```
kz-open-air-quality-data/
│
├── Almaty_data/
│   ├── Kazhydromet/
│   │   ├── kgm_2024/
│   │   └── kgm_2025/
│   │
│   └── open_sensors/
│       ├── 2019.csv
│       ├── 2020.csv
│       ├── 2021.csv
│       ├── 2022.csv
│       ├── 2023_data/
│       ├── 2024_data/
│       └── 2025_data/
│
├── Karaganda_data/
│   ├── 2025/
│   │   ├── 2025_01.csv
│   │   └── ...
│   └── README.md
│
├── Konaev_data/
│   ├── 2025/
│   │   ├── 2025_01.csv
│   │   └── ...
│   └── README.md
│
└── README.md
```


## 🌍 Almaty Air Initiative 

Explore more:

- 🌐 [Visit Website](https://air.org.kz/en/)  
- 📊 [Explore the Live Air Quality Dashboard](https://dashboard.air.org.kz/)
