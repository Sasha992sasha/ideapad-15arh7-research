# Reading the data

[Overview](../README.md) · [Українська](README.uk.md)

These UTF-8 CSV files use commas as separators and a decimal point. Elapsed seconds are relative to each workload. Missing cells mean unavailable or inapplicable. The brief negative interval in the response file is the pre-load baseline. There are no calendar timestamps, boot clocks or machine identifiers.

| File | Contents |
|---|---|
| [fan-tables.csv](fan-tables.csv) | 180 decoded EC records. Sensor tags are hexadecimal labels. Up/down values are interpreted thresholds. Raw speed and three auxiliary bytes are retained without assigning physical units. |
| [fan-mirror.csv](fan-mirror.csv) | 29 observed bytes per profile at paired offsets, starting one byte into each 30-byte block. |
| [fan-response.csv](fan-response.csv) | Target, feedback and drive during a short load. B1 and B4 are EC readings. |
| [cooling-gpu.csv](cooling-gpu.csv) | Two pairs of GPU runs. Pilot and revised identify different policies. Stock means firmware, curve means software. |
| [cooling-pwm.csv](cooling-pwm.csv) | Independently sampled drive and flags for the revised pair. Align by relative time, never by row number. |
| [cooling-mixed.csv](cooling-mixed.csv) | Ten-minute pair. Drive values use the latest available EC sample. |
| [clock-offset.csv](clock-offset.csv) | Separate NVML comparison. Reference and offset45 denote 0 and +45 MHz. |
| [power-samples.csv](power-samples.csv) | Relative-time samples for the experiments below. |
| [power-summary.csv](power-summary.csv) | Two completed five-minute runs only. |

## Run IDs and calculations

- **boost-A/B/C/D** correspond to the short comparison in [Measurements](../docs/measurements.md). Use samples from 4 through 16 s inclusive. A came from an earlier attempt. The first attempt stopped when exact comparison rejected a reading near 30.000002 W. Rounding was corrected before B–D.
- **guard1 / guard2** are 65 s monitoring trials at 80% and 60% requested CPU duty. The first began with 18 s of observation. The second used a separate monitoring thread. **event** is the later 65 s notification trial. The three tests differ in conditions.
- **performance / cap35** are the five-minute pair in that order. The crashed run is excluded. See the [incident timeline](../docs/incident.md).
- Each GPU operation is one completed matrix multiplication. CPU blocks count groups of 4,096 dependent square roots. Divide the change in a counter by the change in elapsed time within a run. Do not compare rates across different benchmark families.
- C, mC, W, mW and MHz denote degrees Celsius, millidegrees Celsius, watts, milliwatts and megahertz. CPU Fast is reported package telemetry. The STAPM, fast, slow and GPU cap columns are limits. GPU draw can briefly differ from the reported ceiling. Utilization measures observed activity. Duty is the workload request. PWM values are drive readings. The reason mask is a raw NVML bit field.
- Cooling results use arithmetic means. Chart points average samples in each non-overlapping 10 s interval before 600 s. The five-minute summary uses the trapezoidal time average between successive samples. Peaks are sampled maxima. Cap match is the percentage of rows with all three CPU limits at the requested value. A missing percentage means there was no fixed target.
