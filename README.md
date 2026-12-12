# AgroTimer

### Intelligent Plant Monitoring and Automated Irrigation System

\<p align="center">
&#x20; \*\*ARM7 LPC2148\&nbsp; | \&nbsp;Embedded C\&nbsp; | \&nbsp;Sensor Interfacing\&nbsp; | \&nbsp;RTC Scheduling\*\*
\</p>

\<p align="center">
&#x20; An embedded systems prototype integrating environmental monitoring, configurable control logic, and irrigation automation concepts.
\</p>

\<p align="center">
&#x20; \<img src="Images/01-project-overview\.jpg" alt="AgroTimer Project Overview" width="88%">
\</p>

\<p align="center">
&#x20; \<i>Microcontroller-Based Plant Monitoring and Irrigation Control Prototype\</i>
\</p>

---

## Project Overview

| Project Attribute    | Specification                      |
| -------------------- | ---------------------------------- |
| Project Name         | AgroTimer                          |
| Project Domain       | Embedded Systems                   |
| Microcontroller      | ARM7 LPC2148                       |
| Programming Language | Embedded C                         |
| Firmware IDE         | Keil µVision                       |
| Circuit Simulation   | Proteus                            |
| Display Interface    | 16x2 LCD                           |
| User Input           | 4x4 Keypad                         |
| Sensor Interfaces    | Soil Moisture Sensor, LM35         |
| Time Management      | RTC                                |
| Operating Modes      | Automatic and Manual               |
| Output Indication    | LED representing pump/motor status |

---

## 01. Executive Summary

AgroTimer is an embedded plant-monitoring and irrigation-control prototype developed around the ARM7 LPC2148 microcontroller.

The system brings together soil-moisture monitoring, temperature sensing, real-time clock functionality, and a keypad-based user interface to demonstrate configurable irrigation-control behaviour.

Embedded C firmware coordinates the connected peripherals, processes available inputs, and presents system information through a 16x2 LCD.

The prototype supports automatic and manual operating modes, configurable soil dry-limit settings, RTC-based scheduling, maximum-runtime configuration, and emergency-stop functionality.

The project focuses on practical embedded engineering concepts, including peripheral interfacing, firmware development, input processing, and microcontroller-based control.

## 02. Engineering Objectives

The primary objective is to develop a microcontroller-based prototype that demonstrates how sensor inputs and user-defined parameters can be used in a configurable plant-monitoring and irrigation-control system.

### Key Objectives

- Monitor soil-moisture conditions.
- Interface an LM35 temperature sensor.
- Develop automatic and manual operating modes.
- Configure soil-moisture dry-limit values.
- Implement RTC-based scheduling functionality.
- Provide maximum-runtime configuration.
- Display system status and information on an LCD.
- Accept user commands through a keypad.
- Include an emergency-stop control mechanism.

---

## 03. System Architecture

The LPC2148 acts as the central controller, coordinating sensor inputs, user-interface peripherals, time-related functionality, and the output indicator.

### Functional Architecture

```text
                 INPUT LAYER
        +--------------------------+
        |                          |
        v                          v
+-------------------+     +----------------+
| Soil Moisture     |     | LM35           |
| Sensor            |     | Temperature    |
+---------+---------+     +--------+-------+
          |                        |
          +-----------+------------+
                      |
                      v
             +------------------+
             |                  |
             |   ARM7 LPC2148   |
             |  Central Control |
             |                  |
             +--------+---------+
                      |
          +-----------+------------+
          |           |            |
          v           v            v
      +-------+   +--------+   +---------+
      |  LCD  |   | Keypad |   |   RTC   |
      | 16x2  |   |  4x4   |   |         |
      +-------+   +--------+   +---------+
                      |
                      v
              +---------------+
              | Control Logic |
              +-------+-------+
                      |
             +--------+---------+
             |                  |
             v                  v
       Pump Status LED    Emergency Stop
```

*This is a functional block diagram, not a pin-level circuit schematic.*

### System Data Flow

