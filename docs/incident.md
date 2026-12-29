# Display hang during a CPU power experiment

[Overview](../README.md) · [Українська](incident.uk.md) · [Test conditions](measurements.md)

> [!CAUTION]
> Recovery from a killed user process succeeded in an earlier test. Recovery from this platform hang did not. No part of this report establishes a safe way to change SMU limits. The power-control component was retired.

## What happened

The third run requested 40 W CPU limits in software Custom. A GPU workload ran on the discrete NVIDIA device. The kernel reported the failure on the integrated AMD graphics device. The last persisted benchmark row was at 5.33 s, with CPU 68.75 °C and NVIDIA GPU 55 °C. Service messages continued later. Those readings cannot establish the temperature at failure or the cause.

Time below is relative to the last logged successful CPU-limit readback. Absolute timestamps, account names, process identifiers and full dumps are omitted.

| Approx. elapsed | Evidence |
|---|---|
| −0.24 s | EC query _Q20 recorded |
| 0 s | Three CPU limits read back at 40 W |
| +4.8 s | Fan watchdog reported release |
| +6.6 s | AMDGPU reported SMU non-response and VCN encoder timeout. Display updates timed out shortly afterward. |
| +9.0 s | Service watchdog expired. Termination was requested. |
| +31.0 s | ACPI reported AE_AML_LOOP_TIMEOUT in A011, propagating through SSFM and WMAA |
| +39.7 s | AMDGPU reported failed recovery, error −62 |

After reboot, Custom was inactive, Performance was running and the purple EC indicator remained latched. The indicator was subsequently restored. A watchdog message alone does not prove that every hardware state was restored.

## What was verified

1. **Profile reads can have side effects.** With direct EC state checks, reduced CPU limits persisted for five seconds. Reading the platform profile immediately restored the factory triplet. The GameZone driver’s profile getter called a WMI branch which applied SSFM. A tool that periodically reads this profile can affect its own experiment.
2. **Event ordering.** In two earlier 65 s traces, 8 and 13 resets during load were associated with _Q20. A kernel worker entered SSFM first. A subsequent profile read by tuned-ppd invoked SSFM again. NVIDIA power management calls to NPCF followed in the recorded sequence. These earlier traces do not identify the actor at the instant of the crash.
3. **A shared interface.** In SSDT4, A011 is serialized and acquires the AML mutex AM00. The firmware command, response and argument fields matched the Rembrandt MP1 interface used by the inspected RyzenAdj revision. Its separate register accesses do not participate in AM00. The module’s local PCI lock does not cover the whole firmware transaction. Reading PM telemetry can itself request a table transfer through a separate RSMU channel.
4. **The notification was not a lock.** The experimental observer detected method entry and scheduled a delayed check. It could not guarantee that all related firmware work had finished. In a 65 s event test, 14 events led to 15 corrective writes including four fallback writes. The three limits matched in 179 of 193 samples. The AMD display path also uses SMU messaging, but a shared mailbox with that path was not demonstrated.

## Offline ACPI experiment

The body of A011 was isolated in ACPICA with ordinary variables replacing every hardware field. No operation regions or hardware devices were exposed. The simulator used a one-second loop limit. The inspected kernel headers specify a 30-second default for AML loops. Waiting for AM00 uses a separate, indefinite acquisition timeout. [ACPICA loop handling](https://github.com/torvalds/linux/blob/master/drivers/acpi/acpica/dscontrol.c) · [AML mutex interface](https://github.com/torvalds/linux/blob/master/drivers/acpi/acpica/utxfmutex.c)

| Simulated condition | Result |
|---|---|
| Normal acknowledgement | Method completed |
| Nonzero error response | Method completed without distinguishing the error |
| No response | Timeout while awaiting acknowledgement |
| Response field could not clear | Timeout before the simulated command |

The mutex could be acquired after each simulated exit. Both loops produced the same error as the incident. This narrows the failure to a loop in A011, without identifying which loop or why the controller stopped responding.

## What remains unknown

**Concurrent access is a plausible mechanism.** The evidence cannot prove an overlapping transaction or rule out a firmware fault, an independent graphics failure or an interaction with video encoding. A longer delay, retries or an extra lock around a method that already acquires AM00 cannot be assumed safe. Further review should prioritize offline analysis and vendor-supported interfaces. Raw SMU addresses, command sequences and runnable power-control code are deliberately excluded.
