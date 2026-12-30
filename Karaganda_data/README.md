# Karaganda Datasets

Air quality data for Karaganda, Kazakhstan. File formats follow `Almaty_data`.

```bash
Karaganda_data/
├── Kazhydromet/
│   ├── kgm_2024/        # January-December
│   ├── kgm_2025/        # January-December
│   └── kgm_2026/        # January-July
└── open_sensors/
    └── 2026_data/       # August-December
```

## Kazhydromet

- Automatic stations 5, 6 and 8. Records every 20 minutes, local time as given in the source.
- All concentrations are in **mg/m³**. Same columns as the Almaty files, plus `H2S` and `NH3` at the end.
- PM2.5 and PM10: station 5 (until December 2025) and station 8. Station 6 does not measure PM.
- No data for 21-31 May 2024.
- **Use PM from station 8 with caution.** PM2.5 and PM10 are almost identical there, and monthly PM2.5 means never fall below about 0.19 mg/m³ (190 µg/m³), even in summer.
- Values are published as received. A few small negative values (SO2, CO, H2S) are kept.

## Open sensors

- Hourly data, UTC+5, PM in **µg/m³**. Same columns as the Almaty files.
- AirGradient: 4 sensors, 15 August - 29 December 2026, corrected PM2.5 rounded to integers. Three sensors were moved in autumn 2026, so one `id` can have two locations: use `name`, `lat` and `lon`.
- IQAir: 8 sensors, 22 August - 29 December 2026, values validated by IQAir.
- Hours with PM2.5 equal to 0 are not included.
- Hours with PM2.5 above 500 µg/m³ are kept and marked `is_valid = false`. Most of them may be real smog episodes: check before removing.
