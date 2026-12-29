# Cooling and power measurements

[Overview](../README.md) · [Українська](measurements.uk.md) · [Data guide](../data/README.md)

## Two different comparisons

The cooling study held the platform in Performance and compared firmware fan control with a software curve. The later power study used that software curve as its Performance baseline. Its Custom condition also added five PWM points during active cooling, capped at 100. The power study therefore changed more than one variable.

### Cooling policy

The revised CPU temperature / drive points were 55/42, 60/46, 65/52, 68/85 and 70/100. GPU points were 48/42, 52/46, 56/54, 58/85 and 60/100. Temperatures are °C. The higher interpolated demand prevailed. Smoothed temperature and sustained utilization controlled ramp-up. A raw reading of 70 °C CPU or 60 °C GPU requested full output immediately. A cool-down interval reduced cycling. Idle returned control to firmware and did not guarantee stopped fans. Active cooling could retain a higher firmware demand.

In two preliminary 120 s GPU comparisons, average GPU temperature went from 62.03 to 60.68 °C in the pilot and from 62.89 to 59.52 °C with the revised curve. Each pair used its own baseline.

### Ten-minute cooling comparison

Both runs used 12 CPU workers and repeated 2048 × 2048 single-precision matrix products on the GPU. CPU duty rose from 20% toward 100% with thermal backoff. The software curve ran first. Initial CPU/GPU temperatures were 51.4/42 °C for the curve and 50.3/43 °C for stock. These figures are sample means over each complete run, except for peaks and counter rates.

| | Stock | Curve |
|---|---:|---:|
| CPU °C, mean / peak | 76.10 / 86.13 | 73.19 / 85.38 |
| GPU °C, mean / peak | 68.66 / 71 | 63.62 / 67 |
| CPU MHz | 4173 | 4194 |
| GPU MHz | 2557 | 2579 |
| GPU W | 75.20 | 75.37 |
| Fan A / B, raw mean | 65.8 / 66.7 | 98.8 / 98.9 |
| SGEMM/s | 351.86 | 353.77 |
| CPU blocks/s | 488359 | 488146 |

![Cooling comparison](../figures/cooling-en.png)

In the last five minutes, both runs reached 100% mean CPU duty. Mean GPU temperatures were 69.68 versus 64.53 °C. The curve traded higher fan drive for lower temperatures. CPU throughput was essentially unchanged. There was no sound meter or calibrated tachometer.

### Clocks and Dynamic Boost

A separate NVML trial compared a zero clock offset with +45 MHz, then confirmed a reset to zero. From 8 s onward, both reported 2370 MHz on average. Mean GPU power was 71.68 versus 70.14 W. Voltage was not measured. This is not evidence of undervolting.

On this driver, NVML reported a 60 W default and an 85 W maximum. Reading the manual power limit returned “Not Supported”. The effective limit at idle changed from 70 to 60 and back to 70 W as Dynamic Boost was suspended and restored. Effective limits and measured draw are different quantities.

Four short trials used 60% CPU duty. A and D were controls, B requested a 30 W CPU cap with Dynamic Boost, and C requested 30 W without it. The table covers seconds 4–16. CPU power is the PPT Fast reading.

| Run | CPU W | GPU W | GPU MHz | SGEMM/s |
|---|---:|---:|---:|---:|
| A | 31.67 | 69.20 | 2458 | 397.3 |
| B | 30.51 | 72.14 | 2457 | 406.7 |
| C | 30.05 | 58.48 | 2283 | 371.2 |
| D | 31.54 | 73.07 | 2451 | 399.2 |

In B, the GPU ceiling reached 85 W, but the CPU setting was overwritten around 12.27 s. C held 30 W with a 60 W GPU ceiling. D drew more GPU power on average than B. These data do not demonstrate that lowering the CPU limit increased GPU performance.

### Five-minute power comparison

The workload used 12 workers at full requested duty and GPU batches of eight matrix products. Results below use time-weighted telemetry and whole-run counter rates. Both arms ran for about 300 s on AC. The power guard was experimental.

| | Performance | Custom 35 W |
|---|---:|---:|
| CPU °C, mean / peak | 68.87 / 81.12 | 70.64 / 75.00 |
| GPU °C, mean / peak | 60.80 / 66 | 59.74 / 66 |
| CPU PPT Fast, W | 34.37 | 34.42 |
| GPU W | 65.39 | 55.11 |
| GPU limit, W | 80.65 | 80.55 |
| GPU use, % | 74.94 | 68.88 |
| SGEMM/s | 293.15 | 265.96 |
| CPU blocks/s | 498510 | 494776 |

The three requested CPU limits matched 756 of 845 samples in Custom. Its CPU peak was lower but its mean was higher. GPU throughput fell 9.3% and CPU throughput fell 0.75%. Lower GPU utilization, timing differences and the extra controller work are potential confounders. One sequential pair cannot isolate a cause or predict gaming FPS.

**The 40 W run was interrupted by a [system hang](incident.md). The 45 W run was never started.** Neither is included in the comparison. No setting is recommended as optimal.
