# OT Lab Range Evidence Standard

## Why evidence matters

The lab is a learning and portfolio project. A reader should be able to distinguish a design idea from a working result and reproduce the result without trusting an unsupported claim.

## Evidence levels

| Level | Meaning | Minimum evidence |
| --- | --- | --- |
| Planned | Design only | Written description and acceptance criteria |
| In progress | Work is underway | Changed files and current limitation |
| Implemented | Capability exists | Run instructions and implementation reference |
| Tested | Result is verified | Test output, scenario input, observed output, and limitation |

## Required evidence bundle

For a tested exercise, save as many of these as apply:

```text
evidence/<exercise-id>/
├── README.md
├── commands.txt
├── test-output.txt
├── events.json
├── alerts.json
├── assets.csv or assets.json
├── timeline.md
├── before-registers.json
├── after-registers.json
├── capture.pcap
├── dashboard.png
└── limitations.md
```

Files that do not exist must not be listed as if they do. A screenshot is optional; a claim is not valid merely because a screenshot would be useful.

## What to record

### Scenario metadata

- exercise ID and name;
- date and operator;
- target plant and target address;
- source address;
- allowlist decision;
- scenario mode, including dry-run or confirmed simulated write;
- software/configuration version if available.

### Technical evidence

- command or test fixture used;
- packet capture or log source;
- before/after simulated registers;
- asset inventory state before and after;
- detector rule and alert;
- dashboard view if produced;
- timestamps in one consistent timezone.

### Interpretation

- what happened;
- why the detector did or did not alert;
- what the operator could explain from the evidence;
- what the passive sensor could not see;
- what would be different in a real environment;
- whether the result is planned, implemented, or tested.

## Metrics

Metrics are allowed only after real runs. Potential measurements include:

- detection rate by scenario;
- false-positive rate against normal HMI traffic;
- alert latency;
- unknown-asset discovery time;
- repeatability across runs.

Do not fill a metric with a placeholder that looks like a result. Use “not measured” until the run exists.

## Evidence review questions

Before marking a milestone tested, ask:

1. Can another person identify the target and source?
2. Is the traffic or fixture evidence preserved?
3. Is the process effect shown with before/after values?
4. Is the alert linked to a specific rule?
5. Are false negatives and blind spots documented?
6. Are safety checks and limitations recorded?