1. Sensor interfaces provide soil and temperature inputs.
2. The LPC2148 processes the available input information.
3. The keypad provides user commands and configuration values.
4. RTC functionality supports time-based operation.
5. Control logic evaluates the selected operating mode.
6. The LCD displays relevant information and system status.
7. The LED indicates the simulated pump/motor operating state.

---

## 04. Hardware Architecture

| Component            | Function                            |
| -------------------- | ----------------------------------- |
| ARM7 LPC2148         | Main processing and control unit    |
| Soil Moisture Sensor | Soil-condition input                |
| LM35 Sensor          | Temperature input                   |
| 16x2 LCD             | User information and status display |
| 4x4 Keypad           | User commands and configuration     |
| RTC                  | Timekeeping and scheduled operation |
| LED                  | Pump/motor state indication         |

### ARM7 LPC2148 Controller

The LPC2148 executes the embedded firmware and manages the system's peripheral interfaces and control operations.

### Sensor Interfaces

**Soil Moisture Sensor**

Provides soil-condition information used by the programmed threshold-based control logic.

**LM35 Temperature Sensor**

Provides temperature-related input for monitoring through the microcontroller interface.

### User Interface

**16x2 LCD:** Displays system readings, operating modes, and configuration information.

**4x4 Keypad:** Provides a way to select modes and enter system parameters.

---

## 05. Firmware Design

The firmware is developed in Embedded C using Keil µVision.

The application contains functional areas responsible for interfacing, input handling, configuration, and control.

| Functional Module      | Responsibility                            |
| ---------------------- | ----------------------------------------- |
| GPIO Management        | Digital input/output operations           |
| LCD Driver             | LCD initialization and display operations |
| Keypad Driver          | Key scanning and command processing       |
| Sensor Interface       | Sensor input acquisition                  |
| Temperature Monitoring | LM35-related input processing             |
| Automatic Control      | Soil-threshold-based control logic        |
| Manual Control         | User-command-based operation              |
| RTC Interface          | Timekeeping and scheduling                |
| Configuration Handling | Dry-limit and runtime settings            |
| Emergency Stop         | Stop-control handling                     |

*These are functional module descriptions; they do not imply specific source filenames.*

---

## 06. Operating Modes and System Features

### 6.1 Automatic Mode

Automatic mode uses soil-moisture information and the configured dry-limit setting to determine the pump-indicator state according to the implemented control logic.

### 6.2 Manual Mode

Manual mode allows the user to control the operating state through keypad commands.

### 6.3 Soil Dry-Limit Configuration

A configurable dry-limit value is provided for threshold-based automatic operation.

### 6.4 Temperature Monitoring

The LM35 interface supports temperature-related monitoring.

### 6.5 RTC-Based Scheduling

RTC functionality supports time configuration and scheduled operating behaviour.

### 6.6 Maximum Runtime

The system provides a configurable maximum-runtime setting for operating-duration control.

### 6.7 Emergency Stop

An emergency-stop facility provides a user-triggered stop mechanism.

### 6.8 LCD and Keypad Interaction

The LCD and keypad provide the primary interface for monitoring, configuration, and system operation.

---

## 07. System Operating Workflow

```text
          POWER ON
              |
              v
      INITIALIZE LPC2148
              |
              v
    INITIALIZE PERIPHERALS
              |
              v
      READ SENSOR INPUTS
              |
              v
       UPDATE LCD DISPLAY
              |
              v
       SELECT OPERATING MODE
              |
        +-----+------+
        |            |
        v            v
    AUTOMATIC      MANUAL
      MODE          MODE
        |            |
        v            v
   CHECK SOIL     PROCESS USER
   DRY LIMIT       COMMANDS
        |            |
        +-----+------+
              |
              v
      CHECK CONFIGURATION
       AND SCHEDULE LOGIC
              |
              v
       UPDATE LED OUTPUT
              |
              v
       CHECK STOP COMMAND
              |
              v
       CONTINUE MONITORING
```

*Conceptual representation of the system's operating sequence.*

---

## 08. Implementation Gallery

The following gallery documents the project setup, hardware connections, sensor interfaces, operating modes, and user-configurable features.

### 8.1 Project Overview and Hardware Setup







