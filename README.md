# OT Lab Range

A hands-on OT/ICS security training range, built step by step: simulated industrial plants, attacked with real tools, then detected, defended and recovered. For education and authorized practice only.

**Status:** planning complete, build in progress. See the [upgrade plan and manual](docs/UPGRADE_PLAN.md) and the progress tracker at the end of it.

## What this repo is

- **The plan** — a beginner-to-expert manual: VM architecture, learning path, attack catalogue mapped to MITRE ATT&CK for ICS, detection, defence and recovery, and mappings to IEC 62443 and NIST SP 800-82.
- **My own build work**, added phase by phase: pfSense segmentation rules, Zeek/ELK detection, detection rules, attack exercises, and new protocol simulators (S7comm, OPC-UA, BACnet, IEC-104).

## What this repo is *not*

It does not contain third-party simulators or tools. Some exercises in the plan use training tools I did not write; those are not included here, and nothing in this repo claims them as my work.

## Layout

```
docs/             upgrade plan and manual
infrastructure/   pfsense/, zeek/, elk/ configs (my own)
detection/        detection rules (my own)
attacks/          attack exercise scripts I write
sims/             protocol simulators I write
```

## Safety

Every target here emulates an insecure, unauthenticated PLC on purpose. Run everything inside isolated virtual networks (see the plan, section 3). Never expose a simulator to a network you do not fully control, and never point any of this at equipment you are not authorized to test.

## License

My own work in this repo is under the MIT License (see `LICENSE`). That license does not cover any third-party tools.
