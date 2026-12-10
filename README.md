# Deye & Solarman Firmware Archive

Binary-verified firmware repository for Deye hybrid inverters, microinverters, battery BMS modules, and Solarman/Deye communication loggers, organized strictly by **hardware compatibility family**.

---

## Before You Flash

- **Never mix inverter families:** Single-phase LV (`LP1`), 3-phase LV (`LP3`), and 3-phase HV (`HP3`) firmwares are **not interchangeable**, even when they run on the same STM32F407 or TI C28x MCU.
- **Check your HMI board revision:**
  - On 3-phase LV (`LP3`), **Standard** (`01 FF FF` / `FF FF FF`) and **P1** (`00 05 02` / `FF 05 02`) display builds have different bootloader markers.
  - On 3-phase HV (`HP3`), **`V2001`** (~450 KB STM32F407) and **`V200C`** (1.8 MB emWin board, different flash/SRAM map) are physically different boards.
- **Higher build numbers are not always newer features:** Check the changelog before updating — for example, `C0A7` (3P LV HMI) is an older feature tree than `C059`/`C071`, `1150-R25` (3P LV DSP) follows `1140-R25` rather than `1147`, and `C051` (3P HV HMI) omits smart-device menus present in `C050`.
- **Match exact DSP sub-branches:** On 1-phase/split-phase LV `8K–12K` DSPs (`52xx` vs `60xx`, `B0xx` vs `B2xx`, `A0xx` vs `A2xx`), sub-branches are separate hardware/code builds — match your inverter's existing 4-hex prefix.


---

## Filename Convention

| Prefix | Component | Description |
|---|---|---|
| `MCU1_` | **HMI / Display** | Inverter touchscreen controller (STM32F407 or emWin board) or microinverter MCU |
| `MCU2_` | **DSP / Main** | Inverter power-stage & grid-protection controller (TI TMS320 C28x) |
| `MCU3_` | **Battery BMS** | Deye LV (`LVESS02/03/04`) or HV (`HVCUE16`) battery management unit |
| `MCU5_` | **Fonts / Lang** | External SPI flash font tables and HMI language packs |
| `LOG_` | **Logger / Comms** | Wi-Fi, BLE, Ethernet, EV, or microinverter communication stick/module |

Model tokens encode the binary-verified supported power range and inverter family — for example:
- `SG5-20KLP3` = 5–20 kW, 3-phase low-voltage (`LP3`)
- `SG3.6-18KLP1` = 3.6–18 kW, 1-phase / split-phase low-voltage (`LP1`)
- `SG5-80KHP3` = 5–80 kW, 3-phase high-voltage (`HP3`)

---

## Repository Directory & Changelogs

### 3-Phase Low-Voltage Hybrid Inverters (`SUN-5K..20K-SG04LP3 / SG05LP3`)

| Folder | Component | Files | Hardware / Notes | Changelog |
|---|---|---:|---|---|
| [`INVERTER_3PH_LV_LP3/DSP_SG5-12KLP3/`](INVERTER_3PH_LV_LP3/DSP_SG5-12KLP3/) | DSP (`MCU2`) | 22 | TI C28x (`V200x`, `1121`–`1190`, incl. `R25` branch) | [`DSP_CHANGELOG.md`](INVERTER_3PH_LV_LP3/DSP_SG5-12KLP3/DSP_CHANGELOG.md) |
| [`INVERTER_3PH_LV_LP3/HMI_Standard/`](INVERTER_3PH_LV_LP3/HMI_Standard/) | HMI (`MCU1`) | 23 | Standard STM32F407 board (`C030`–`C071-1`, `V1003-C049`, `C0A7`) | [`HMI_CHANGELOG.md`](INVERTER_3PH_LV_LP3/HMI_Standard/HMI_CHANGELOG.md) |
| [`INVERTER_3PH_LV_LP3/HMI_P1/`](INVERTER_3PH_LV_LP3/HMI_P1/) | HMI (`MCU1`) | 4 | P1 STM32F407 board (`C05E-T1-P1`–`C073-P1`, `tid=0x02`) | [`HMI_CHANGELOG.md`](INVERTER_3PH_LV_LP3/HMI_P1/HMI_CHANGELOG.md) |
| [`INVERTER_3PH_LV_LP3/Lang/`](INVERTER_3PH_LV_LP3/Lang/) | Language (`MCU5`) | 1 | Ukrainian SPI language pack (`V1003-CK`) | — |

### 3-Phase High-Voltage Hybrid Inverters (`SUN-5K..80K-SG01HP3 / SG02HP3`)

