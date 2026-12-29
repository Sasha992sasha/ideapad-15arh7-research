# Lenovo IdeaPad Gaming 3 15ARH7 on Linux

**English** · [Українська](README.uk.md) · Research notes and measurements · v0.1

How much cooling can the two fans provide, and what happens when Linux and the firmware both manage power? This is a single-laptop study of the **82SB** with BIOS **JNCN52WW (V2.12)**, Ryzen 5 7535HS, integrated Radeon graphics and an RTX 4050 Laptop GPU. The main tests ran on Fedora 44, Linux 7.3.4 and NVIDIA 620.70.06, on AC power.

> [!WARNING]
> A power-limit experiment ended in a display hang and reboot. Automatic recovery was incomplete. The experimental power controller was withdrawn. This repository contains documentation and measurements only. No executable tools, firmware images or procedures for writing to the SMU are distributed. Do not transfer undocumented register values to another machine.

## Main findings

- **Cooling.** In two ten-minute runs, an earlier fan ramp reduced mean GPU temperature by 5.0 °C and CPU temperature by 2.9 °C. The fans ran near maximum for most of the modified run. GPU throughput differed by only 0.5%.
- **Profiles.** The fourth bit pattern selected the same fan tables as Performance in an offline model. The purple Custom profile was implemented in software. Its LED survived a crash even though the profile did not.
- **Power.** With a 35 W CPU target, the GPU completed 9.3% fewer matrix multiplications per second than in Performance in a single comparison. The 40 W run crashed. The 45 W run never started. These observations do not identify an optimal cap.
- **Firmware.** Reading the Linux platform profile reapplied power settings on this machine. Firmware and a separate tuning utility accessed the same command interface. The exact cause of the hang remains open.

![Ten-minute temperature traces for the two fan policies](figures/cooling-en.png)

## Read the research

| Topic | Evidence |
|---|---|
| [Embedded controller, profiles and LEDs](docs/controller.md) | Fan signals, ROM tables, WMI submodes, indicator recovery |
| [Cooling and performance](docs/measurements.md) | Fan curve, workloads, results, clocks and Dynamic Boost |
| [Power incident and ACPI](docs/incident.md) | Timeline, competing access, offline simulations and limitations |
| [Fedora platform notes](docs/platform.md) | UKI, fallback boot path, USB and research references |
| [Data guide](data/README.md) | Units, run IDs, aggregation and known gaps |
| [Contributing](CONTRIBUTING.md) | What to report and what to redact |

**Reading the results.** “Measured” means observed on this unit. “Offline” means inferred from saved tables or a simulator. A plausible explanation is marked as a hypothesis. This independent project has no vendor endorsement. No redistribution license has been selected.
