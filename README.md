# ESP32-S3 Development Board

A custom 4-layer ESP32-S3-WROOM-1 development board
<p align="center">
  <img src="images/3d-isometric.png" alt="3D Isometric Render" width="540" />
</p>

## Highlights

- **MCU:** ESP32-S3-WROOM-1 (`U2`)
- **PCB:** 4-layer FR4, 1.6 mm thickness, 41.5 × 62.5 mm 
- **USB & Protection:** USB-C 2.0 receptacle (`J1`) with 5.1 kΩ CC pull-downs (`R4`, `R5`) and `USBLC6-2SC6` ESD protection (`U1`)
- **Power:** `LD1117S33TR` 3.3V LDO regulator (`U3`) with power indicator LED (`D1`)
- **Controls & I/O:** Dedicated `EN` (reset) and `BOOT` (`IO0`) push buttons (`SW1`, `SW2`), plus dual 1×20 2.54 mm pin headers (`J2`, `J3`)

## 3D Views

| Top | Bottom |
| :---: | :---: |
| <img src="images/3d-top.png" alt="3D Top View" width="380" /> | <img src="images/3d-bottom.png" alt="3D Bottom View" width="380" /> |

## Schematic

<p align="center">
  <img src="images/schematic.png" alt="Schematic" width="100%" />
</p>

Full vector PDF: [`images/schematic.pdf`](images/schematic.pdf)

## PCB Layers

| L1 — Top Signal & GND | L2 — Ground Plane  |
| :---: | :---: |
| <img src="images/layer-f-cu.png" alt="Top Copper Layer F.Cu" width="380" /> | <img src="images/layer-in1-cu.png" alt="Inner Layer 1 In1.Cu GND Plane" width="380" /> |

| L3 — Power Plane | L4 — Bottom Signal & GND |
| :---: | :---: |
| <img src="images/layer-in2-cu.png" alt="Inner Layer 2 In2.Cu +3.3V Plane" width="380" /> | <img src="images/layer-b-cu.png" alt="Bottom Copper Layer B.Cu" width="380" /> |

