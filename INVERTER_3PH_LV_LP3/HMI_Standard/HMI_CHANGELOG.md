# Deye 3-phase LV: Standard display firmware changelog (MCU1)

These images are for the **Standard (non-P1) display board**. The HMI controls menus, battery-management communication and accessory setup. For a P1 board, see the separate [P1 changelog](../HMI_P1/HMI_CHANGELOG.md). For changes to the inverter's power controls, see the [DSP changelog](../DSP_SG5-12KLP3/DSP_CHANGELOG.md).

**Find a build:** [EV and wireless accessories](#ev-and-wireless-accessories) · [PV and CT diagnostics](#pv-and-ct-diagnostics) · [C047–C049 and the C0A7 branch](#higher-power-models-and-c049-variants) · [Early 5–12 kW builds](#early-512-kw-builds)

**Two naming traps:** `C0A7` has a higher number but an older feature set than `C059` or `C071`. Two files also report exactly `V1001-C03E`: only the one **without** `rev841f5c` has the FD battery profile. Use the filename and CRC32 together when identifying an image.

## EV and wireless accessories

- **[C071-1-CK](MCU1_SG5-20KLP3-V1001-C071-1-CK.bin) — EV controls plus CT diagnostics.** Retains the EV charger and wireless accessory screens from `C070`. Adds current-transformer (CT) phase and polarity checks, low-noise mode, grid-side/load-side AC-coupling options and frequency-response settings. Adds six battery labels: DAH, Lithtech, ROYPOW, SunArk, TommaTech and VSOLE. The grid menu includes Thai, Cypriot and Hungarian profiles. CRC32: `AAD633B4`.
- **[C070-CK6](MCU1_SG5-20KLP3-V1001-C070-CK6.bin) — Smart EV Charger, Smart TX and Smart Switch.** Adds charger scheduling and solar-only charging options, LoRa channel setup, device name/serial editing and a detailed fault screen. Its battery label set is smaller than `C059`'s, and it lacks that build's CT polarity page. It is not a feature-for-feature replacement for `C059`. CRC32: `4D0EB207`.

## PV and CT diagnostics

- **[C05A](MCU1_SG5-20KLP3-V1001-C05A.bin) — Regional grid menu update.** Compared with `C059`, includes `MEA_TH` and `PEA_TH` (Thailand), `EN50549_1_CY` (Cyprus), `EN50549_1_HU` (Hungary) and `UNE217002_ES` (Spain). Revises CT self-check result text. Same size and 40 named battery labels as `C059`, but a different binary. CRC32: `20D64F93`.
- **[C059](MCU1_SG5-20KLP3-V1001-C059.bin) — Four-PV display and CT polarity.** Shows readings for PV3 and PV4 and adds phase-by-phase CT checks, a polarity screen and low-noise mode. Adds BETA+, DAH, Lithtech, ROYPOW, SunArk and TommaTech battery labels relative to `C051`, plus Danish and Brazilian grid options. The extra display fields do not add physical PV inputs. Archived with DSP `1175-1127`. CRC32: `D11298BF`.
- **[C051-CK](MCU1_SG5-20KLP3-V1001-C051-CK.bin) — CT self-check and a second grid meter.** Introduces pass/fail indications for all three CTs, grid-side versus load-side AC coupling, and MPPT scan controls. Includes the `1414` LCD inversion option and an expanded touchscreen configuration set. Battery labels include BETTEN, Dawnice, EITAI, GSL, LVFU, PACOCASA and T0PAK; grid labels include Italy, Greece, Poland and Ireland. CRC32: `38A39673`.

## Higher-power models and C049 variants

- **[C0A7-CK](MCU1_SG5-20KLP3-V1001-C0A7-CK.bin) — Older display branch paired with DSP 1190.** Its display code resembles the `C047`/`C049` generation. It lacks the later CT self-check, four-PV screen, LCD inversion option and EV/LoRa menus. Three grid-menu indices differ from the `1190` DSP table; the HMI label alone is not reliable evidence of the active profile. CRC32: `2DA04115`.
- **[V1003-C049-CK](MCU1_SG5-20KLP3-V1003-C049-CK.bin) — Soluna and dual-battery display.** Compared with `V1001-C049-CK3`, adds Soluna detection, tightens Enerbond matching and sums both battery-current channels on the 14, 15, 16, 18 and 20 kW presets. The *Max Solar Sell Power* menu accepts up to twice rated power (24,000 W on the 12 kW preset); this is a **menu limit**, not a higher inverter rating. Also repeats touch initialization after the 00:05 display refresh. CRC32: `9FC51D1D`.
- **[V1001-C049-CK3](MCU1_SG5-20KLP3-V1001-C049-CK3.bin) — Enerbond and Remote mode.** Adds the Enerbond battery label and Remote mode relative to `C048`. Unlike the `V1003` variant, it does not include the dedicated Soluna profile. CRC32: `B6F20BC5`.
- **[C048-CK](MCU1_SG5-20KLP3-V1001-C048-CK.bin)** — Combines the expanded power presets with external font-pack controls. Look for *Font Type* and *No Font*. The 27 named battery labels match `C047`. CRC32: `65EE8A89`.
- **[C047-CK](MCU1_SG5-20KLP3-V1001-C047-CK.bin)** — First Standard image in this folder with explicit 14, 15, 16, 18 and 20 kW menu presets. Adds HECKMAN, VReMT, YiLiNK and huafon labels relative to `C043`, and updates language choices. Menu presets alone do not establish board compatibility. CRC32: `E71CA1CA`.

## Early 5–12 kW builds

- **[C043-CK](MCU1_SG5-12KLP3-V1001-C043-CK.bin)** — Includes DuraLV and LG battery labels. Despite its higher number, it does not carry the huafon label or the font-loader prompts found in `C042`. CRC32: `E9738274`.
- **[C042-CK](MCU1_SG5-12KLP3-V1001-C042-CK.bin)** — Adds LG and huafon battery labels, Ukrainian language resources and prompts for an external font pack. CRC32: `58CF7A27`.
- **[C041-CK](MCU1_SG5-12KLP3-V1001-C041-CK.bin)** — Updates the device information and fault-log screens. Adds *Fixed Q* (reactive power) text and displays the arc-fault board's firmware version alongside HMI and MAIN versions. CRC32: `9ABD6299`.
- **[C03F-CK](MCU1_SG5-12KLP3-V1001-C03F-CK.bin)** — Small change to the battery settings / *Gen Force* dialog: saving now queues five register blocks rather than four, including register 93. No new battery label compared with the FD-capable `C03E`. CRC32: `86652BE2`.
- **[C03E-CK](MCU1_SG5-12KLP3-V1001-C03E-CK.bin) — With FD.** Detects FD batteries as brand 29, shows *LiBms: FD*, and handles their CAN status and force-charge request. Originally distributed as `MCU1-3PLV-Ver1001-C03E-CK.bin`. CRC32: `11065931`.
- **[C03E-CK-rev841f5c](MCU1_SG5-12KLP3-V1001-C03E-CK-rev841f5c.bin) — Without FD.** Includes BEN (brand 28) and reconnect-after-trip menu text. Originally distributed as `MCU1-SG-Ver1001-C03E-CK.bin`. Its version, file size and hardware marker match the FD-capable image; its checksum does not. CRC32: `46834269`.
- **[C03C-CK](MCU1_SG5-12KLP3-V1001-C03C-CK.bin)** — Adds AMPACE, BSLBATT, DELONG and MOURA battery labels, Polish language text, a Swiss grid profile and Japanese 400/415 V options. CRC32: `B3FE57EC`.
- **[C038-CK](MCU1_SG5-12KLP3-V1001-C038-CK.bin)** — Includes *Gen Force*, serial baud rate and revised grid-frequency response labels. Smaller than `C037`, with the same 15 named battery labels. CRC32: `B5428692`.
- **[C037-CK](MCU1_SG5-12KLP3-V1001-C037-CK.bin)** — Displays MeterBoost by name on the battery status page. Adds Japan-specific 5–12 kW preset labels and *Zero I enable*. CRC32: `08D411D4`.
- **[C034-CK](MCU1_SG5-12KLP3-V1001-C034-CK.bin)** — Adds external language-pack handling, CEI 0-21 grid self-test progress/results and a Japanese 200 V grid option. CRC32: `F51418F0`.
- **[C032-CK](MCU1_SG5-12KLP3-V1001-C032-CK.bin)** — Close to `C031`. The battery-handling code differs and the image includes Livoltek and ATVT identifiers, without an increase in named battery status labels. CRC32: `458F127D`.
- **[C031-CK](MCU1_SG5-12KLP3-V1001-C031-CK.bin)** — Adds wind-turbine settings for DC inputs 1 and 2 and revises the self-consumption screen text. CRC32: `AE3F3D6C`.
- **[C030-CK](MCU1_SG5-12KLP3-V1001-C030-CK.bin)** — Earliest comparison build in this folder. The battery screen names 14 brands, including PYLON, BYD, Deye and DYNESS. CRC32: `FDA2CB5C`.

### How to read these notes

These are static analysis comparisons of the binaries, not manufacturer release notes. A battery label identifies what the HMI can display; it does not certify every battery from that brand. Likewise, a grid menu entry is not a certification. Return to the [Repository README](../../README.md) or [Firmware Index](../../model_index.md) for original filenames, file sizes and hardware markers.