| Folder | Component | Files | Hardware / Notes | Changelog |
|---|---|---:|---|---|
| [`INVERTER_3PH_HV_HP3/DSP_SG15-25KHP3/`](INVERTER_3PH_HV_HP3/DSP_SG15-25KHP3/) | DSP (`MCU2`) | 12 | TI C28x 15–25 kW (`V300x` `hw=0x30FF` + wildcard `F094`) | [`DSP_CHANGELOG.md`](INVERTER_3PH_HV_HP3/DSP_SG15-25KHP3/DSP_CHANGELOG.md) |
| [`INVERTER_3PH_HV_HP3/DSP_SG30-50KHP3/`](INVERTER_3PH_HV_HP3/DSP_SG30-50KHP3/) | DSP (`MCU2`) | 9 | TI C28x 30–50 kW (`V310x`, `hw=0x31FF`) | [`DSP_CHANGELOG.md`](INVERTER_3PH_HV_HP3/DSP_SG30-50KHP3/DSP_CHANGELOG.md) |
| [`INVERTER_3PH_HV_HP3/DSP_SG60-80KHP3/`](INVERTER_3PH_HV_HP3/DSP_SG60-80KHP3/) | DSP (`MCU2`) | 3 | TI C28x 60–80 kW (`V340x`, `hw=0x34FF`) | [`DSP_CHANGELOG.md`](INVERTER_3PH_HV_HP3/DSP_SG60-80KHP3/DSP_CHANGELOG.md) |
| [`INVERTER_3PH_HV_HP3/HMI_V2001_STM32F4/`](INVERTER_3PH_HV_HP3/HMI_V2001_STM32F4/) | HMI (`MCU1`) | 9 | Standard STM32F407 HV board (`V2001`, `C027`–`C053`) | [`HMI_CHANGELOG.md`](INVERTER_3PH_HV_HP3/HMI_V2001_STM32F4/HMI_CHANGELOG.md) |
| [`INVERTER_3PH_HV_HP3/HMI_V200C_emWin/`](INVERTER_3PH_HV_HP3/HMI_V200C_emWin/) | HMI (`MCU1`) | 1 | Newer 1.8 MB emWin HV board (`V200C`, `C03D`, `hw=0x0002/0x02`) | [`HMI_CHANGELOG.md`](INVERTER_3PH_HV_HP3/HMI_V200C_emWin/HMI_CHANGELOG.md) |

### 1-Phase & Split-Phase Low-Voltage Hybrid Inverters (`SUN-3.6K..18K-SG0xLP1`)

| Folder | Component | Files | Hardware / Notes | Changelog |
|---|---|---:|---|---|
| [`INVERTER_1PH_LV_LP1/HMI_LP1/`](INVERTER_1PH_LV_LP1/HMI_LP1/) | HMI (`MCU1`) | 13 | STM32F407 1P/split-phase LV (`V0000`/`V0003`: `C362–C363` 3.6–16 kW, `C369+` 3.6–18 kW; `C384+` EV/LoRa gen) | [`HMI_CHANGELOG.md`](INVERTER_1PH_LV_LP1/HMI_LP1/HMI_CHANGELOG.md) |
| [`INVERTER_1PH_LV_LP1/DSP_SG3.6KLP1/`](INVERTER_1PH_LV_LP1/DSP_SG3.6KLP1/) | DSP (`MCU2`) | 1 | 3.6 kW (`V2386`) | — |
| [`INVERTER_1PH_LV_LP1/DSP_SG5KLP1/`](INVERTER_1PH_LV_LP1/DSP_SG5KLP1/) | DSP (`MCU2`) | 4 | 5 kW (`V3382`–`V3387`) | — |
| [`INVERTER_1PH_LV_LP1/DSP_SG6KLP1/`](INVERTER_1PH_LV_LP1/DSP_SG6KLP1/) | DSP (`MCU2`) | 3 | 6 kW (`V4385`–`V4387`) | — |
| [`INVERTER_1PH_LV_LP1/DSP_SG8KLP1_EU/`](INVERTER_1PH_LV_LP1/DSP_SG8KLP1_EU/) | DSP (`MCU2`) | 5 | 8 kW EU (`V5382`–`V5390-R2`) | — |
| [`INVERTER_1PH_LV_LP1/DSP_SG8KLP1_52xx/`](INVERTER_1PH_LV_LP1/DSP_SG8KLP1_52xx/) | DSP (`MCU2`) | 5 | 8 kW `52xx` branch (`5222`–`5230-R2`) | — |
| [`INVERTER_1PH_LV_LP1/DSP_SG8KLP1_60xx/`](INVERTER_1PH_LV_LP1/DSP_SG8KLP1_60xx/) | DSP (`MCU2`) | 6 | 8 kW `60xx` branch (`6022`–`6030-R2`) | — |
| [`INVERTER_1PH_LV_LP1/DSP_SG10KLP1_B0xx/`](INVERTER_1PH_LV_LP1/DSP_SG10KLP1_B0xx/) | DSP (`MCU2`) | 7 | 10 kW `B0xx` branch (`B026`–`B030-R2`) | — |
| [`INVERTER_1PH_LV_LP1/DSP_SG10KLP1_B2xx/`](INVERTER_1PH_LV_LP1/DSP_SG10KLP1_B2xx/) | DSP (`MCU2`) | 2 | 10 kW `B2xx` branch (`B228-R1`, `B230-R2`) | — |
| [`INVERTER_1PH_LV_LP1/DSP_SG12KLP1_A0xx/`](INVERTER_1PH_LV_LP1/DSP_SG12KLP1_A0xx/) | DSP (`MCU2`) | 4 | 12 kW `A0xx` branch (`A026`–`A030-R2`) | — |
| [`INVERTER_1PH_LV_LP1/DSP_SG12KLP1_A2xx/`](INVERTER_1PH_LV_LP1/DSP_SG12KLP1_A2xx/) | DSP (`MCU2`) | 4 | 12 kW `A2xx` branch (`A226`–`A230-R2`) | — |
| [`INVERTER_1PH_LV_LP1/DSP_SG14KLP1/`](INVERTER_1PH_LV_LP1/DSP_SG14KLP1/) | DSP (`MCU2`) | 4 | 14 kW `C0xx` branch (`C026`–`C030-R2`) | — |
| [`INVERTER_1PH_LV_LP1/DSP_SG16KLP1/`](INVERTER_1PH_LV_LP1/DSP_SG16KLP1/) | DSP (`MCU2`) | 5 | 16 kW `90xx` branch (`9022`–`9030-R2`) | — |
| [`INVERTER_1PH_LV_LP1/DSP_SG18KLP1/`](INVERTER_1PH_LV_LP1/DSP_SG18KLP1/) | DSP (`MCU2`) | 3 | 18 kW `E0xx` branch (`E027`–`E030-R2`) | — |

