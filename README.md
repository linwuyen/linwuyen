# Hi, I’m Lin 👋

Power-control and embedded firmware engineer focused on **TI C2000 multicore systems, real-time control, digital power, communication interfaces, and evidence-driven verification**.

## Engineering focus

- C2000 F2838x / F2837x / F28004x firmware
- ePWM, ADC, CMPSS, Trip Zone, DMA, CLA, IPC, SPI, I2C, UART, CAN
- PFC, LLC, PSFB, Buck/Boost, CC/CV control, protection and safe startup/shutdown
- exact-commit host/build/artifact/flash/board evidence
- public-safe engineering documentation and reproducible tests

## Featured work

### [Mini_PSU_Core](https://github.com/linwuyen/Mini_PSU_Core)
Public digital-power firmware prototype with a vertical reference for PWM-period intent, synchronous ADC sampling, ISR control, duty update, and latched fault handling. Host logic is reproducible; physical board evidence is reported separately and never implied.

### [C2000-Multicore-Power-Reference](https://github.com/linwuyen/C2000-Multicore-Power-Reference)
Public-safe F2838x multicore workspace and CPU1 → CPU2 ownership reference covering sequence, checksum, stale-frame rejection, applied-state ownership, and safe-zero behavior.

- [Sanitized multicore power-firmware recovery case study](https://github.com/linwuyen/C2000-Multicore-Power-Reference/blob/main/docs/case-studies/multicore-power-firmware-recovery.md)

### [EEHandouts](https://github.com/linwuyen/EEHandouts) · [live site](https://linwuyen.github.io/EEHandouts/)
Interactive power-electronics and digital-control learning site (Traditional Chinese). It covers DC-DC topologies (Buck, Boost, Buck-Boost, CCM/DCM, flyback, forward) and a digital control and measurement volume: sampling and trigger architecture, discrete PI with conditional integration, IIR and the bilinear transform, DDS, protection chains, a PI closed-loop lab (time response, Bode, poles, loop delay), and an ADC-to-V/I/P measurement chain with calibration. Every lesson follows a pretest → lab → one-sentence explanation → quiz → spaced-review loop, backed by Node and browser regression tests.

### [poker-coach-pro](https://github.com/linwuyen/poker-coach-pro)
A React/TypeScript training product demonstrating scenario validation, offline/online analysis, spaced review, analytics, PWA delivery, and production build discipline.

## How I work

```text
Known facts
    ↓
Explicit assumptions
    ↓
Smallest discriminating test
    ↓
Exact source and artifact identity
    ↓
Measured PASS / FAIL / BLOCKED
    ↓
Reusable engineering asset
```

I separate source authority, design intent, operational state, and retained measurement evidence. I do not inherit build or board results across firmware commits.

## Confidentiality boundary

Formal product firmware and internal project governance remain in separate private systems. Public repositories contain only sanitized, non-confidential examples and case studies; they are not production sources of truth.

## Current direction

Building deeper public evidence for:

- C2000 PWM → ADC → ISR → protection timing
- multicore command/applied-state coherence
- digital control and safe power sequencing
- repeatable host, build, flash, and bench verification
