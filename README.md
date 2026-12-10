# MKS TinyBee Stepper Driver Support

This breakout board solves the external stepper driver compatibility issue on the **MKS TinyBee v1.0** controller board.

The MKS TinyBee outputs **3.3V** step/direction logic signals, while many industrial external stepper drivers (such as the **DM542T**) require **5V** logic levels to trigger reliably. This board uses two **SN74AHCT1G125DBVR** bus buffer ICs to level-shift the 3.3V `STEP/PUL` and `DIR` signals up to 5V before routing them to the external driver.

## Power Supply Options
The **5V** input (`DC - IN`) can be powered from either:
* An external power supply paired with a 5V DC-DC step-down (buck) converter.
* A dedicated **5V** pin from an unused header or driver slot on the MKS TinyBee.

## Pinout & Wiring Guide

### 1. Power Input (`DC - IN`)

| Pin | Label | Description |
| :--- | :--- | :--- |
| **1** | `+` | **+5V DC** power supply input (powers the buffer ICs) |
| **2** | `-` | **GND** (must share a common ground with the MKS TinyBee) |

### 2. Controller Input (From MKS TinyBee)

| Pin | Label | Description |
| :--- | :--- | :--- |
| **1** | `STP` | 3.3V `STEP` signal from MKS TinyBee axis header |
| **2** | `DIR` | 3.3V `DIR` signal from MKS TinyBee axis header |
| **3** | `GND` | Signal ground reference from MKS TinyBee |

### 3. Driver Output (To External Stepper Driver, e.g., DM542T)

| Pin | Label | Description |
| :--- | :--- | :--- |
| **1** | `GND` | Connects to `PUL-` and `DIR-` on the external driver (Common Cathode wiring) |
| **2** | `DIR` | 5V `DIR+` output signal to the external driver |
| **3** | `PUL` | 5V `PUL+` output signal to the external driver |

## Bill of Materials (BOM)

| Qty | Component | Value / Part Number | Package / Footprint | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **2** | Bus Buffer IC | `SN74AHCT1G125DBVR` | `DBV5` (SOT-23-5) | 3.3V to 5V level-shifting buffer |
| **1** | Bulk Capacitor | `10µF` | SMD | +5V power rail input filtering |
| **2** | Decoupling Capacitor | `100nF` (0.1µF) | SMD | Local decoupling near IC `VCC` pins |
| **1** | 2-Pin Screw Terminal | M3 Screw Terminal (5.08mm pitch) | Through-Hole | `DC - IN` power connector |
| **2** | 3-Pin Screw Terminal | M3 Screw Terminal (5.08mm pitch) | Through-Hole | `STP/DIR` input & `PUL/DIR` output |

## Schematic
![Schematic](./imgs/pcb_schematic.png)

## PCB Layout & 3D Render
![PCB View](./imgs/pcb_footprint.png)

![3D Render](./imgs/pcb_image.png)

## License & Usage
Feel free to use, modify, and manufacture this design for your own projects. Please credit the original author: [Ahmed Sallam](https://github.com/sallam-ahmed).
