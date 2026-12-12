# AgroTimer

### Intelligent Plant Monitoring and Automated Irrigation System

<p align="center">
  **ARM7 LPC2148 | Embedded C | Keil µVision | Proteus**
</p>

---

## 1. Project Introduction

AgroTimer is an ARM7 LPC2148-based embedded systems project developed to explore intelligent plant-monitoring and irrigation-control concepts.

The system combines sensor interfacing, an LCD display and keypad-based configuration with embedded control logic.

## 2. Project Objectives

- Develop practical knowledge of ARM7 LPC2148 programming.
- Interface soil moisture and temperature sensors.
- Display monitoring information through a 16x2 LCD.
- Implement user interaction through a 4x4 matrix keypad.
- Understand automatic and manual operating modes.
- Explore irrigation scheduling and configurable runtime limits.

## 3. System Architecture

The LPC2148 acts as the central controller. Sensor inputs provide monitoring information, while the keypad allows the user to configure system parameters.

```text
Soil Moisture Sensor ──┐
LM35 Temperature ──────┤
                      ▼
                LPC2148 MCU
                      │
             ┌────────┼─────────┐
             ▼        ▼         ▼
           16x2 LCD  Keypad   LED Indicator
```

*The LED represents the irrigation motor/pump output. No physical water pump is connected.*

## 4. Hardware Components

| Component | Function |
|---|---|
| ARM7 LPC2148 | Main processing and control |
| Soil Moisture Sensor | Soil moisture input |
| LM35 | Temperature sensing |
| 16x2 LCD | System information display |
| 4x4 Matrix Keypad | User input and settings |
| LED Indicator | Irrigation output representation |

## 5. Software and Development Tools

| Tool | Application |
|---|---|
| Keil µVision | Embedded C coding and compilation |
| Proteus Design Suite | Circuit design and simulation |
| Embedded C | Microcontroller programming |

## 6. Functional Capabilities

**Monitoring**
- Soil moisture input monitoring.
- Temperature sensing using LM35.
- LCD-based information display.

**User Interface**
- Keypad-based navigation and configuration.
- Dry-limit configuration.
- Time and schedule settings.
- Maximum runtime setting.

**Control Logic**
- Automatic and manual operating modes.
- Irrigation output status indication.
- Emergency-stop functionality.

*These describe the project's design and intended functionality. The LED indicator does not demonstrate physical water delivery.*

## 7. Repository Structure

```text
AgroTimer-LPC2148/
│
├── Images/
├── Documentation/
├── Keil_Project/
└── Proteus/
    └── AGRO.DSN
```

## 8. Project Gallery

The following photographs document the project setup, sensor interfaces, operating modes and configuration screens.

### 8.1 Hardware Setup

![Project Overview](Images/01-project-overview.jpg)

*Overall project setup.*

![Hardware Connections](Images/02-hardware-connections.jpg)

*Hardware interfacing.*

![Keypad Operation](Images/03-keypad-operation.jpg)

*Keypad operation.*

### 8.2 Sensor Interfacing

![Soil Moisture Sensor Setup](Images/04-soil-moisture-sensor1.jpg)

![Soil Moisture Sensor](Images/05-soil-moisture-sensor.jpg)

![LM35 Temperature Sensor](Images/06-lm35-temperature-sensor.jpg)

### 8.3 Operating Modes

![Automatic Mode OFF](Images/07-automated-mode-off.jpg)

![Automatic Mode ON](Images/08-automated-mode-on.jpg)

![Manual Mode OFF](Images/11-manual-mode-off.jpg)

![Manual Mode ON](Images/12-manual-mode-on.jpg)

### 8.4 System Configuration

![Dry Limit Setting](Images/09-Dry-limit-set.jpg)

![Dry Limit Configuration](Images/10-Dry-limit-set1.jpg)

![Schedule Time](Images/13-schedule-time.jpg)

![Schedule Time Configuration](Images/14-schedule-time-set.jpg)

![Time Setting](Images/15-set-time.jpg)

![Time Setting Interface](Images/16-set-time1.jpg)

### 8.5 Runtime and Emergency Stop

![Maximum Runtime](Images/17-Max-Runtime.jpg)

![Maximum Runtime Setting](Images/18-Max-Runtime-set.jpg)

![Emergency Stop](Images/19-Emergency-stop.jpg)

## 9. Development Workflow

1. Prepare the circuit design in Proteus.
2. Develop the embedded C source code in Keil µVision.
3. Compile the project and review build errors.
4. Prepare the microcontroller program for the target setup.
5. Examine the system interfaces and configuration functions.

## 10. Learning Outcomes

- ARM7 LPC2148 architecture and peripheral programming.
- Embedded C development and debugging.
- GPIO and sensor interfacing.
- LCD and matrix keypad interfacing.
- Control logic and configuration handling.
- Embedded hardware and software integration.

## 11. Scope and Limitations

AgroTimer is a learning-oriented microcontroller prototype focused on plant monitoring and irrigation-control concepts.

The current output indicator is an LED representing the irrigation motor/pump state. A physical pump, water-flow measurement and actual irrigation operation are not included.

## 12. Project Information

| Item | Details |
|---|---|
| Project Name | AgroTimer |
| Controller | ARM7 LPC2148 |
| Programming Language | Embedded C |
| IDE | Keil µVision |
| Circuit Design | Proteus |
| Application Area | Plant Monitoring and Irrigation Control |

---

## 13. Author Details

| Field | Information |
|---|---|
| Author Name | Pavan Teja Gadamsetti |
| GitHub Profile | [@pavantejagadamsetti](https://github.com/pavantejagadamsetti) |
| Project Domain | Embedded Systems |
| Microcontroller | ARM7 LPC2148 |
| Programming Language | Embedded C |

---

<p align="center">
  **AgroTimer — Embedded Systems Learning Project**
</p>