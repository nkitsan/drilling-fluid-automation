# 02 Process Description

## 1. Introduction

This document describes the industrial process simulated by the Drilling Fluid Management and Automation System.

The system represents a simplified drilling fluid storage and transfer process.

Its purpose is to demonstrate how PLC automation controls equipment and monitors process conditions.

## 2. Process Overview

The initial process consists of two storage tanks connected through a transfer pipeline.

Tank TK-101 acts as the source tank.

Tank TK-102 acts as the destination tank.

Pump P-101 moves drilling fluid from the source tank to the destination tank.

Two control valves regulate the transfer path.

The PLC monitors the process and controls the equipment.

## 3. Equipment Description

| Tag | Equipment | Description |
|---|---|---|
| TK-101 | Source tank | Stores drilling fluid before transfer. |
| TK-102 | Destination tank | Receives transferred drilling fluid. |
| P-101 | Transfer pump | Moves fluid between tanks. |
| XV-101 | Source valve | Controls flow from the source tank. |
| XV-102 | Destination valve | Controls flow into the destination tank. |
| LT-101 | Level transmitter | Measures the level in TK-101. |
| LT-102 | Level transmitter | Measures the level in TK-102. |
| FT-101 | Flow transmitter | Measures transfer flow rate. |

## 4. Normal Process Operation

The transfer process follows these general steps:

1. The operator requests a transfer through the HMI.
2. The PLC validates the transfer request.
3. The PLC checks source tank availability.
4. The PLC checks destination tank capacity.
5. The PLC verifies required equipment conditions.
6. The PLC commands the required valves to open.
7. Valve feedback is checked.
8. The PLC starts the transfer pump.
9. The PLC monitors flow rate and tank levels.
10. The transfer stops when the target quantity is reached or an appropriate stop condition occurs.
11. The pump is stopped and the valves are commanded to their defined final positions.
12. The transfer result is reported to the HMI.

## 5. Process Measurements

### 5.1 Tank Level

Tank levels are measured using level transmitters.

For the initial simulation, levels are represented as percentages:

- 0% represents an empty tank.
- 50% represents half capacity.
- 100% represents a full tank.

### 5.2 Flow Rate

The flow transmitter measures the amount of fluid passing through the transfer pipeline per unit of time.

The initial simulation will use liters per minute (L/min).

### 5.3 Transferred Quantity

The PLC calculates transferred quantity by accumulating measured flow over time.

The target quantity is entered by the operator.

## 6. Abnormal Process Conditions

The system shall simulate and handle the following conditions:

- Source tank level too low.
- Destination tank level too high.
- Pump fault.
- Valve feedback failure.
- No flow detected during an active transfer.
- Abnormal sensor readings.
- Operator stop request.

Each condition will have defined detection and response behavior during detailed PLC design.

## 7. Automation Responsibilities

### PLC

- Read process measurements.
- Validate operating conditions.
- Execute transfer sequences.
- Control pump and valve commands.
- Monitor equipment feedback.
- Generate alarms and process status.

### HMI

- Display tank levels.
- Display pump and valve status.
- Allow operator transfer requests.
- Display transfer progress.
- Display active alarms.

### C#/.NET Monitoring Application

- Read selected PLC process data.
- Display process information.
- Support external monitoring and diagnostics.

## 8. Process Limitations

This process is an educational simulation.

It does not represent a complete drilling fluid plant or a validated industrial process design.

Real equipment selection, process limits, control sequences and safety functions require qualified engineering.

## 9. Document Status

Version: 1.0

Status: Initial draft

Project: Drilling Fluid Management and Automation System