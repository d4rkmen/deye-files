# Deye three-phase HV: 60–80 kW DSP firmware (MCU2)

These builds belong to the `V340x` power-control family. All three carry hardware marker `0x34FF`, target `0x05`, and initialize their series word to `0x3401`. The similarly named [30–50 kW](../DSP_SG30-50KHP3/DSP_CHANGELOG.md) and [15–25 kW](../DSP_SG15-25KHP3/DSP_CHANGELOG.md) images are separate families. Match the inverter and board revision, not just the version number.

- **[1447-0921](MCU2_SG60-80KHP3-V340x-1447-0921.bin) — Monitoring reference for the 80 kW model.** The archive's register analysis for this build identifies PV5 and PV6 power in registers `727` and `728`, in **10 W units**. This documents behavior in `1447`; it does not establish when the channels first appeared. Compared with `1421`, the fast-control program copied at startup also changes, growing from 8,110 to 8,150 words. CRC32: `43C72BB1`.
- **[1421-1219](MCU2_SG60-80KHP3-V340x-1421-1219.bin) — Substantial control-code update.** The fast-control program grows from 6,364 to 8,110 words relative to `1408`; this is more than a version-label change. The comparison does not identify a specific change in transfer time, charging limits or efficiency. CRC32: `456F6384`.
- **[1408-0624](MCU2_SG60-80KHP3-V340x-1408-0624.bin) — Earliest archived V340x build.** The reference point for this folder: its startup code copies a 6,364-word fast-control program. No preceding 60–80 kW image is available here for a feature comparison. CRC32: `82C1013A`.

**Evidence:** CRC32 values were checked against the payload footers. These are static observations, not manufacturer release notes or performance tests. Return to the [Repository README](../../README.md) or [Firmware Index](../../model_index.md).
