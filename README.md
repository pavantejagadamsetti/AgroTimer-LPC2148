# AgroTimer
### Intelligent Plant Monitoring and Automated Irrigation System

<p align="center">
  <img src="./Images/01-project-overview.jpg" alt="AgroTimer Project Banner" width="90%">
</p>

<p align="center">
  <strong>ARM7 LPC2148 &nbsp;|&nbsp; Embedded C &nbsp;|&nbsp; Sensor Interfacing &nbsp;|&nbsp; Proteus</strong>
</p>

<p align="center">
  A microcontroller-based prototype for plant monitoring and configurable irrigation control.
</p>

---

## Project at a Glance

| Category | Implementation |
|---|---|
| Project | AgroTimer |
| Controller | ARM7 LPC2148 |
| Firmware | Embedded C |
| IDE | Keil µVision |
| Simulation | Proteus |
| Display | 16x2 LCD |
| Input | 4x4 Keypad |
| Sensors | Soil Moisture Sensor, LM35 |
| Timekeeping | RTC |
| Operating Modes | Automatic / Manual |
| Output Indicator | LED representing pump status |

## About the Project

AgroTimer demonstrates an embedded approach to plant-condition monitoring and irrigation control.

Built around the ARM7 LPC2148, the prototype integrates soil-moisture input, temperature monitoring, RTC-based scheduling, and keypad-driven configuration.

The firmware coordinates these interfaces and provides configurable operating features through a 16x2 LCD.

**Core capabilities**
- Soil-moisture monitoring and configurable dry limit.
- Automatic and manual operating modes.
- LM35 temperature interface.
- RTC-based time and schedule configuration.
- Maximum-runtime setting.
- Keypad-based user interaction.
- Emergency-stop functionality.

---

## System Architecture

```mermaid
flowchart TB
    A[Soil Moisture Sensor] --> M[ARM7 LPC2148]
    B[LM35 Temperature Sensor] --> M
    C[4x4 Keypad] --> M
    D[RTC] <--> M
    M --> E[16x2 LCD]
    M --> F[Control Logic]
    F --> G[LED Pump Status Indicator]
    C --> H[Emergency Stop Command]
    H --> F
```

*Functional architecture of the prototype. This is not a pin-level wiring diagram.*

## Hardware and Interface Design

| Component | Purpose |
|---|---|
| LPC2148 | Central processing and control |
| Soil Moisture Sensor | Soil-condition input |
| LM35 | Temperature-related input |
| 16x2 LCD | System information and status |
| 4x4 Keypad | User commands and settings |
| RTC | Timekeeping and scheduling |
| LED | Simulated pump/motor status |

## Firmware Features

| Module | Function |
|---|---|
| GPIO | Digital input/output handling |
| LCD Driver | Display initialization and output |
| Keypad Driver | Key scanning and command input |
| Sensor Interface | Sensor input acquisition |
| Temperature Monitoring | LM35 input processing |
| Automatic Control | Soil-threshold-based operation |
| Manual Control | Keypad-controlled operation |
| RTC | Time and schedule functionality |
| Configuration | Dry limit and maximum runtime |
| Emergency Stop | User-triggered stop control |

## Operating Concept

**Automatic Mode**

Uses soil-moisture information and the configured dry-limit value to determine the pump-indicator state according to the implemented control logic.

**Manual Mode**

Allows user-controlled operation through keypad commands.

**Configuration and Safety Functions**

Supports dry-limit adjustment, RTC scheduling, maximum-runtime configuration, and emergency-stop handling.

---

## Project Implementation Gallery

The following photographs are stored in the repository's `Images` folder. They document the actual project setup and operating screens.

### 01 — Hardware and System Setup

<table>
  <tr>
    <td width="50%">
      <img src="./Images/01-project-overview.jpg" alt="Project Overview" width="100%">
      <p align="center"><strong>Project Overview</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/02-hardware-connections.jpg" alt="Hardware Connections" width="100%">
      <p align="center"><strong>Hardware Connections</strong></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="./Images/03-keypad-operation.jpg" alt="Keypad Operation" width="70%">
      <p align="center"><strong>Keypad Operation</strong></p>
    </td>
  </tr>
</table>

### 02 — Sensor Interfacing

<table>
  <tr>
    <td width="50%">
      <img src="./Images/04-soil-moisture-sensor1.jpg" alt="Soil Moisture Sensor Setup" width="100%">
      <p align="center"><strong>Soil Moisture Sensor</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/05-soil-moisture-sensor.jpg" alt="Soil Moisture Sensor Interface" width="100%">
      <p align="center"><strong>Sensor Interface</strong></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="./Images/06-lm35-temperature-sensor.jpg" alt="LM35 Temperature Sensor" width="70%">
      <p align="center"><strong>LM35 Temperature Interface</strong></p>
    </td>
  </tr>
</table>

### 03 — Automatic Operation

<table>
  <tr>
    <td width="50%">
      <img src="./Images/07-automated-mode-off.jpg" alt="Automatic Mode Off" width="100%">
      <p align="center"><strong>Automatic Mode — OFF</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/08-automated-mode-on.jpg" alt="Automatic Mode On" width="100%">
      <p align="center"><strong>Automatic Mode — ON</strong></p>
    </td>
  </tr>
</table>

### 04 — Dry-Limit Configuration

