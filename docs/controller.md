# EC, fan control and the power button

[Overview](../README.md) · [Українська](controller.uk.md)

## What the controller exposes

The embedded controller (EC) runs independently of Linux. ACPI methods FANG and FANW wrap indirect access through EIDR and EIDW. FANW returns its input value. A successful return alone cannot verify a change. Observations below combine subsequent reads, changes in feedback and offline analysis.

| Signal | Fan A | Fan B | Interpretation on JNCN52WW |
|---|---|---|---|
| Drive | 0x8102 | 0x8129 | PWM-like output, observed up to 100 |
| Feedback | 0x8104 | 0x812B | Raw speed estimate, no calibrated RPM conversion |
| Flags | 0x8106 | 0x812D | Bit 6 bypassed the normal correction branch when feedback was positive |
| Target | 0x8125 | 0x814C | Firmware demand, not a persistent user setting |

These are FANG indices. The [mirror CSV](../data/fan-mirror.csv) uses EC window offsets. A and B identify channels, with no assumption about which heat pipe serves which chip. B1 tracked CPU temperature closely in the [response trace](../data/fan-response.csv). B4 has no confirmed one-to-one sensor mapping.

### Positive and negative results

- In a short load trace the target rose from 19 to 30 near 8.7 s while feedback remained at 19. The initial delay and subsequent acceleration are distinct.
- Changing the first table thresholds produced a readable change and a successful restore. A persistent curve was not established that way. The two target probes both read back 21 immediately. GameZone SetFanCooling did not establish independent fan control. A Balanced transition with zero readings made that observation inconclusive.
- A drive-only trial showed 32 → 35 on A. With the correction branch bypassed, A reached 42 from 32. Dual trials reached 42 and 100 on both channels and returned to 32 in roughly ten seconds. Flag bytes returned to 5 and 0. This is evidence for a particular control path, not proof that all firmware protection remains available.
- The controller design used a four-second fan watchdog and released only the bits it owned. Restoring an old byte wholesale could overwrite newer firmware flags. The design also checked the profile, AC supply, sensor validity and suspend state. A stalled EC can defeat software recovery.

## Profile selection

The GZ44 field occupies bits 6–7 at ECMM offset 0x0B. SSFM and GetThermalMode handle three ordinary profiles. The Linux driver also advertised Custom. An offline model followed six fan selectors in the EC image, varying all 64 lower-bit patterns, both carry inputs and both WLIS states.

| GZ44 | WLIS | Selector | Result |
|---|---|---|---|
| 00 | 0 | 0x01 | Balanced |
| 00 | 1 | 0x31 | Same six table pointers as Performance |
| 01 | either | 0x21 | Performance |
| 10 | either | 0x11 | Quiet |
| 11 | either | 0x21 | Same fan selection as Performance, other effects unknown |

The directory at ROM offset 0x4EEA contained 24 eight-byte entries. The [decoded tables](../data/fan-tables.csv) cover three distinct groups, six channels and ten levels each. The first group of Performance levels starts at 0x4AB2. The 0x31 alias is omitted. In the live Balanced tests, Intelligent SubModes 1–5 retained their individual WMI numbers but all set WLIS to 1 and produced the same observed fan table. Resetting to 0 restored Balanced each time. Other power policies can still differ.

The SSFM, SetFanMode, GetThermalMode and Intelligent SubMode setter blocks matched after whitespace normalization in the JNCN44WW reference and JNCN52WW disassemblies. Only the latter was tested here. Matching blocks do not establish EC compatibility.

## Indicator and recovery

The default colors observed were white for Balanced, red for Performance and blue for Quiet. The F6E5/F6E6 diagnostic fields and output bits FC11.7 and FC12.0 distinguished the red and blue channels. Blue alone was confirmed visually and the two channels together appeared purple. The timed trials restored red after 5.20 and 5.28 s respectively while Performance stayed selected. Arbitrary RGB control remains unverified.

Software Custom paired the purple indication with the cooling policy. It checked the mode separately, used a five-second indication watchdog and restored firmware control on normal exit. After the power incident the EC retained the purple override across reboot. The boot recovery check recognized that exact state, released it and verified red on Performance. A second run found normal state and made no writes. A second crash was not induced to test recovery.

**Practical consequence.** LED color alone cannot identify the active profile. The final configuration kept the fan policy and purple indicator, with the experimental SMU service override removed.
