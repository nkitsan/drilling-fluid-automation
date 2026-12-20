# 05 PLC Software Design

## 1. Purpose

This document describes the software architecture and control strategy for the Drilling Fluid Management and Automation System.

It defines how the PLC application will be organized, how equipment will be represented in software, and how automated fluid transfer will be controlled.

The PLC application will be developed using CODESYS and Structured Text (ST), following IEC 61131-3 programming concepts.

## 2. PLC Architecture

The PLC application is responsible for:

- Reading process measurements and equipment feedback.
- Monitoring tank levels and flow rate.
- Controlling pump and valve commands.
- Validating operator transfer requests.
- Executing automated transfer sequences.
- Monitoring equipment conditions.
- Detecting abnormal process conditions.
- Managing alarms and transfer status.

The PLC is responsible for executing the control logic. The HMI provides operator interaction but does not directly control physical equipment.

## 3. Program Organization

The PLC application will use reusable Function Blocks and clearly separated program responsibilities.

| Component | Responsibility |
|---|---|
| PLC_PRG | Main application execution and coordination |
| FB_Tank | Tank level monitoring and tank status |
| FB_Pump | Pump commands and feedback monitoring |
| FB_Valve | Valve commands and position feedback |
| FB_Transfer | Automated fluid transfer sequence |
| FB_Alarm | Alarm detection and status management |

### 3.1 Data Types

The application will use structured data types and enumerations where appropriate.

Examples:

- `ST_TankData` — stores tank measurements and status.
- `E_TransferState` — defines the transfer operating states.
- `ST_PumpData` — stores pump commands and feedback.
- `ST_ValveData` — stores valve commands and feedback.

### 3.2 Global Variables

Global Variable Lists (GVLs) will organize signals and parameters shared across the application.

Proposed groups:

- `GVL_Inputs` — process measurements and equipment feedback.
- `GVL_Outputs` — equipment commands.
- `GVL_Parameters` — configurable limits and operating parameters.

Internal application data should remain local to its Function Block or program whenever possible.