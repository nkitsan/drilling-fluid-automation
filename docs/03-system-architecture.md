# 03 System Architecture

## 1. Introduction

This document describes the high-level architecture of the Drilling Fluid Management and Automation System.

The system is divided into four main layers:

1. Field devices and process simulation.
2. PLC control system.
3. Human-Machine Interface (HMI).
4. External monitoring application.

The architecture is designed to separate process control, operator interaction, and external software integration.

## 2. Architecture Overview

### 2.1 Field Devices and Process Simulation

This layer represents the physical process.

It includes:

- Tank level transmitters.
- Flow transmitter.
- Pump.
- Control valves.
- Simulated process behavior.

In the initial implementation, all field devices will be simulated using software variables.

### 2.2 PLC Control System

Technology: CODESYS

The PLC is responsible for:

- Reading process measurements.
- Validating operator requests.
- Executing transfer sequences.
- Controlling pump and valve commands.
- Monitoring equipment feedback.
- Detecting abnormal conditions.
- Managing process alarms.

The PLC application will use IEC 61131-3 Structured Text.

### 2.3 Human-Machine Interface

Technology: CODESYS Visualization

The HMI provides the operator interface.

Its responsibilities include:

- Displaying tank levels.
- Displaying pump and valve status.
- Allowing transfer requests.
- Displaying transfer progress.
- Displaying alarms and process information.

The HMI sends requests to the PLC. The PLC validates and executes those requests.

### 2.4 External Monitoring Application

Technology: C# / .NET

The external application will provide additional monitoring capabilities.

Its responsibilities include:

- Connecting to the PLC through OPC UA.
- Reading selected process variables.
- Displaying tank levels and equipment status.
- Displaying transfer information.
- Handling communication errors.

The external application will initially be read-only and will not control the process.

## 3. Communication Architecture

### PLC and Field Devices

The PLC exchanges process signals with the field devices.

In the initial simulation, these signals are represented by software variables.

In a physical installation, they would be mapped to appropriate PLC input and output modules.

### PLC and HMI

The HMI communicates with the PLC application to:

- Read process data.
- Display equipment status.
- Send operator requests.
- Display alarms.

### PLC and .NET Application

The external application communicates with the PLC using OPC UA.

The initial implementation will use read-only process data.

## 4. Logical Software Structure

The PLC application will eventually be organized into these modules:

- TankManagement
- PumpManagement
- ValveManagement
- TransferManagement
- AlarmManagement
- ProcessSimulation

The HMI will contain:

- ProcessOverview
- TankDetails
- EquipmentStatus
- TransferControl
- AlarmOverview

The .NET application will contain:

- PlcClient
- ProcessData
- MonitoringDashboard
- CommunicationDiagnostics

## 5. Technology Stack

| Layer | Technology |
|---|---|
| PLC development | CODESYS |
| PLC programming | IEC 61131-3 Structured Text |
| HMI | CODESYS Visualization |
| Communication | OPC UA |
| External application | C# / .NET |
| Version control | Git / GitHub |

## 6. Design Principles

The system will follow these principles:

- Separation of responsibilities.
- Modular and reusable PLC code.
- Clear interfaces between components.
- Centralized process control in the PLC.
- Predictable handling of communication failures.
- Testable and maintainable software.
- Documented requirements and interfaces.

## 7. Safety and Limitations

This architecture is intended for an educational simulation.

A real industrial implementation requires validated hardware and software architecture, appropriate safety systems, cybersecurity measures, and qualified engineering.

Safety-related functions must not depend on the HMI or external monitoring application.

## 8. Document Status

Version: 1.0

Status: Initial draft

Project: Drilling Fluid Management and Automation System