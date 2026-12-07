# Deye three-phase HV: V200C display firmware (MCU1)

**V200C is a separate display-board family**, not a higher-numbered update to the [standard V2001 display](../HMI_V2001_STM32F4/HMI_CHANGELOG.md). This folder contains one build, so the notes describe what is present rather than claiming features were added in this release.

- **[C03D-0901-CK](MCU1_SG5-80KHP3-V200C-C03D-0901-CK.bin) — Dual-battery monitoring.** The display resources distinguish *Battery1* and *Battery2* and have separate BMS version fields for each. They also include *Grid Tie Meter2* and *MPPT_Scan* (solar tracking scan). These labels describe the interface; they do not establish which accessories are fitted to a particular inverter. CRC32: `83AB2C17`.

**Identifying the image:** 1,828,864 bytes; hardware marker `0x0002`, target `0x02`. That memory layout differs from the smaller standard HMI images. The checksum was verified against the archived payload; it is not a compatibility test. Return to the [Repository README](../../README.md) or [Firmware Index](../../model_index.md).