### Battery BMS, Microinverters, Shared Fonts & Loggers

| Folder | Component | Files | Hardware / Notes |
|---|---|---:|---|
| [`BATTERY_LV_LVESS02/`](BATTERY_LV_LVESS02/) | LV BMS (`MCU3`) | 6 | Gen2 LV BMS (`V7.06.2`, SE-G5.1 Pro / RW-M6.1) |
| [`BATTERY_LV_LVESS03/`](BATTERY_LV_LVESS03/) | LV BMS (`MCU3`) | 3 | Gen3 LV BMS (`V7.08.1`) |
| [`BATTERY_LV_LVESS04/`](BATTERY_LV_LVESS04/) | LV BMS (`MCU3`) | 1 | Gen4 LV BMS (`V7.0A.1`) |
| [`BATTERY_HV_HVCUE16/`](BATTERY_HV_HVCUE16/) | HV BMS (`MCU3`) | 3 | 16-series HV BMS (`V7.07.1`, BOS-G) |
| [`MICROINVERTER_MI800G4/`](MICROINVERTER_MI800G4/) | Micro MCU (`MCU1`) | 1 | 800 W G4 microinverter (`hw=0xFF03`) |
| [`SHARED_MCU5_FONTS/`](SHARED_MCU5_FONTS/) | Fonts (`MCU5`) | 1 | Shared HMI SPI font pack (`0009-FFFE-CK`) |
| [`LOGGER_LSW3_HF_LPBX300/`](LOGGER_LSW3_HF_LPBX300/) | Logger (`LOG`) | 5 | Solarman LSW3 Wi-Fi (`HF-LPBX300`, ARM Cortex-M4) |
| [`LOGGER_LSW5_BL602/`](LOGGER_LSW5_BL602/) | Logger (`LOG`) | 7 | Solarman LSW5 / LSW5BLE (`HF-LPx70x1`, BL602 RISC-V) |
| [`LOGGER_ME_ETHERNET/`](LOGGER_ME_ETHERNET/) | Logger (`LOG`) | 1 | Solarman ME-0E Ethernet logger |
| [`LOGGER_DYDA_WiBLE/`](LOGGER_DYDA_WiBLE/) | Logger (`LOG`) | 9 | Deye DL1000B Wi-Fi+BLE logger (encrypted) |
| [`LOGGER_MW3_MICROINVERTER/`](LOGGER_MW3_MICROINVERTER/) | Comms (`LOG`) | 15 | Microinverter Wi-Fi modules (`MW3-15U`, `16U`, `SSL`) |
| [`LOGGER_MW4_EV_CSIP/`](LOGGER_MW4_EV_CSIP/) | Comms (`LOG`) | 2 | EV charger logger `MW4-01` & CSIP module `MW4C-14` |

---

## Disclaimer

All changelogs in this repository are based on static binary analysis (IDA Pro) and footer/checksum verification rather than official manufacturer release notes or live bench testing. Flashing mismatched firmware can brick an inverter or disable safety protections — always confirm your exact hardware model, board revision, and current firmware versions before updating.