### 8.2 Sensor Interfacing







### 8.3 Automatic Mode





### 8.4 Soil Dry-Limit Configuration





### 8.5 Manual Mode





### 8.6 RTC and Scheduling









### 8.7 Maximum Runtime Configuration





### 8.8 Emergency Stop



---

## 09. Development Environment

### Keil µVision

Used for:

- Embedded C firmware development.
- LPC2148 project configuration.
- Source-code compilation.
- Firmware output generation.

### Proteus

Used for:

- Circuit design.
- Peripheral and component interfacing.
- Microcontroller-based simulation.
- Observing display and output-indicator behaviour.

### Development Workflow

```text
       Embedded C Source Code
                 |
                 v
            Keil µVision
                 |
                 v
          Firmware Build
                 |
                 v
          Proteus Design
                 |
                 v
       Simulation and Testing
```

---

## 10. Verification and Test Observations

The following functional areas are included in the project's verification and observation process.

| Verification Area       | Observation Focus                      |
| ----------------------- | -------------------------------------- |
| LCD Interface           | Display initialization and information |
| Keypad Interface        | Key input and configuration            |
| Soil Moisture Sensor    | Soil-condition input                   |
| LM35 Interface          | Temperature-related input              |
| Automatic Mode          | Threshold-based control behaviour      |
| Manual Mode             | Keypad-controlled operation            |
| Dry-Limit Configuration | User-defined threshold                 |
| RTC Scheduling          | Time configuration                     |
| Maximum Runtime         | Runtime configuration                  |
| Emergency Stop          | Stop-control response                  |

The project gallery provides visual references for the displayed operating states and configuration screens.

No unsupported sensor-accuracy figures, calibration results, response-time measurements, or field-irrigation performance claims are made.

---

## 11. Repository Structure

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
│   └── Project documentation (.docx)
│
├── Keil_Project/
│   └── Keil firmware and project files
│
├── Proteus/
│   └── Proteus circuit and simulation files
│
├── .gitignore
└── README.md
```

---

## 12. Technical Limitations

- The LED is used as an indicator representing the pump/motor state.
- A physical water pump is not connected to the prototype.
- Actual water delivery and irrigation performance have not been demonstrated.
- Sensor readings and accuracy depend on sensor characteristics, interfacing, and calibration.
- Practical field deployment would require additional hardware integration and validation.

---

## 13. Future Development Opportunities

The prototype can be extended with additional engineering features:

- Physical pump integration using a suitable driver circuit.
- Wireless communication for remote monitoring.
- Mobile application-based configuration.
- Sensor-data logging and historical analysis.
- Improved sensor calibration and validation.
- Cloud-connected monitoring.
- Field testing with a complete irrigation installation.

---

## 14. Engineering Outcomes

AgroTimer provides practical experience with the integration of an ARM7 microcontroller, embedded firmware, sensors, and user-interface peripherals.

The project demonstrates work involving:

- ARM7 LPC2148 microcontroller programming.
- Embedded C development.
- GPIO and peripheral interfacing.
- LCD and keypad communication.
- Sensor-input monitoring.
- RTC-based scheduling concepts.
- Configurable control logic.
- Keil firmware development and Proteus simulation.

It serves as a foundation for further exploration of embedded monitoring and automation systems.

---

## 15. Author

**Pavan Teja Gadamsetti**

Embedded Systems Project

**Project:** AgroTimer – Intelligent Plant Monitoring and Automated Irrigation System

**Domain:** Embedded Systems

**Microcontroller:** ARM7 LPC2148

**Programming Language:** Embedded C

**Development Tools:** Keil µVision and Proteus

**GitHub Profile:** [@pavantejagadamsetti](https://github.com/pavantejagadamsetti)

**Project Repository:** [AgroTimer-LPC2148](https://github.com/pavantejagadamsetti/AgroTimer-LPC2148)

---

\<p align="center">   \*\*AgroTimer\*\*   \<br>   Intelligent Plant Monitoring and Automated Irrigation System   \<br>   \<i>ARM7 LPC2148 | Embedded C | Embedded Systems\</i> \</p>
