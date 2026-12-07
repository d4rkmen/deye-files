# Deye 3-phase HV: V2001 STM32F4 display firmware changelog (MCU1)

These SG5–80KHP3 images are for the high-voltage inverter’s display controller, not its power-control DSP. **Build numbers are not a feature ladder:** `C050` has smart-device menus, `C051` has a broader battery and grid menu instead, and `C053` contains both sets of screens. `C053` also has a different trailer marker: the [firmware index](../../model_index.md) records `hw=0xFFFF, tid=0x02` rather than `hw=0x02FF, tid=0xFF`. The combined feature set does not establish that the images are interchangeable.

## Smart devices, grid settings and CT diagnostics

- **[C053-0907-CK](MCU1_SG5-80KHP3-V2001-C053-0907-CK.bin) — CT phase and polarity checks.** Adds A/B/C phase labels, polarity and check-result text beyond the earlier current-transformer (CT) pass/fail display. Includes a grid-password change screen. Combines the Smart EV Charger, Smart TX and Smart Switch menus from `C050` with the 45 named battery-1 labels and Thai and Spanish grid entries found in `C051`. CRC32: `FBBA372E`.
- **[C051-T1-CK](MCU1_SG5-80KHP3-V2001-C051-T1-CK.bin) — Grid protection and battery identification.** Adds rate-of-change-of-frequency (ROCOF) timing, UPS delay and grid reactive-power compensation text. The grid menu names MEA and PEA (Thailand) and UNE 217002 (Spain). The battery status code can display MENRED alongside the `C04D` names. The Smart EV Charger menu text from `C050` is absent. CRC32: `30A5EF1F`.
- **[C050-CK2](MCU1_SG5-80KHP3-V2001-C050-CK2.bin) — Smart EV Charger, Smart TX and Smart Switch.** Charger options include timed charging and “Solar energy only (SOC>95%)”; accessory setup includes a LoRa channel and device name/serial editing. The battery-1 screen has the same 40 named labels as `C048`, not the expanded `C04D` set. CRC32: `C51130AC`.

## Export limits, schedules and battery names

- **[C04D-1205-CK](MCU1_SG5-80KHP3-V2001-C04D-1205-CK.bin) — More names on both battery status screens.** Adds BSLBATT, Dawnice, Greensun and TommaTech relative to `C048`; the displayed GRS name changes from `GRS-OMLK` to `GRS`. The second-battery display routine references Dawnice and BSLBATT directly. CRC32: `AAD04001`.
- **[C048-0804-CK](MCU1_SG5-80KHP3-V2001-C048-0804-CK.bin) — Weekday/weekend schedules and export limits.** Adds “MON to FRI” and “SAT&SUN” schedule labels and distinguishes hard from soft export-control settings. Grid-type text now includes single phase and 120/240 V split phase; those labels do not change a three-phase unit’s wiring capability. The named battery-1 labels match `C040`. CRC32: `B66873EA`.

## Earlier display builds

- **[C040-T3-CK](MCU1_SG5-80KHP3-V2001-C040-T3-CK.bin) — Model identification and RJE-HV batteries.** Model-name formats now show rated kW to one decimal place rather than a whole number; the image includes EU, US and JP formats. Adds RJE-HV to both battery status label sets and retains the CT self-check. CRC32: `7B6F1FF4`.
- **[C03E-CK-Released](MCU1_SG5-80KHP3-V2001-C03E-CK-Released.bin) — CT self-check and solar-input readings.** Adds separate pass/fail messages for CT A, B and C, MPPT scan text and six rows (M1–M6) for power, voltage and current. The display code formats the sixth row; this is not evidence of six physical trackers on every model. Adds GSL-HV, OK-HV, SUNKET and WECO-DCHV battery labels. CRC32: `1DF1955B`.
- **[C032-CK](MCU1_SG5-80KHP3-V2001-C032-CK.bin) — Second grid meter and AC coupling.** Compared with `C027`, adds grid-side versus load-side AC coupling, “Grid Tie Meter2”, “Gen Force” and remote-mode text. The battery-1 status label set grows from 22 to 35 named entries, including RAYSTECH, SCUD and HUAFON_HV. CRC32: `0A37431C`.
- **[C027-CK](MCU1_SG5-80KHP3-V2001-C027-CK.bin) — Dual-battery display baseline.** Separate battery-1 and battery-2 status strings include PYLON-HV, BYD-HV and Deye-HV. Also includes battery activation and grid peak-shaving labels. CRC32: `4C258FE6`.

### How to read these notes

Counts use distinct `LiBms1:` names and exclude “Not matched”. CRC32 covers the payload length recorded in the trailer and was checked against the stored checksum. These are static display-firmware comparisons, not hardware tests: labels do not prove battery communication, accessory operation, enforcement of a setting by the DSP, or grid certification. Return to the [Repository README](../../README.md) or [Firmware Index](../../model_index.md).
