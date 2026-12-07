# Deye 3-phase LV: DSP firmware changelog (MCU2)

The DSP runs the inverter's power controls, grid protection and telemetry. These images are catalogued for the 5–12 kW SG04LP3 / SG05LP3 low-voltage family. For screen, battery-brand or accessory changes, see the [Standard HMI notes](../HMI_Standard/HMI_CHANGELOG.md) or [P1 HMI notes](../HMI_P1/HMI_CHANGELOG.md).

**Before comparing builds:** A higher number does not always mean a newer feature set. In particular, `1150-R25` follows the older `1140-R25` line, while `1148-1150R25` resembles `1147`. Code that mentions 14 kW models is not confirmation that an image is suitable for a higher-power board. Match the complete build and hardware revision, not just the kW rating.

**Jump to:** [1184–1190: scheduling and telemetry](#scheduling-and-telemetry) · [1144–1175: model and grid handling](#model-and-grid-handling) · [R25 variants](#r25-variants) · [1121–1140: early builds](#early-builds)

## Scheduling and telemetry

- **[1190-0930](MCU2_SG5-12KLP3-V200x-1190-0930.bin) — Battery-current units and grid timing.** Registers `591` and `594` retain the usual `0.01 A` scale by default. The newer protocol path uses `0.1 A` when the requested protocol register (`65`) is at least `261`; do not change a monitoring application's scaling solely because it sees build `1190`. The DSP also changes per-phase voltage-offset handling, zero-export comparisons and grid-trip/reconnect timing. Time-of-use slot processing and charging-threshold readers match `1185`. The archive pairs this with `C0A7`, an older-feature HMI branch. CRC32: `8DD02EBB`.
- **[1185-0923](MCU2_SG5-12KLP3-V200x-1185-0923.bin) — Small control adjustment, not a new scheduling release.** Compared with `1184`, two regulator initialization values change; the fast co-processor program and time-of-use logic do not. Both the `C060-P1` and `C073-P1` packages contain this same DSP image, so the EV and wireless menus that distinguish those packages are HMI changes. CRC32: `AE403868`.
- **[1184-0627](MCU2_SG5-12KLP3-V200x-1184-0627.bin) — Per-slot selling.** Unlike `1175`, this generation handles the *Sell* flag separately for each time-of-use slot. A matching HMI is needed to expose the checkbox. Fast control and register handling were substantially rebuilt. Related HMIs expose backup-transfer, frequency-response and import/export settings; their presence is not a measured transfer-time guarantee. CRC32: `A2CFF6D8`.

## Model and grid handling

- **[1175-1127](MCU2_SG5-12KLP3-V200x-1175-1127.bin) — Companion to the C059 HMI.** Revises grid-profile routines, expands the fast co-processor program and changes input/output handling. The main Modbus register blocks remain recognizable from `1172`. The paired HMI adds current-transformer (CT) diagnostics and four-PV-input displays; these do not imply extra physical inputs. CRC32: `B8A950F7`.
- **[1172-0408](MCU2_SG5-12KLP3-V200x-1172-0408.bin) — C04D package.** Compared with `1170`, the settings-copy and main control routines expand. No new named user setting was established from those changes. CRC32: `6D237514`.
- **[1170-0322](MCU2_SG5-12KLP3-V200x-1170-0322.bin) — Grid-profile update.** Adds a group of small preset routines and revises voltage and timer defaults relative to `1151`. Their count is not a count of newly certified countries. Register-dispatch offsets also change. CRC32: `FAF8F136`.
- **[1151-1220](MCU2_SG5-12KLP3-V200x-1151-1220.bin) — Telemetry and settings rework.** Reorganizes how the DSP packs values for the HMI and copies settings. Changes are broader than the neighboring `1147`-based builds. Found in the archive's `C04A` package. CRC32: `9E645CE4`.
- **[1147-0614](MCU2_SG5-12KLP3-V200x-1147-0614.bin) — Incremental update to 1146.** A small set of control routines changes, including another comparison at the 14 kW rating boundary. The `C037` and `C049` packages in the archive use this build. CRC32: `AC37E7C0`.
- **[1146-0528](MCU2_SG5-12KLP3-V200x-1146-0528.bin) — Rating-dependent behavior.** First build in this comparison with explicit 14 kW checks in the decoded routines. Model handling, telemetry and grid-profile defaults change from `1144`. This is evidence of shared code across ratings, not approval to cross-flash. CRC32: `0D551781`.
- **[1144-1122](MCU2_SG5-12KLP3-V200x-1144-1122.bin) — Control and grid-profile rebuild.** Compared with standard `1140`, the fast interrupt routine is split, the co-processor program grows and multiple grid-profile parameters change. CRC32: `E2FA0BEE`.

## R25 variants

Keep the full suffix when identifying these files. They are not three successive updates to one branch.

- **[1150-R25-0312](MCU2_SG5-12KLP3-V200x-1150-R25-0312.bin) — Older R25 line.** Closely resembles `1140-R25`, with updates to the main loop and settings handling. It retains the smaller co-processor program and lacks the later explicit 14 kW comparisons. CRC32: `21C26217`.
- **[1148-1150R25](MCU2_SG5-12KLP3-V200x-1148-1150R25.bin) — 1147-like R25 variant.** Retains the newer rating-dependent paths. A substantial RAM control routine is split into two; the filename does not mean this is the same binary as `1150-R25-0312`. CRC32: `8684F7C6`.
- **[1140-R25-1007](MCU2_SG5-12KLP3-V200x-1140-R25-1007.bin) — Distinct from standard 1140.** Both images are 261,120 bytes. The R25 build changes a control factor from 1.10 to 1.14 and a grid-curve parameter from 90 to 150. CRC32: `FE458700` (standard `1140`: `B2B33391`).

## Early builds

- **[1140-0824](MCU2_SG5-12KLP3-V200x-1140-0824.bin)** — Standard `1140` reference. Revises control and communication routines relative to `1137`; distinguish it from the same-number R25 variant above. CRC32: `B2B33391`.
- **[1137-0710](MCU2_SG5-12KLP3-V200x-1137-0710.bin)** — Adds grid-preset routines and revises existing voltage and timer defaults. CRC32: `083E1586`.
- **[1135-0609](MCU2_SG5-12KLP3-V200x-1135-0609.bin)** — Small change from `1132`: lowers a threshold applied to three absolute phase measurements from `17920` to `16640`. These are internal counts, not a trip current in amperes. CRC32: `39DF0C1F`.
- **[1132-0513](MCU2_SG5-12KLP3-V200x-1132-0513.bin)** — Revises RAM-resident switching routines, telemetry and settings handling. A control constant changes from `6000` to `6500`; its user-facing units were not established. CRC32: `88206C3F`.
- **[1131-0414](MCU2_SG5-12KLP3-V200x-1131-0414.bin)** — Broader update to the main control loop and preset routines, including changes to limit and timer constants. CRC32: `31B9DE4C`.
- **[1128-230201](MCU2_SG5-12KLP3-V200x-1128-230201.bin)** — Close relative of `1127`, with changes concentrated in the fast control loop and the routine that prepares telemetry. CRC32: `2E825673`.
- **[1127-230103](MCU2_SG5-12KLP3-V200x-1127-230103.bin)** — Larger communication and telemetry build than `1123`. Register handling expands, and several selector checks change from `17` to `20`. CRC32: `D3DDB688`.
- **[1123-1026](MCU2_SG5-12KLP3-V200x-1123-1026.bin)** — Revises settings-copy lengths and reorganizes part of the control code. No individual menu feature was identified. CRC32: `18443880`.
- **[1121-0903](MCU2_SG5-12KLP3-V200x-1121-0903.bin)** — Earliest DSP image in this folder; the comparison baseline, not a release with a known list of additions. CRC32: `9BC1365F`.

### How to read these notes

These are comparisons of the binaries static analysis (TI C28x), not manufacturer release notes or hardware tests. Branch relationships are inferred from code similarity. CRC32 identifies the archived build; it does not establish compatibility. Return to the [Repository README](../../README.md) or [Firmware Index](../../model_index.md) for file sizes and hardware markers.
