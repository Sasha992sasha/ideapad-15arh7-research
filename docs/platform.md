# Platform notes and provenance

[Overview](../README.md) · [Українська](platform.uk.md)

## Boot path

The tested Fedora installation booted a Unified Kernel Image (UKI) directly from UEFI, with GRUB retained as a separate recovery path. A kernel-install hook built an image for each new kernel using a strict host-only dracut initramfs and ukify. The hook verified host availability of AMD graphics support and excluded early AMD and NVIDIA graphics drivers from the image. Driver loading was deferred to the root system. A reboot was reported successful.

This configuration depends on the machine’s storage, graphics and recovery requirements. No controlled before/after timing series was retained, so no boot-time saving is claimed. Firmware initialization, the boot loader, initramfs and userspace are separate timing domains. The later SMU incident does not establish a connection to the boot configuration.

## Other firmware questions

- **Fast Boot and firmware settings.** The available evidence does not verify that UEFI Fast Boot was enabled. Boot entry priority alone does not answer that question.
- **Always On USB.** An ACPI option was investigated because the setting was hidden on this unit. Actual port power during sleep or shutdown was not verified with a meter. Support remains unknown.
- **NVIDIA ACPI.** The NPCF device in SSDT7 returned policy data conditional on the selected profile and other fields. One branch defined a GPU power field but returned without applying it. A separate branch forwarded a CPU request through ALIB. This is firmware-specific and does not establish arbitrary GPU power control. The name of a field alone cannot establish units or behavior.

## Sources and boundaries

The primary evidence is the measured data, the inspected unit’s ACPI tables and EC firmware, and the offline checks described here. The firmware and original system logs are excluded. Technical references identify upstream work, not endorsement.

- [15ARH7 reference collection](https://github.com/cfrstr/15ARH7) — comparison material for the older firmware. Only selected blocks were compared.
- [NVIDIA Dynamic Boost on Linux](https://download.nvidia.com/XFree86/Linux-x86_64/615.78.08/README/dynamicboost.html) — background on dynamic CPU/GPU power allocation. The measured driver version differs from this manual.
- [NVML reference](https://docs.nvidia.com/deploy/nvml-api/620/pdf/NVML_API_Reference_Guide.pdf) — effective and requested limits.
- [Linux ACPICA](https://github.com/torvalds/linux/tree/master/drivers/acpi/acpica) — interpreter and mutex semantics. The local kernel headers were checked separately.

The local source review covered RyzenAdj v0.19.0 (revision 44438e1ba2bd) and ryzen_smu 0.1.7 (revision d2983668300d). A local module variant restricted access to writable attributes. The observations do not assign fault to either upstream project.
