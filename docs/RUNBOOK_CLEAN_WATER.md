# Runbook — Clean-Water Tank Plant

## Goal

Build the second simulated plant for February: a tank level, pump, valve, alarm, and setpoint model with an HMI. It provides the first context for A7 unauthorised setpoint-write detection.

Status: **Planned** until process behavior, HMI behavior, and tests are verified.

## What the plant represents

The model represents a tank and pumping process. It is not a real water utility or safety system. The learner should be able to explain:

- how level changes over time;
- how the pump and valves affect the model;
- how high and low alarms are derived;
- why a setpoint is a control value rather than a measured value;
- why a Modbus write from an unapproved source is suspicious;
- what the passive sensor can and cannot see.

## Planned register map

| Register | Meaning | Direction | Status |
| --- | --- | --- | --- |
| 40001 | Tank level | Read-only process value | **Planned** |
| 40002 | Pump state | Read/write simulation | **Planned** |
| 40003 | Inlet valve state | Read/write simulation | **Planned** |
| 40004 | Outlet valve state | Read/write simulation | **Planned** |
| 40005 | High alarm | Read-only derived state | **Planned** |
| 40006 | Low alarm | Read-only derived state | **Planned** |
| 40007 | Level setpoint | Read/write simulation | **Planned** |
| 40008–40010 | Reserved/test values | Test-only | **Planned** |

The final map must be recorded with the implementation and tests. Do not claim these registers work before a real run.

## February workflow

1. Confirm the clean-water plant is isolated and the conveyor is stopped if both use port 502.
2. Read [SAFETY.md](SAFETY.md) and verify the allowlist.
3. Implement level, pump, valve, alarm, setpoint, and HMI state.
4. Test level rise and fall with normal HMI behavior.
5. Establish a normal traffic baseline.
6. Run A7 only against the simulated allowlisted target.
7. Record before/after setpoint values, source, timestamp, and detector result.
8. Add the asset and communication records to OT Asset Inventory.
9. Update the case study and limitations.

## Acceptance criteria

- Level rises and falls in the simulation.
- Pump, valves, alarms, setpoint, and HMI behavior are verified.
- A7 changes only the simulated setpoint.
- The source and action appear in evidence.
- Unknown or unauthorised source behavior is represented honestly.
- Tests pass.

## Evidence checklist

- [ ] Normal baseline captured.
- [ ] A7 dry-run and confirmed simulated-write behavior distinguished.
- [ ] Before/after setpoint and level values saved.
- [ ] Asset inventory export saved.
- [ ] Alert and timeline saved if detection is implemented.
- [ ] False positives and blind spots recorded.
