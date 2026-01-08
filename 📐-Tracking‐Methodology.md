# Tracking Methodology

This project uses standard orbital mechanics models combined with real-time TLE ingestion.

## Orbital Propagation
- Model: SGP4
- Input: TLE (Epoch-based)

## Calculations
- Position and velocity vectors
- Ground track projection
- Elevation and azimuth for observer locations

## Pass Prediction
- Minimum elevation threshold configurable
- Time window based calculations
- Observer-based visibility

## Integrity Controls
- Epoch drift monitoring
- Anomaly detection in altitude and inclination
