# Hardware
 
> **Status: draft schematic. Not reviewed, not laid out, not built.**
> Do not order boards from these files.
 
KiCad project for a custom CO2 monitor board (learning project, developed
alongside the firmware).
 
## In the draft
 
- nRF5340 (aQFN94) with SWD debug header
- SCD41 CO2 sensor on I2C with 4.7 kΩ pull-ups
- USB-C power input, 500 mA fuse (placeholder) and AP2112K-3.3 regulator
## Known gaps
 
- nRF5340 support circuit (decoupling, crystal, antenna) not yet checked
  against Nordic's reference design
- Current budget and fuse rating not calculated
- No PCB layout, and footprints not verified against datasheets
- Considering a pre-certified module (e.g. Raytac MDBT53) instead of the
  bare chip
