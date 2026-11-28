# Security Policy

## Scope

This policy covers Isla Technologies' public software, firmware, and tooling repositories — including simulation tools, motor-controller bench software, firmware sketches, and robot hardware interfaces.

## Reporting a vulnerability

**Do not open a public GitHub issue for security vulnerabilities or physical hardware-safety flaws.**

Report vulnerabilities privately using **GitHub Private Vulnerability Reporting** (`Security` tab -> `Report a vulnerability`) on the affected repository, or contact the maintainers privately through GitHub.

Include:
- The affected repository, commit/version, and component
- Reproduction steps or proof of concept
- Potential safety or security impact (especially for motor control, CAN/serial drivers, or safety-limit bypasses)

We will acknowledge reports as quickly as possible and coordinate a fix before public disclosure.

## Hardware safety note

Software limits, watchdogs, and emergency-stop controls are not substitutes for physical power cutoffs and mechanical fixturing. Never test motor-control firmware or actuator policies on unrestrained hardware.