<table>
  <tr>
    <td width="50%">
      <img src="./Images/09-Dry-limit-set.jpg" alt="Dry Limit Setting" width="100%">
      <p align="center"><strong>Dry-Limit Setting</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/10-Dry-limit-set1.jpg" alt="Configured Dry Limit" width="100%">
      <p align="center"><strong>Configured Value</strong></p>
    </td>
  </tr>
</table>

### 05 — Manual Operation

<table>
  <tr>
    <td width="50%">
      <img src="./Images/11-manual-mode-off.jpg" alt="Manual Mode Off" width="100%">
      <p align="center"><strong>Manual Mode — OFF</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/12-manual-mode-on.jpg" alt="Manual Mode On" width="100%">
      <p align="center"><strong>Manual Mode — ON</strong></p>
    </td>
  </tr>
</table>

### 06 — RTC and Schedule Configuration

<table>
  <tr>
    <td width="50%">
      <img src="./Images/13-schedule-time.jpg" alt="Schedule Time" width="100%">
      <p align="center"><strong>Schedule Configuration</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/14-schedule-time-set.jpg" alt="Schedule Time Set" width="100%">
      <p align="center"><strong>Configured Schedule</strong></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./Images/15-set-time.jpg" alt="Set Time" width="100%">
      <p align="center"><strong>Time Setting</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/16-set-time1.jpg" alt="Configured Time" width="100%">
      <p align="center"><strong>Configured Time</strong></p>
    </td>
  </tr>
</table>

### 07 — Maximum Runtime

<table>
  <tr>
    <td width="50%">
      <img src="./Images/17-Max-Runtime.jpg" alt="Maximum Runtime Setting" width="100%">
      <p align="center"><strong>Maximum Runtime</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/18-Max-Runtime-set.jpg" alt="Maximum Runtime Configured" width="100%">
      <p align="center"><strong>Configured Runtime</strong></p>
    </td>
  </tr>
</table>

### 08 — Emergency Stop

<p align="center">
  <img src="./Images/19-Emergency-stop.jpg" alt="Emergency Stop" width="75%">
</p>

<p align="center"><strong>Emergency Stop Interface</strong></p>

---

## Development Workflow

```mermaid
flowchart LR
    A[Embedded C Development] --> B[Keil µVision]
    B --> C[Firmware Build]
    C --> D[Proteus Circuit]
    D --> E[Simulation]
    E --> F[Functional Observation]
```

### Development Tools

- **Keil µVision:** Firmware development, LPC2148 project configuration, and compilation.
- **Proteus:** Circuit design, peripheral interfacing, and simulation.

## Functional Verification

| Area | Observation Focus |
|---|---|
| LCD | Display and status information |
| Keypad | User input and configuration |
| Soil Sensor | Sensor input monitoring |
| LM35 | Temperature-related input |
| Automatic Mode | Threshold-based behaviour |
| Manual Mode | Keypad-based operation |
| RTC | Time configuration |
| Dry Limit | Threshold configuration |
| Maximum Runtime | Runtime configuration |
| Emergency Stop | Stop-control behaviour |

These are the functional areas represented in the implementation. No unmeasured accuracy, calibration, response-time, or field-performance figures are claimed.

## Repository Structure

```text
AgroTimer-LPC2148/
│
├── Images/
│   ├── 01-project-overview.jpg
│   ├── 02-hardware-connections.jpg
│   ├── 03-keypad-operation.jpg
│   ├── 04-soil-moisture-sensor1.jpg
│   ├── 05-soil-moisture-sensor.jpg
│   ├── 06-lm35-temperature-sensor.jpg
│   ├── 07-automated-mode-off.jpg
│   ├── 08-automated-mode-on.jpg
│   ├── 09-Dry-limit-set.jpg
│   ├── 10-Dry-limit-set1.jpg
│   ├── 11-manual-mode-off.jpg
│   ├── 12-manual-mode-on.jpg
│   ├── 13-schedule-time.jpg
│   ├── 14-schedule-time-set.jpg
│   ├── 15-set-time.jpg
│   ├── 16-set-time1.jpg
│   ├── 17-Max-Runtime.jpg
│   ├── 18-Max-Runtime-set.jpg
│   └── 19-Emergency-stop.jpg
│
├── Documentation/
├── Keil_Project/
├── Proteus/
├── .gitignore
└── README.md
```

## Technical Limitations

- The LED represents the pump/motor operating state.
- A physical water pump is not connected.
- Actual water delivery and irrigation performance have not been demonstrated.
- Sensor accuracy depends on sensor characteristics, interfacing, and calibration.
- Practical deployment requires additional hardware integration and validation.

## Future Enhancements

- Physical pump integration through a suitable driver circuit.
- Wireless monitoring and remote configuration.
- Mobile application interface.
- Sensor-data logging and analysis.
- Improved sensor calibration.
- Cloud-connected monitoring.
- Field testing with a complete irrigation installation.

---

## Author

**Pavan Teja Gadamsetti**

Embedded Systems | ARM7 LPC2148 | Embedded C

GitHub: [@pavantejagadamsetti](https://github.com/pavantejagadamsetti)

Project: [AgroTimer-LPC2148](https://github.com/pavantejagadamsetti/AgroTimer-LPC2148)

---

<p align="center">
  <strong>AgroTimer</strong><br>
  Intelligent Plant Monitoring and Automated Irrigation System<br>
  <i>Designed around embedded monitoring and configurable control.</i>
</p>