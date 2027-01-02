# Runbook — Conveyor Packaging Plant MVP

## Goal

Build and explain the first simulated plant: a conveyor packaging process with a Modbus interface, HMI, basic state, and tests.

Status: **Planned** until the plant runs locally and tests pass.

## What the plant represents

The model represents a conveyor motor and packaging line. It is not a real industrial controller. The learner should be able to explain:

- what starts and stops the motor;
- how a speed setpoint differs from actual speed;
- how a photo-eye count changes;
- what the reject gate does in the simulation;
- how emergency-stop state differs from a normal stop;
- how an alarm is represented.

## Planned register map

| Register | Meaning | Direction | Status |
| --- | --- | --- | --- |
| 40020 | Motor run state | Read/write simulation | **Planned** |
| 40021 | Speed setpoint | Read/write simulation | **Planned** |
| 40022 | Actual speed | Read-only process value | **Planned** |
| 40023 | Photo-eye count | Read-only process value | **Planned** |
| 40024 | Reject gate state | Read/write simulation | **Planned** |
| 40025 | Emergency-stop state | Read/write simulation | **Planned** |
| 40026 | Alarm state | Read-only derived state | **Planned** |
| 40027–40029 | Reserved/test values | Test-only | **Planned** |

The final map must be recorded with the implementation and tests. Do not claim these registers work before a real run.

## January 20 kickoff

1. Read [SAFETY.md](SAFETY.md) and confirm the lab boundary.
2. Confirm the high local Modbus test port.
3. Define the process state and register map.
4. Implement the smallest local simulator slice.
5. Add HMI start, stop, speed, and status behavior.
6. Add emergency-stop simulation and alarm behavior.
7. Write pytest coverage for state transitions and register behavior.
8. Run the plant locally and save test output.
9. Complete the conveyor case-study notes.
10. Update status only from evidence.

## Acceptance criteria

- Plant runs on a local/high test port.
- HMI start, stop, speed, and status behavior is verified.
- Emergency-stop state is simulated and tested.
- Registers are documented and match the implementation.
- Tests pass.
- No real interface or equipment is involved.

## Evidence checklist

- [ ] Run command and environment recorded.
- [ ] Register map recorded.
- [ ] Test output saved.
- [ ] Before/after process values saved.
- [ ] HMI evidence saved if produced.
- [ ] Limitations recorded.
