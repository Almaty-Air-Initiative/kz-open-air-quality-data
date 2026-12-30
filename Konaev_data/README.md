# Konaev Datasets

Air quality data for Konaev (formerly Kapshagay), Almaty Region, Kazakhstan. File format follows `Almaty_data`.

```bash
Konaev_data/
└── open_sensors/
    └── 2026_data/       # December
```

## Open sensors

- Hourly data, UTC+5, PM2.5 in **µg/m³**. Same columns as the Almaty files.
- IQAir: 1 low-cost sensor ("Konaev,3 dis."), 9 - 29 December 2026, values validated by IQAir. PM10 and NO2 are not measured.
- One sensor and three weeks of data: do not treat it as a city or yearly average.
