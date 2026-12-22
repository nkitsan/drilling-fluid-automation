# 06 Transfer Sequence and State Machine

## 1. Purpose

This document defines the automated fluid transfer sequence between two tanks.

It describes the operating states, state transitions, start conditions, normal stopping procedure, and fault handling.

The transfer sequence will be implemented in the PLC using Structured Text and a reusable Function Block named `FB_Transfer`.

## 2. Process Overview

The system transfers drilling fluid from source tank TK-101 to destination tank TK-102.

The transfer operation uses:

- TK-101 — Source tank.
- TK-102 — Destination tank.
- P-101 — Transfer pump.
- XV-101 — Source valve.
- XV-102 — Destination valve.
- FT-101 — Flow transmitter.

The PLC coordinates the equipment and monitors the process throughout the transfer.

## 3. Transfer Operating States

The transfer controller will use the following states:

| State | Description |
|---|---|
| IDLE | Waiting for a transfer request |
| VALIDATING | Checking transfer conditions |
| OPENING_VALVES | Opening both valves and checking feedback |
| STARTING_PUMP | Starting the transfer pump |
| TRANSFERRING | Monitoring fluid transfer |
| STOPPING | Stopping the pump and closing valves |
| COMPLETED | Transfer finished successfully |
| FAULT | Abnormal condition detected |

## 4. State Descriptions

### 4.1 IDLE

- No transfer is active.
- The controller waits for an operator start request.
- Equipment is expected to be in its defined safe resting condition.

### 4.2 VALIDATING

The PLC checks:

- Source tank has sufficient fluid.
- Destination tank has sufficient available capacity.
- Pump is available and has no fault.
- Valves are available.
- Level and flow measurements are valid.
- Requested transfer quantity is positive and within configured limits.

If all conditions are satisfied, the controller proceeds to OPENING_VALVES.

If validation fails, the transfer is rejected or enters FAULT according to the reason.

### 4.3 OPENING_VALVES

- Command XV-101 to open.
- Command XV-102 to open.
- Monitor valve position feedback.
- Proceed when both valves report open.

If a valve fails to open within its configured timeout, enter FAULT.

### 4.4 STARTING_PUMP

- Request P-101 to start.
- Monitor pump running feedback.
- Proceed when the pump reports running.

If the pump fails to start within its configured timeout, enter FAULT.

### 4.5 TRANSFERRING

While transferring, the PLC monitors:

- Source tank level.
- Destination tank level.
- Flow rate.
- Accumulated transferred quantity.
- Pump status.
- Valve feedback.
- Operator stop request.

The controller proceeds to STOPPING when the requested quantity has been transferred or a normal stop is requested.

Abnormal conditions cause a fault response.

### 4.6 STOPPING

- Remove the pump run request.
- Confirm the pump has stopped.
- Command both valves to close.
- Monitor closed-position feedback.
- Proceed to COMPLETED after successful shutdown.

A failure to stop or close equipment within configured limits results in FAULT and appropriate alarm handling.

### 4.7 COMPLETED

- Transfer is marked as successfully completed.
- Final transferred quantity is recorded.
- The controller waits for reset or a new transfer request.

### 4.8 FAULT

- The transfer is marked as failed.
- The pump stop request is issued.
- Valve commands follow the defined fault-response strategy.
- An alarm is generated.
- Operator intervention and reset may be required before another transfer.

## 5. Transfer Start Permissives

The following conditions must be satisfied before a transfer can start:

- Source tank level is above the minimum operating limit.
- Destination tank has sufficient available capacity.
- Pump is available.
- No active pump fault exists.
- Both valves are available.
- Required sensor measurements are valid.
- Requested transfer quantity is valid.
- No blocking alarm or fault is active.

## 6. Fault Conditions

The following conditions may interrupt a transfer:

- Source tank low-level condition.
- Destination tank high-level condition.
- Pump fault.
- Pump fails to stop or start.
- Valve position feedback failure.
- No flow detected during an active transfer.
- Invalid level measurement.
- Invalid flow measurement.
- Communication failure affecting required process data.

Fault responses must be defined for each condition. The pump stop request and valve response must follow the engineered control strategy.

## 7. Normal Stop and Operator Stop

An operator may request a normal stop at any point during an active transfer.

The PLC will execute the STOPPING sequence rather than immediately treating the request as a fault.

A normal stop must not bypass equipment fault handling or any independently engineered safety function.

## 8. Reset and Restart Behavior

- A fault must not automatically restart the transfer.
- Reset is accepted only when the cause of the fault has been cleared.
- Equipment status and feedback must be checked before a new transfer.
- An interrupted transfer must not automatically resume from its previous quantity.
- The operator must initiate a new transfer request.

## 9. Implementation Notes

- The state machine will be implemented inside `FB_Transfer`.
- Equipment-specific behavior will remain inside `FB_Pump` and `FB_Valve`.
- Tank monitoring will remain inside `FB_Tank`.
- Alarm management will be handled by `FB_Alarm`.
- State transitions will be explicit and based on defined conditions.
- Timeout values and operating limits will be configurable parameters.

This document describes an educational software simulation and is not a validated control or safety design for real drilling equipment.

## 10. Document Status

Version: 1.0  
Status: Initial design  
Project: Drilling Fluid Management and Automation System