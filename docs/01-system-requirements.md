# 01 System Requirements

## 1. Purpose

This document defines the functional and non-functional requirements for the Drilling Fluid Management and Automation System.

The system is an educational simulation designed to demonstrate industrial automation concepts relevant to drilling fluid operations.

## 2. System Scope

The initial system will simulate:

- Two drilling fluid storage tanks.
- One fluid transfer pump.
- Two electrically controlled valves.
- Tank level measurements.
- Fluid flow measurement.
- Automated fluid transfer.
- Equipment monitoring and alarm handling.
- An operator HMI.
- Communication with an external C#/.NET application.

## 3. Functional Requirements

### 3.1 Tank Monitoring

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | The system shall monitor the level of Tank A. | High |
| FR-002 | The system shall monitor the level of Tank B. | High |
| FR-003 | The system shall represent tank levels as percentages from 0% to 100%. | High |
| FR-004 | The system shall detect low-level conditions. | High |
| FR-005 | The system shall detect high-level conditions. | High |

### 3.2 Pump and Valve Control

| ID | Requirement | Priority |
|---|---|---|
| FR-006 | The system shall monitor pump operating status. | High |
| FR-007 | The system shall provide a simulated pump start command. | High |
| FR-008 | The system shall provide a simulated pump stop command. | High |
| FR-009 | The system shall monitor valve positions. | High |
| FR-010 | The system shall provide simulated valve open and close commands. | High |

### 3.3 Fluid Transfer

| ID | Requirement | Priority |
|---|---|---|
| FR-011 | The operator shall be able to request fluid transfer from Tank A to Tank B. | High |
| FR-012 | The system shall validate operating conditions before starting a transfer. | High |
| FR-013 | The system shall execute the transfer sequence automatically after validation. | High |
| FR-014 | The system shall monitor transferred fluid quantity. | High |
| FR-015 | The system shall stop the transfer when the requested quantity is reached. | High |
| FR-016 | The system shall allow an operator to request a normal stop. | High |

### 3.4 Alarm Management

| ID | Requirement | Priority |
|---|---|---|
| FR-017 | The system shall generate alarms for abnormal tank levels. | High |
| FR-018 | The system shall detect simulated pump faults. | High |
| FR-019 | The system shall detect simulated sensor failures. | Medium |
| FR-020 | The system shall display active alarms on the HMI. | High |
| FR-021 | The operator shall be able to acknowledge alarms. | Medium |

### 3.5 HMI and Software Integration

| ID | Requirement | Priority |
|---|---|---|
| FR-022 | The HMI shall display tank levels and equipment status. | High |
| FR-023 | The HMI shall allow authorized operator commands. | High |
| FR-024 | The HMI shall display active alarms and transfer status. | High |
| FR-025 | The PLC shall expose selected process data to an external application. | Medium |
| FR-026 | The C#/.NET application shall monitor process data. | Medium |

## 4. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-001 | PLC code shall be modular and reusable. |
| NFR-002 | The system shall use IEC 61131-3 Structured Text for the initial PLC implementation. |
| NFR-003 | The system shall provide clear equipment and process status information. |
| NFR-004 | The system shall handle simulated sensor and communication failures predictably. |
| NFR-005 | The source code shall be managed using Git. |
| NFR-006 | Requirements, architecture, implementation, and tests shall be documented. |
| NFR-007 | The application shall support repeatable testing in a simulated environment. |

## 5. Initial Operating Constraints

For the initial simulation:

- Tank levels shall be represented as percentages.
- Tank level values shall remain within the range of 0% to 100%.
- Transfer shall not start if the source tank does not contain sufficient fluid.
- Transfer shall not start if the destination tank lacks sufficient capacity.
- Transfer shall not start if a required equipment condition is invalid.
- An abnormal condition during transfer shall cause the sequence to enter an appropriate stopped or fault state.

Exact thresholds, timeouts, and operating limits will be defined during detailed design and testing.

## 6. Assumptions and Limitations

- The initial implementation uses simulated sensors and actuators.
- Physical PLC hardware is not required for the initial development.
- The initial process consists of two tanks and one transfer route.
- The system is educational and is not approved for real industrial operation.
- Safety-related functions for real equipment require independent, properly engineered safety systems.

## 7. Future Extensions

Potential future features include:

- Additional storage and mixing tanks.
- Multiple pumps and transfer routes.
- Pressure and temperature monitoring.
- More advanced alarm management.
- Historical process trends.
- OPC UA integration.
- A more advanced C#/.NET monitoring application.

## 8. Document Status

Version: 1.0  
Status: Initial draft  
Project: Drilling Fluid Management and Automation System