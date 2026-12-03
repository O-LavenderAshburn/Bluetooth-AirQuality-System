# Hardware
 
> **Status: draft schematic. Not reviewed, not laid out, not built.**
> Do not order boards from these files.
 
KiCad project for a custom CO2 monitor board (learning project, developed
alongside the firmware).
 
## In the draft
 
- nRF5340 (aQFN94) with SWD debug header
- USB-C power input, 500 mA fuse (placeholder) and AP2112K-3.3 regulator
- SCD41 CO2 sensor on I2C with 4.7 kΩ pull-ups
- SGP40-D-R4 Volitile Organic Compound Sensor
- VEML7700-TT Optical Ambient Light Sensor
- 
## Known gaps
 
- Uses pre-certified BT40F for the nRF5340
- Current budget and fuse rating not calculated
- No PCB layout, and some footprints not verified against datasheets
