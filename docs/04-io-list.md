# 04 PLC Input/Output List

## 1. Purpose

This document defines the input and output signals used by the Drilling Fluid Management and Automation System.

The I/O list describes the signals exchanged between the PLC, field devices and operator interface.

All signal directions are defined from the PLC's perspective:

- Input: Information received by the PLC.
- Output: Commands sent by the PLC.
- Internal variable: Software data used inside the PLC application.

## 2. System Equipment

The initial system consists of:

- TK-101 — Source tank.
- TK-102 — Destination tank.
- P-101 — Transfer pump.
- XV-101 — Source valve.
- XV-102 — Destination valve.
- LT-101 — Source tank level transmitter.
- LT-102 — Destination tank level transmitter.
- FT-101 — Flow transmitter.

## 3. Analog Inputs

Analog inputs represent continuously varying process measurements.

| Signal | Equipment | Data type | Unit | Description |
|---|---|---|---|---|
| TankA_Level | LT-101 | REAL | % | Source tank level |
| TankB_Level | LT-102 | REAL | % | Destination tank level |
| FlowRate | FT-101 | REAL | L/min | Fluid transfer flow rate |

In a physical installation, analog transmitters may use 4–20 mA signals. The PLC analog input module receives the electrical signal, and the application scales it into an engineering value.

## 4. Digital Inputs

Digital inputs represent equipment feedback and binary process conditions.

| Signal | Equipment | Data type | Description |
|---|---|---|---|
| Pump1_RunningFeedback | P-101 | BOOL | Pump reports running |
| Pump1_FaultFeedback | P-101 | BOOL | Pump reports fault |
| Valve1_OpenFeedback | XV-101 | BOOL | Source valve reports open |
| Valve1_ClosedFeedback | XV-101 | BOOL | Source valve reports closed |
| Valve2_OpenFeedback | XV-102 | BOOL | Destination valve reports open |
| Valve2_ClosedFeedback | XV-102 | BOOL | Destination valve reports closed |

These signals provide feedback to the PLC about the actual reported equipment status.

## 5. Digital Outputs

Digital outputs represent commands sent from the PLC to equipment.

| Signal | Equipment | Data type | Description |
|---|---|---|---|
| Pump1_StartCommand | P-101 | BOOL | Request pump start |
| Pump1_StopCommand | P-101 | BOOL | Request pump stop |
| Valve1_OpenCommand | XV-101 | BOOL | Request source valve opening |
| Valve1_CloseCommand | XV-101 | BOOL | Request source valve closing |
| Valve2_OpenCommand | XV-102 | BOOL | Request destination valve opening |
| Valve2_CloseCommand | XV-102 | BOOL | Request destination valve closing |

A command does not guarantee that the equipment has reached the requested state. Equipment feedback must be monitored separately.

The actual physical output arrangement depends on the selected motor starter and valve actuator interfaces.

## 6. HMI Commands and Setpoints

These are software variables exchanged between the HMI and PLC. They are not physical PLC input or output terminals.

| Signal | Data type | Direction | Description |
|---|---|---|---|
| TransferStartRequest | BOOL | HMI → PLC | Operator requests transfer |
| TransferStopRequest | BOOL | HMI → PLC | Operator requests normal stop |
| TargetTransferQuantity | REAL | HMI → PLC | Requested transfer quantity (L) |
| AlarmAcknowledgeRequest | BOOL | HMI → PLC | Operator requests alarm acknowledgment |

The PLC validates operator requests before executing any operation.

## 7. Internal PLC Variables

These variables are calculated or maintained inside the PLC application.

| Signal | Data type | Description |
|---|---|---|
| TransferredQuantity | REAL | Accumulated transferred fluid quantity |
| TransferActive | BOOL | Indicates an active transfer |
| TransferCompleted | BOOL | Indicates successful transfer completion |
| TransferFault | BOOL | Indicates a transfer fault |
| TankA_LowLevelAlarm | BOOL | Source tank low-level alarm |
| TankB_HighLevelAlarm | BOOL | Destination tank high-level alarm |
| TransferPermissive | BOOL | Indicates whether transfer start conditions are satisfied |

These variables are not necessarily connected to physical I/O modules.

## 8. Signal Handling and Validation

The PLC application shall:

- Validate analog measurements before using them.
- Detect measurements outside configured operating limits.
- Monitor equipment feedback.
- Detect disagreement between equipment commands and feedback where applicable.
- Prevent transfer initiation when required permissives are not satisfied.
- Handle abnormal conditions according to the defined process control strategy.

Signal quality, communication status and sensor diagnostics will be developed further during PLC implementation.

## 9. Implementation Notes

- All process signals will initially be simulated in software.
- Analog measurements use REAL data types.
- Digital signals use BOOL data types.
- HMI commands are software variables.
- Internal PLC variables are used for process calculations and state management.
- Physical I/O channel assignments will be defined if hardware is introduced.

## 10. Document Status

Version: 1.0

Status: Initial draft

Project: Drilling Fluid Management and Automation System