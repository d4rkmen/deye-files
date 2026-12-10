# Firmware Organized by Hardware Compatibility Family

Source: `fw_downloads`  
Unique Files: **204** across **35** hardware compatibility folders  
Binary Hardware Verification Warnings: **0**

## `BATTERY_HV_HVCUE16/` (3)

*Deye HV BMS 16-series (HW header V7.07.1, HVCUE16 / BOS-G)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU3_HVCUE16-1004-23B20N02.bin` | HVCUE16 | MCU3 | 338,944 | VALID | OK | `binary:bms(V7.07.1+HVCUE16)` |
| `MCU3_HVCUE16-1006-TP-25304N02.bin` | HVCUE16 | MCU3 | 370,688 | VALID | OK | `binary:bms(V7.07.1+HVCUE16)` |
| `MCU3_HVCUE16-1007-26107N01.bin` | HVCUE16 | MCU3 | 371,712 | VALID | OK | `binary:bms(V7.07.1+HVCUE16)` |

## `BATTERY_LV_LVESS02/` (6)

*Deye LV BMS Gen2 (HW header V7.06.2, LVESS_02: SE-G5.1 Pro / RW-M6.1)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU3_LVESS02-2008-24109N01.bin` | LVESS02 | MCU3 | 243,712 | VALID | OK | `binary:bms(V7.06.2+LVESS02)` |
| `MCU3_LVESS02-200B-24C24N01.bin` | LVESS02 | MCU3 | 254,976 | VALID | OK | `binary:bms(V7.06.2+LVESS02)` |
| `MCU3_LVESS02-200C-25313N01.bin` | LVESS02 | MCU3 | 257,024 | VALID | OK | `binary:bms(V7.06.2+LVESS02)` |
| `MCU3_LVESS02-200D-25702N01.bin` | LVESS02 | MCU3 | 261,120 | VALID | OK | `binary:bms(V7.06.2+LVESS02)` |
| `MCU3_LVESS02-20AA-24A12Z02.bin` | LVESS02 | MCU3 | 250,880 | VALID | OK | `binary:bms(V7.06.2+LVESS02)` |
| `MCU3_LVESS02-20D8-24626V02.bin` | LVESS02 | MCU3 | 245,760 | VALID | OK | `binary:bms(V7.06.2+LVESS02)` |

## `BATTERY_LV_LVESS03/` (3)

*Deye LV BMS Gen3 (HW header V7.08.1, LVESS_03)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU3_LVESS03-3006-23B02N02.bin` | LVESS03 | MCU3 | 247,808 | VALID | OK | `binary:bms(V7.08.1+LVESS03)` |
| `MCU3_LVESS03-3007-24626N02.bin` | LVESS03 | MCU3 | 257,024 | VALID | OK | `binary:bms(V7.08.1+LVESS03)` |
| `MCU3_LVESS03-300C-26414N01.bin` | LVESS03 | MCU3 | 278,528 | VALID | OK | `binary:bms(V7.08.1+LVESS03)` |

## `BATTERY_LV_LVESS04/` (1)

*Deye LV BMS Gen4 (HW header V7.0A.1, LVESS_04)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU3_LVESS04-4004-24C09N02.bin` | LVESS04 | MCU3 | 247,808 | VALID | OK | `binary:bms(V7.0A.1+LVESS04)` |

## `INVERTER_1PH_LV_LP1/DSP_SG10KLP1_B0xx/` (7)

*1PH/Split-phase LV 10 kW DSP (TI C28x, B0xx branch: reg13&0x200==0, NR10K59V)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG10KLP1-B026US-NC-NR10K59V.bin` | SG10KLP1 | MCU2 | 236,544 | VALID | OK | `binary:c28x-1ph-dsp(B0xx,NR10K)+ver-word` |
| `MCU2_SG10KLP1-B027US-NC-NR10K59V.bin` | SG10KLP1 | MCU2 | 238,592 | VALID | OK | `binary:c28x-1ph-dsp(B0xx,NR10K)+ver-word` |
| `MCU2_SG10KLP1-B028US-NC-NR10K59V-R1.bin` | SG10KLP1 | MCU2 | 245,760 | VALID | OK | `binary:c28x-1ph-dsp(B0xx,NR10K)+ver-word` |
| `MCU2_SG10KLP1-B028US-NC-NR10K59V-R2.bin` | SG10KLP1 | MCU2 | 247,808 | VALID | OK | `binary:c28x-1ph-dsp(B0xx,NR10K)+ver-word` |
| `MCU2_SG10KLP1-B028US-NC-NR10K59V-R3.bin` | SG10KLP1 | MCU2 | 247,808 | VALID | OK | `binary:c28x-1ph-dsp(B0xx,NR10K)+ver-word` |
| `MCU2_SG10KLP1-B029US-NC-NR10K59V-R2.bin` | SG10KLP1 | MCU2 | 254,976 | VALID | OK | `binary:c28x-1ph-dsp(B0xx,NR10K)+ver-word` |
| `MCU2_SG10KLP1-B030US-NC-NR10K59V-R2.bin` | SG10KLP1 | MCU2 | 257,024 | VALID | OK | `binary:c28x-1ph-dsp(B0xx,NR10K)+ver-word` |

## `INVERTER_1PH_LV_LP1/DSP_SG10KLP1_B2xx/` (2)

*1PH/Split-phase LV 10 kW DSP (TI C28x, B2xx branch: reg13&0x200!=0, NR10K59V)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG10KLP1-B228US-NC-NR10K59V-R1.bin` | SG10KLP1 | MCU2 | 245,760 | VALID | OK | `binary:c28x-1ph-dsp(B2xx,NR10K)+ver-word` |
| `MCU2_SG10KLP1-B230US-NC-NR10K59V-R2.bin` | SG10KLP1 | MCU2 | 257,024 | VALID | OK | `binary:c28x-1ph-dsp(B2xx,NR10K)+ver-word` |

## `INVERTER_1PH_LV_LP1/DSP_SG12KLP1_A0xx/` (4)

*1PH/Split-phase LV 12 kW DSP (TI C28x, A0xx branch: reg13&0x200==0, NR12K59V)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG12KLP1-A026US-NC-NR12K59V.bin` | SG12KLP1 | MCU2 | 236,544 | VALID | OK | `binary:c28x-1ph-dsp(A0xx,NR12K)+ver-word` |
| `MCU2_SG12KLP1-A028US-NC-NR12K59V-R1.bin` | SG12KLP1 | MCU2 | 245,760 | VALID | OK | `binary:c28x-1ph-dsp(A0xx,NR12K)+ver-word` |
| `MCU2_SG12KLP1-A028US-NC-NR12K59V-R2.bin` | SG12KLP1 | MCU2 | 246,784 | VALID | OK | `binary:c28x-1ph-dsp(A0xx,NR12K)+ver-word` |
| `MCU2_SG12KLP1-A030US-NC-NR12K59V-R2.bin` | SG12KLP1 | MCU2 | 257,024 | VALID | OK | `binary:c28x-1ph-dsp(A0xx,NR12K)+ver-word` |

## `INVERTER_1PH_LV_LP1/DSP_SG12KLP1_A2xx/` (4)

*1PH/Split-phase LV 12 kW DSP (TI C28x, A2xx branch: reg13&0x200!=0, NR12K59V)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG12KLP1-A226US-NC-NR12K59V.bin` | SG12KLP1 | MCU2 | 232,448 | VALID | OK | `binary:c28x-1ph-dsp(A2xx,NR12K)+ver-word` |
| `MCU2_SG12KLP1-A227US-NC-NR12K59V.bin` | SG12KLP1 | MCU2 | 238,592 | VALID | OK | `binary:c28x-1ph-dsp(A2xx,NR12K)+ver-word` |
| `MCU2_SG12KLP1-A228US-NC-NR12K59V-R1.bin` | SG12KLP1 | MCU2 | 245,760 | VALID | OK | `binary:c28x-1ph-dsp(A2xx,NR12K)+ver-word` |
| `MCU2_SG12KLP1-A230US-NC-NR12K59V-R2.bin` | SG12KLP1 | MCU2 | 257,024 | VALID | OK | `binary:c28x-1ph-dsp(A2xx,NR12K)+ver-word` |

## `INVERTER_1PH_LV_LP1/DSP_SG14KLP1/` (4)

*1PH/Split-phase LV 14 kW DSP (TI C28x, C0xx branch, NR14K59V)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG14KLP1-C026US-NC-NR14K59V.bin` | SG14KLP1 | MCU2 | 236,544 | VALID | OK | `binary:c28x-1ph-dsp(C0xx,NR14K)+ver-word` |
| `MCU2_SG14KLP1-C027US-NC-NR14K59V.bin` | SG14KLP1 | MCU2 | 238,592 | VALID | OK | `binary:c28x-1ph-dsp(C0xx,NR14K)+ver-word` |
| `MCU2_SG14KLP1-C028US-NC-NR14K59V-R1.bin` | SG14KLP1 | MCU2 | 245,760 | VALID | OK | `binary:c28x-1ph-dsp(C0xx,NR14K)+ver-word` |
| `MCU2_SG14KLP1-C030US-NC-NR14K59V-R2.bin` | SG14KLP1 | MCU2 | 257,024 | VALID | OK | `binary:c28x-1ph-dsp(C0xx,NR14K)+ver-word` |

## `INVERTER_1PH_LV_LP1/DSP_SG16KLP1/` (5)

*1PH/Split-phase LV 16 kW DSP (TI C28x, 90xx branch, NR16K59V)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG16KLP1-9022US-NC-NR16K59V.bin` | SG16KLP1 | MCU2 | 211,968 | VALID | OK | `binary:c28x-1ph-dsp(90xx,NR16K)+ver-word` |
| `MCU2_SG16KLP1-9026US-NC-NR16K59V.bin` | SG16KLP1 | MCU2 | 236,544 | VALID | OK | `binary:c28x-1ph-dsp(90xx,NR16K)+ver-word` |
| `MCU2_SG16KLP1-9027US-NC-NR16K59V.bin` | SG16KLP1 | MCU2 | 238,592 | VALID | OK | `binary:c28x-1ph-dsp(90xx,NR16K)+ver-word` |
| `MCU2_SG16KLP1-9028US-NC-NR16K59V-R1.bin` | SG16KLP1 | MCU2 | 245,760 | VALID | OK | `binary:c28x-1ph-dsp(90xx,NR16K)+ver-word` |
| `MCU2_SG16KLP1-9030US-NC-NR16K59V-R2.bin` | SG16KLP1 | MCU2 | 257,024 | VALID | OK | `binary:c28x-1ph-dsp(90xx,NR16K)+ver-word` |

## `INVERTER_1PH_LV_LP1/DSP_SG18KLP1/` (3)

*1PH/Split-phase LV 18 kW DSP (TI C28x, E0xx branch, NR18K59V)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG18KLP1-E027US-NC-NR18K59V.bin` | SG18KLP1 | MCU2 | 238,592 | VALID | OK | `binary:c28x-1ph-dsp(E0xx,NR18K)+ver-word` |
| `MCU2_SG18KLP1-E028US-NC-NR18K59V-R1.bin` | SG18KLP1 | MCU2 | 245,760 | VALID | OK | `binary:c28x-1ph-dsp(E0xx,NR18K)+ver-word` |
| `MCU2_SG18KLP1-E030US-NC-NR18K59V-R2.bin` | SG18KLP1 | MCU2 | 257,024 | VALID | OK | `binary:c28x-1ph-dsp(E0xx,NR18K)+ver-word` |

## `INVERTER_1PH_LV_LP1/DSP_SG3.6KLP1/` (1)

*1PH LV 3.6 kW DSP (TI C28x, V23xx)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG3.6KLP1-V2386-NR.bin` | SG3.6KLP1 | MCU2 | 204,800 | VALID | OK | `binary:c28x-1ph-dsp+ver-word` |

## `INVERTER_1PH_LV_LP1/DSP_SG5KLP1/` (4)

*1PH LV 5 kW DSP (TI C28x, V33xx, hw code 0x0204)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG5KLP1-V3382-NR.bin` | SG5KLP1 | MCU2 | 190,464 | VALID | OK | `binary:c28x-1ph-dsp+ver-word` |
| `MCU2_SG5KLP1-V3385-NR.bin` | SG5KLP1 | MCU2 | 200,704 | VALID | OK | `binary:c28x-1ph-dsp+ver-word` |
| `MCU2_SG5KLP1-V3386-NR.bin` | SG5KLP1 | MCU2 | 204,800 | VALID | OK | `binary:c28x-1ph-dsp+ver-word` |
| `MCU2_SG5KLP1-V3387-NR.bin` | SG5KLP1 | MCU2 | 206,848 | VALID | OK | `binary:c28x-1ph-dsp+ver-word` |

## `INVERTER_1PH_LV_LP1/DSP_SG6KLP1/` (3)

*1PH LV 6 kW DSP (TI C28x, V43xx, hw code 0x0206)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG6KLP1-V4385-NR.bin` | SG6KLP1 | MCU2 | 200,704 | VALID | OK | `binary:c28x-1ph-dsp+ver-word` |
| `MCU2_SG6KLP1-V4386-NR.bin` | SG6KLP1 | MCU2 | 204,800 | VALID | OK | `binary:c28x-1ph-dsp+ver-word` |
| `MCU2_SG6KLP1-V4387-NR.bin` | SG6KLP1 | MCU2 | 206,848 | VALID | OK | `binary:c28x-1ph-dsp+ver-word` |

## `INVERTER_1PH_LV_LP1/DSP_SG8KLP1_52xx/` (5)

*1PH/Split-phase LV 8 kW DSP (TI C28x, 52xx branch, NR8K59V)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG8KLP1-5222US-NC-NR8K59V.bin` | SG8KLP1 | MCU2 | 210,944 | VALID | OK | `binary:c28x-1ph-dsp(52xx,NR8K)+ver-word` |
| `MCU2_SG8KLP1-5226US-NC-NR8K59V.bin` | SG8KLP1 | MCU2 | 227,328 | VALID | OK | `binary:c28x-1ph-dsp(52xx,NR8K)+ver-word` |
| `MCU2_SG8KLP1-5227US-NC-NR8K59V.bin` | SG8KLP1 | MCU2 | 229,376 | VALID | OK | `binary:c28x-1ph-dsp(52xx,NR8K)+ver-word` |
| `MCU2_SG8KLP1-5228US-NC-NR8K59V-R1.bin` | SG8KLP1 | MCU2 | 234,496 | VALID | OK | `binary:c28x-1ph-dsp(52xx,NR8K)+ver-word` |
| `MCU2_SG8KLP1-5230US-NC-NR8K59V-R2.bin` | SG8KLP1 | MCU2 | 243,712 | VALID | OK | `binary:c28x-1ph-dsp(52xx,NR8K)+ver-word` |

## `INVERTER_1PH_LV_LP1/DSP_SG8KLP1_60xx/` (6)

*1PH/Split-phase LV 8 kW DSP (TI C28x, 60xx branch, NR8K59V)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG8KLP1-6022US-NC-NR8K59V.bin` | SG8KLP1 | MCU2 | 209,920 | VALID | OK | `binary:c28x-1ph-dsp(60xx,NR8K)+ver-word` |
| `MCU2_SG8KLP1-6023US-NC-NR8K59V.bin` | SG8KLP1 | MCU2 | 209,920 | VALID | OK | `binary:c28x-1ph-dsp(60xx,NR8K)+ver-word` |
| `MCU2_SG8KLP1-6026US-NC-NR8K59V.bin` | SG8KLP1 | MCU2 | 226,304 | VALID | OK | `binary:c28x-1ph-dsp(60xx,NR8K)+ver-word` |
| `MCU2_SG8KLP1-6027US-NC-NR8K59V.bin` | SG8KLP1 | MCU2 | 228,352 | VALID | OK | `binary:c28x-1ph-dsp(60xx,NR8K)+ver-word` |
| `MCU2_SG8KLP1-6028US-NC-NR8K59V-R1.bin` | SG8KLP1 | MCU2 | 233,472 | VALID | OK | `binary:c28x-1ph-dsp(60xx,NR8K)+ver-word` |
| `MCU2_SG8KLP1-6030US-NC-NR8K59V-R2.bin` | SG8KLP1 | MCU2 | 242,688 | VALID | OK | `binary:c28x-1ph-dsp(60xx,NR8K)+ver-word` |

## `INVERTER_1PH_LV_LP1/DSP_SG8KLP1_EU/` (5)

*1PH LV 8 kW EU DSP (TI C28x, V53xx)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG8KLP1-V5382-NR.bin` | SG8KLP1 | MCU2 | 190,464 | VALID | OK | `binary:c28x-1ph-dsp+ver-word` |
| `MCU2_SG8KLP1-V5386-NR.bin` | SG8KLP1 | MCU2 | 204,800 | VALID | OK | `binary:c28x-1ph-dsp+ver-word` |
| `MCU2_SG8KLP1-V5387-NR.bin` | SG8KLP1 | MCU2 | 206,848 | VALID | OK | `binary:c28x-1ph-dsp+ver-word` |
| `MCU2_SG8KLP1-V5388-NR-R1.bin` | SG8KLP1 | MCU2 | 212,992 | VALID | OK | `binary:c28x-1ph-dsp+ver-word` |
| `MCU2_SG8KLP1-V5390-NR-R2.bin` | SG8KLP1 | MCU2 | 231,424 | VALID | OK | `binary:c28x-1ph-dsp+ver-word` |

## `INVERTER_1PH_LV_LP1/HMI_LP1/` (13)

*1PH/split-phase LV HMI (STM32F407, V0000/V0003, hw_tag=0xFFFF, tid=0xFF; C362..C363=3.6-16 kW, C369+=3.6-18 kW)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU1_SG3.6-16KLP1-V0000-C362-CK.bin` | SG3.6-16KLP1 | MCU1 | 465,920 | VALID | OK | `binary:stm32f4-hmi-1plv(3.6-16kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG3.6-16KLP1-V0000-C363-CK.bin` | SG3.6-16KLP1 | MCU1 | 442,368 | VALID | OK | `binary:stm32f4-hmi-1plv(3.6-16kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG3.6-18KLP1-V0000-C369-CK.bin` | SG3.6-18KLP1 | MCU1 | 458,752 | VALID | OK | `binary:stm32f4-hmi-1plv(3.6-18kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG3.6-18KLP1-V0000-C36B-CK.bin` | SG3.6-18KLP1 | MCU1 | 458,752 | VALID | OK | `binary:stm32f4-hmi-1plv(3.6-18kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG3.6-18KLP1-V0000-C36D-CK.bin` | SG3.6-18KLP1 | MCU1 | 459,776 | VALID | OK | `binary:stm32f4-hmi-1plv(3.6-18kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG3.6-18KLP1-V0000-C36E-CK.bin` | SG3.6-18KLP1 | MCU1 | 462,848 | VALID | OK | `binary:stm32f4-hmi-1plv(3.6-18kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG3.6-18KLP1-V0000-C36F-CK.bin` | SG3.6-18KLP1 | MCU1 | 460,800 | VALID | OK | `binary:stm32f4-hmi-1plv(3.6-18kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG3.6-18KLP1-V0000-C370-CK.bin` | SG3.6-18KLP1 | MCU1 | 461,824 | VALID | OK | `binary:stm32f4-hmi-1plv(3.6-18kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG3.6-18KLP1-V0000-C372-CK.bin` | SG3.6-18KLP1 | MCU1 | 470,016 | VALID | OK | `binary:stm32f4-hmi-1plv(3.6-18kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG3.6-18KLP1-V0000-C384-LoraNEW14-CK.bin` | SG3.6-18KLP1 | MCU1 | 475,136 | VALID | OK | `binary:stm32f4-hmi-1plv(3.6-18kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG3.6-18KLP1-V0000-C386-LoraNEW-0928-CK.bin` | SG3.6-18KLP1 | MCU1 | 468,992 | VALID | OK | `binary:stm32f4-hmi-1plv(3.6-18kW,hw=0xFF01,tid=0xFF)` |
| `MCU1_SG3.6-18KLP1-V0000-C387-CK.bin` | SG3.6-18KLP1 | MCU1 | 470,016 | VALID | OK | `binary:stm32f4-hmi-1plv(3.6-18kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG3.6-18KLP1-V0003-C371-CK.bin` | SG3.6-18KLP1 | MCU1 | 463,872 | VALID | OK | `binary:stm32f4-hmi-1plv(3.6-18kW,hw=0xFFFF,tid=0xFF)` |

## `INVERTER_3PH_HV_HP3/DSP_SG15-25KHP3/` (12)

*3PH HV 15-25 kW DSP (TI C28x, hw_tag=0x30FF/wildcard F094, tid=0x05)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG15-25KHP3-V300x-1077-0620.bin` | SG15-25KHP3 | MCU2 | 279,552 | VALID | OK | `binary:c28x-dsp(hw=0x30FF,tid=0x05)` |
| `MCU2_SG15-25KHP3-V300x-1086-1030.bin` | SG15-25KHP3 | MCU2 | 292,864 | VALID | OK | `binary:c28x-dsp(hw=0x30FF,tid=0x05)` |
| `MCU2_SG15-25KHP3-V300x-1087-1223.bin` | SG15-25KHP3 | MCU2 | 296,960 | VALID | OK | `binary:c28x-dsp(hw=0x30FF,tid=0x05)` |
| `MCU2_SG15-25KHP3-V300x-1091-0124.bin` | SG15-25KHP3 | MCU2 | 299,008 | VALID | OK | `binary:c28x-dsp(hw=0x30FF,tid=0x05)` |
| `MCU2_SG15-25KHP3-V300x-1095-0407.bin` | SG15-25KHP3 | MCU2 | 302,080 | VALID | OK | `binary:c28x-dsp(hw=0x30FF,tid=0x05)` |
| `MCU2_SG15-25KHP3-V300x-1096-0416.bin` | SG15-25KHP3 | MCU2 | 302,080 | VALID | OK | `binary:c28x-dsp(hw=0x30FF,tid=0x05)` |
| `MCU2_SG15-25KHP3-V300x-1098-0709.bin` | SG15-25KHP3 | MCU2 | 304,128 | VALID | OK | `binary:c28x-dsp(hw=0x30FF,tid=0x05)` |
| `MCU2_SG15-25KHP3-V300x-1110-0212.bin` | SG15-25KHP3 | MCU2 | 318,464 | VALID | OK | `binary:c28x-dsp(hw=0x30FF,tid=0x05)` |
| `MCU2_SG15-25KHP3-V300x-1122-0526.bin` | SG15-25KHP3 | MCU2 | 318,464 | VALID | OK | `binary:c28x-dsp(hw=0x30FF,tid=0x05)` |
| `MCU2_SG15-25KHP3-V300x-1134-0921.bin` | SG15-25KHP3 | MCU2 | 333,824 | VALID | OK | `binary:c28x-dsp(hw=0x30FF,tid=0x05)` |
| `MCU2_SG15-25KHP3-V300x-1135-1012-Released.bin` | SG15-25KHP3 | MCU2 | 333,824 | VALID | OK | `binary:c28x-dsp(hw=0x30FF,tid=0x05)` |
| `MCU2_SG15-25KHP3-V3x0x-F094-250723.bin` | SG15-25KHP3 | MCU2 | 314,368 | VALID | OK | `binary:c28x-wildcard+code-match(SG15-25KHP3:2589>LP3:1266)` |

## `INVERTER_3PH_HV_HP3/DSP_SG30-50KHP3/` (9)

*3PH HV 30-50 kW DSP (TI C28x, hw_tag=0x31FF, tid=0x05)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG30-50KHP3-V310x-1061-0814.bin` | SG30-50KHP3 | MCU2 | 261,120 | VALID | OK | `binary:c28x-dsp(hw=0x31FF,tid=0x05)` |
| `MCU2_SG30-50KHP3-V310x-1083-0826.bin` | SG30-50KHP3 | MCU2 | 294,912 | VALID | OK | `binary:c28x-dsp(hw=0x31FF,tid=0x05)` |
| `MCU2_SG30-50KHP3-V310x-1087-1223.bin` | SG30-50KHP3 | MCU2 | 302,080 | VALID | OK | `binary:c28x-dsp(hw=0x31FF,tid=0x05)` |
| `MCU2_SG30-50KHP3-V310x-1095-0407.bin` | SG30-50KHP3 | MCU2 | 307,200 | VALID | OK | `binary:c28x-dsp(hw=0x31FF,tid=0x05)` |
| `MCU2_SG30-50KHP3-V310x-1096-0416.bin` | SG30-50KHP3 | MCU2 | 307,200 | VALID | OK | `binary:c28x-dsp(hw=0x31FF,tid=0x05)` |
| `MCU2_SG30-50KHP3-V310x-1098-0709.bin` | SG30-50KHP3 | MCU2 | 310,272 | VALID | OK | `binary:c28x-dsp(hw=0x31FF,tid=0x05)` |
| `MCU2_SG30-50KHP3-V310x-1100-1121.bin` | SG30-50KHP3 | MCU2 | 317,440 | VALID | OK | `binary:c28x-dsp(hw=0x31FF,tid=0x05)` |
| `MCU2_SG30-50KHP3-V310x-1110-0212.bin` | SG30-50KHP3 | MCU2 | 325,632 | VALID | OK | `binary:c28x-dsp(hw=0x31FF,tid=0x05)` |
| `MCU2_SG30-50KHP3-V310x-1135-1012-Released.bin` | SG30-50KHP3 | MCU2 | 342,016 | VALID | OK | `binary:c28x-dsp(hw=0x31FF,tid=0x05)` |

## `INVERTER_3PH_HV_HP3/DSP_SG60-80KHP3/` (3)

*3PH HV 60-80 kW DSP (TI C28x, hw_tag=0x34FF, tid=0x05)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG60-80KHP3-V340x-1408-0624.bin` | SG60-80KHP3 | MCU2 | 300,032 | VALID | OK | `binary:c28x-dsp(hw=0x34FF,tid=0x05)` |
| `MCU2_SG60-80KHP3-V340x-1421-1219.bin` | SG60-80KHP3 | MCU2 | 313,344 | VALID | OK | `binary:c28x-dsp(hw=0x34FF,tid=0x05)` |
| `MCU2_SG60-80KHP3-V340x-1447-0921.bin` | SG60-80KHP3 | MCU2 | 319,488 | VALID | OK | `binary:c28x-dsp(hw=0x34FF,tid=0x05)` |

## `INVERTER_3PH_HV_HP3/HMI_V2001_STM32F4/` (9)

*3PH HV HMI standard STM32F407 (~450 KB, App 0x0800C000, hw=0x02FF or 0xFFFF/0x02; 5-80 kW)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU1_SG5-80KHP3-V2001-C027-CK.bin` | SG5-80KHP3 | MCU1 | 416,768 | VALID | OK | `binary:stm32f4-hmi-hv(5-80kW,hw=0x02FF,tid=0xFF)` |
| `MCU1_SG5-80KHP3-V2001-C032-CK.bin` | SG5-80KHP3 | MCU1 | 424,960 | VALID | OK | `binary:stm32f4-hmi-hv(5-80kW,hw=0x02FF,tid=0xFF)` |
| `MCU1_SG5-80KHP3-V2001-C03E-CK-Released.bin` | SG5-80KHP3 | MCU1 | 442,368 | VALID | OK | `binary:stm32f4-hmi-hv(5-80kW,hw=0x02FF,tid=0xFF)` |
| `MCU1_SG5-80KHP3-V2001-C040-T3-CK.bin` | SG5-80KHP3 | MCU1 | 437,248 | VALID | OK | `binary:stm32f4-hmi-hv(5-80kW,hw=0x02FF,tid=0xFF)` |
| `MCU1_SG5-80KHP3-V2001-C048-0804-CK.bin` | SG5-80KHP3 | MCU1 | 446,464 | VALID | OK | `binary:stm32f4-hmi-hv(5-80kW,hw=0x02FF,tid=0xFF)` |
| `MCU1_SG5-80KHP3-V2001-C04D-1205-CK.bin` | SG5-80KHP3 | MCU1 | 450,560 | VALID | OK | `binary:stm32f4-hmi-hv(5-80kW,hw=0x02FF,tid=0xFF)` |
| `MCU1_SG5-80KHP3-V2001-C050-CK2.bin` | SG5-80KHP3 | MCU1 | 471,040 | VALID | OK | `binary:stm32f4-hmi-hv(5-80kW,hw=0x02FF,tid=0xFF)` |
| `MCU1_SG5-80KHP3-V2001-C051-T1-CK.bin` | SG5-80KHP3 | MCU1 | 452,608 | VALID | OK | `binary:stm32f4-hmi-hv(5-80kW,hw=0x02FF,tid=0xFF)` |
| `MCU1_SG5-80KHP3-V2001-C053-0907-CK.bin` | SG5-80KHP3 | MCU1 | 464,896 | VALID | OK | `binary:stm32f4-hmi-hv(5-80kW,hw=0xFFFF,tid=0x02)` |

## `INVERTER_3PH_HV_HP3/HMI_V200C_emWin/` (1)

*3PH HV HMI newer 1.8 MB emWin board (1 MB SRAM SP=0x200Fxxxx, App 0x08010000, hw=0x0002/0x02; 5-80 kW)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU1_SG5-80KHP3-V200C-C03D-0901-CK.bin` | SG5-80KHP3 | MCU1 | 1,828,864 | VALID | OK | `binary:stm32-emWin-hv(5-80kW,SP=200F2A38,hw=0x0002,tid=0x02)` |

## `INVERTER_3PH_LV_LP3/DSP_SG5-12KLP3/` (22)

*3PH LV DSP (TI C28x, SG04LP3/SG05LP3 5-12 kW family, hw_tag=0xFFFF, tid=0x05)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU2_SG5-12KLP3-V200x-1121-0903.bin` | SG5-12KLP3 | MCU2 | 232,448 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1123-1026.bin` | SG5-12KLP3 | MCU2 | 233,472 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1127-230103.bin` | SG5-12KLP3 | MCU2 | 253,952 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1128-230201.bin` | SG5-12KLP3 | MCU2 | 254,976 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1131-0414.bin` | SG5-12KLP3 | MCU2 | 258,048 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1132-0513.bin` | SG5-12KLP3 | MCU2 | 259,072 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1135-0609.bin` | SG5-12KLP3 | MCU2 | 259,072 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1137-0710.bin` | SG5-12KLP3 | MCU2 | 260,096 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1140-0824.bin` | SG5-12KLP3 | MCU2 | 261,120 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1140-R25-1007.bin` | SG5-12KLP3 | MCU2 | 261,120 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1144-1122.bin` | SG5-12KLP3 | MCU2 | 267,264 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1146-0528.bin` | SG5-12KLP3 | MCU2 | 274,432 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1147-0614.bin` | SG5-12KLP3 | MCU2 | 274,432 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1148-1150R25.bin` | SG5-12KLP3 | MCU2 | 274,432 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1150-R25-0312.bin` | SG5-12KLP3 | MCU2 | 262,144 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1151-1220.bin` | SG5-12KLP3 | MCU2 | 289,792 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1170-0322.bin` | SG5-12KLP3 | MCU2 | 292,864 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1172-0408.bin` | SG5-12KLP3 | MCU2 | 294,912 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1175-1127.bin` | SG5-12KLP3 | MCU2 | 306,176 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1184-0627.bin` | SG5-12KLP3 | MCU2 | 318,464 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1185-0923.bin` | SG5-12KLP3 | MCU2 | 318,464 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |
| `MCU2_SG5-12KLP3-V200x-1190-0930.bin` | SG5-12KLP3 | MCU2 | 317,440 | VALID | OK | `binary:c28x-dsp(hw=0xFFFF,tid=0x05)+ver-word` |

## `INVERTER_3PH_LV_LP3/HMI_P1/` (4)

*3PH LV HMI P1 hardware revision (STM32F407, byte[EOF-10]=0x05, tid=0x02; 5-20 kW)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU1_SG5-20KLP3-V1001-C05E-T1-P1-CK.bin` | SG5-20KLP3 | MCU1 | 453,632 | VALID | OK | `binary:stm32f4-hmi-3plv+P1(5-20kW,hw=0x0005,tid=0x02)` |
| `MCU1_SG5-20KLP3-V1001-C05F-P1-CK.bin` | SG5-20KLP3 | MCU1 | 461,824 | VALID | OK | `binary:stm32f4-hmi-3plv+P1(5-20kW,hw=0xFF05,tid=0x02)` |
| `MCU1_SG5-20KLP3-V1001-C060-0918-P1-CK.bin` | SG5-20KLP3 | MCU1 | 460,800 | VALID | OK | `binary:stm32f4-hmi-3plv+P1(5-20kW,hw=0x0005,tid=0x02)` |
| `MCU1_SG5-20KLP3-V1001-C073-P1-CK.bin` | SG5-20KLP3 | MCU1 | 465,920 | VALID | OK | `binary:stm32f4-hmi-3plv+P1(5-20kW,hw=0xFF05,tid=0x02)` |

## `INVERTER_3PH_LV_LP3/HMI_Standard/` (23)

*3PH LV HMI (STM32F407, non-P1 boards: hw_tag=0x01FF/0xFFFF, tid=0xFF; C030..C043=5-12 kW, C047+=5-20 kW)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU1_SG5-12KLP3-V1001-C030-CK.bin` | SG5-12KLP3 | MCU1 | 428,032 | VALID | OK | `binary:stm32f4-hmi-3plv(5-12kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG5-12KLP3-V1001-C031-CK.bin` | SG5-12KLP3 | MCU1 | 435,200 | VALID | OK | `binary:stm32f4-hmi-3plv(5-12kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG5-12KLP3-V1001-C032-CK.bin` | SG5-12KLP3 | MCU1 | 436,224 | VALID | OK | `binary:stm32f4-hmi-3plv(5-12kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG5-12KLP3-V1001-C034-CK.bin` | SG5-12KLP3 | MCU1 | 443,392 | VALID | OK | `binary:stm32f4-hmi-3plv(5-12kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG5-12KLP3-V1001-C037-CK.bin` | SG5-12KLP3 | MCU1 | 445,440 | VALID | OK | `binary:stm32f4-hmi-3plv(5-12kW,hw=0x01FF,tid=0xFF)` |
| `MCU1_SG5-12KLP3-V1001-C038-CK.bin` | SG5-12KLP3 | MCU1 | 429,056 | VALID | OK | `binary:stm32f4-hmi-3plv(5-12kW,hw=0x01FF,tid=0xFF)` |
| `MCU1_SG5-12KLP3-V1001-C03C-CK.bin` | SG5-12KLP3 | MCU1 | 431,104 | VALID | OK | `binary:stm32f4-hmi-3plv(5-12kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG5-12KLP3-V1001-C03E-CK-rev841f5c.bin` | SG5-12KLP3 | MCU1 | 431,104 | VALID | OK | `binary:stm32f4-hmi-3plv(5-12kW,hw=0x01FF,tid=0xFF)` |
| `MCU1_SG5-12KLP3-V1001-C03E-CK.bin` | SG5-12KLP3 | MCU1 | 431,104 | VALID | OK | `binary:stm32f4-hmi-3plv(5-12kW,hw=0x01FF,tid=0xFF)` |
| `MCU1_SG5-12KLP3-V1001-C03F-CK.bin` | SG5-12KLP3 | MCU1 | 431,104 | VALID | OK | `binary:stm32f4-hmi-3plv(5-12kW,hw=0x01FF,tid=0xFF)` |
| `MCU1_SG5-12KLP3-V1001-C041-CK.bin` | SG5-12KLP3 | MCU1 | 433,152 | VALID | OK | `binary:stm32f4-hmi-3plv(5-12kW,hw=0x01FF,tid=0xFF)` |
| `MCU1_SG5-12KLP3-V1001-C042-CK.bin` | SG5-12KLP3 | MCU1 | 443,392 | VALID | OK | `binary:stm32f4-hmi-3plv(5-12kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG5-12KLP3-V1001-C043-CK.bin` | SG5-12KLP3 | MCU1 | 433,152 | VALID | OK | `binary:stm32f4-hmi-3plv(5-12kW,hw=0x01FF,tid=0xFF)` |
| `MCU1_SG5-20KLP3-V1001-C047-CK.bin` | SG5-20KLP3 | MCU1 | 442,368 | VALID | OK | `binary:stm32f4-hmi-3plv(5-20kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG5-20KLP3-V1001-C048-CK.bin` | SG5-20KLP3 | MCU1 | 438,272 | VALID | OK | `binary:stm32f4-hmi-3plv(5-20kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG5-20KLP3-V1001-C049-CK3.bin` | SG5-20KLP3 | MCU1 | 438,272 | VALID | OK | `binary:stm32f4-hmi-3plv(5-20kW,hw=0xFFFF,tid=0xFF)` |
| `MCU1_SG5-20KLP3-V1001-C051-CK.bin` | SG5-20KLP3 | MCU1 | 444,416 | VALID | OK | `binary:stm32f4-hmi-3plv(5-20kW,hw=0x01FF,tid=0xFF)` |
| `MCU1_SG5-20KLP3-V1001-C059.bin` | SG5-20KLP3 | MCU1 | 450,560 | VALID | OK | `binary:stm32f4-hmi-3plv(5-20kW,hw=0x01FF,tid=0xFF)` |
| `MCU1_SG5-20KLP3-V1001-C05A.bin` | SG5-20KLP3 | MCU1 | 450,560 | VALID | OK | `binary:stm32f4-hmi-3plv(5-20kW,hw=0x01FF,tid=0xFF)` |
| `MCU1_SG5-20KLP3-V1001-C070-CK6.bin` | SG5-20KLP3 | MCU1 | 471,040 | VALID | OK | `binary:stm32f4-hmi-3plv(5-20kW,hw=0x01FF,tid=0xFF)` |
| `MCU1_SG5-20KLP3-V1001-C071-1-CK.bin` | SG5-20KLP3 | MCU1 | 475,136 | VALID | OK | `binary:stm32f4-hmi-3plv(5-20kW,hw=0x01FF,tid=0xFF)` |
| `MCU1_SG5-20KLP3-V1001-C0A7-CK.bin` | SG5-20KLP3 | MCU1 | 435,200 | VALID | OK | `binary:stm32f4-hmi-3plv(5-20kW,hw=0x01FF,tid=0xFF)` |
| `MCU1_SG5-20KLP3-V1003-C049-CK.bin` | SG5-20KLP3 | MCU1 | 438,272 | VALID | OK | `binary:stm32f4-hmi-3plv(5-20kW,hw=0x01FF,tid=0xFF)` |

## `INVERTER_3PH_LV_LP3/Lang/` (1)

*3PH LV HMI language pack (MCU5, SPI flash)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU5_SG5-20KLP3-Lang-Ukr-V1003-CK.bin` | SG5-20KLP3 | MCU5 | 12,288 | VALID | OK | `binary:lang-pack(id=6)` |

## `LOGGER_DYDA_WiBLE/` (9)

*Deye DL1000B Wi-Fi+BLE logger (encrypted image)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `LOG_DYDA-WiBLE-1.5.0.bin` | DYDA-WiBLE | LOG | 1,259,168 | UNVERIFIED | OK | `binary:encrypted+filename` |
| `LOG_DYDA-WiBLE-1.5.1.bin` | DYDA-WiBLE | LOG | 1,263,840 | UNVERIFIED | OK | `binary:encrypted+filename` |
| `LOG_DYDA-WiBLE-1.6.0.bin` | DYDA-WiBLE | LOG | 1,265,696 | UNVERIFIED | OK | `binary:encrypted+filename` |
| `LOG_DYDA-WiBLE-1.6.1.bin` | DYDA-WiBLE | LOG | 1,282,848 | UNVERIFIED | OK | `binary:encrypted+filename` |
| `LOG_DYDA-WiBLE-1.6.2.bin` | DYDA-WiBLE | LOG | 1,282,976 | UNVERIFIED | OK | `binary:encrypted+filename` |
| `LOG_DYDA-WiBLE-1.6.9.bin` | DYDA-WiBLE | LOG | 1,282,976 | UNVERIFIED | OK | `binary:encrypted+filename` |
| `LOG_DYDA-WiBLE-1.7.0.bin` | DYDA-WiBLE | LOG | 1,364,192 | UNVERIFIED | OK | `binary:encrypted+filename` |
| `LOG_DYDA-WiBLE-1.7.1.bin` | DYDA-WiBLE | LOG | 1,406,816 | UNVERIFIED | OK | `binary:encrypted+filename` |
| `LOG_DYDA-WiBLE-1.7.2.bin` | DYDA-WiBLE | LOG | 1,430,176 | UNVERIFIED | OK | `binary:encrypted+filename` |

## `LOGGER_LSW3_HF_LPBX300/` (5)

*Solarman LSW3 Wi-Fi loggers (HF-LPBX300 / RDA5981 ARM Cortex-M4)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `LOG_LSW3-15-1.53.bin` | LSW3-15 | LOG | 434,719 | VALID | OK | `binary:HF-LPBX300+lzma-id(LSW3_15_270A_1.53)` |
| `LOG_LSW3-32U-1.07.bin` | LSW3-32U | LOG | 402,976 | VALID | OK | `binary:HF-LPBX300+lzma-id(LSW3_32U_5406_1.07)` |
| `LOG_LSW3-32U-1.0B.bin` | LSW3-32U | LOG | 402,790 | VALID | OK | `binary:HF-LPBX300+lzma-id(LSW3_32U_5406_1.0B)` |
| `LOG_LSW3_SS_04-00.00.00.07.bin` | LSW3_SS_04 | LOG | 479,505 | VALID | OK | `binary:HF-LPBX300+lzma-id(LSW3_32_5406_SS_04_00.00.00.07)` |
| `LOG_LSW3_SS_04-00.00.00.0B.bin` | LSW3_SS_04 | LOG | 478,480 | VALID | OK | `binary:HF-LPBX300+lzma-id(LSW3_32_5406_SS_04_00.00.00.0B)` |

## `LOGGER_LSW5_BL602/` (7)

*Solarman LSW5 / LSW5BLE Wi-Fi+BLE loggers (HF-LPx70x1 / BL602 RISC-V)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `LOG_LSW5BLE-02B0-1.07-D1.bin` | LSW5BLE-02B0 | LOG | 495,228 | VALID | OK | `binary:HF-LPx70x1+lzma-id(LSW5BLE_17_02B0_1.07-D1)` |
| `LOG_LSW5BLE-1E20-1.02.bin` | LSW5BLE-1E20 | LOG | 466,963 | VALID | OK | `binary:HF-LPx70x1+lzma-id(LSW5BLE_17_1E20_1.02)` |
| `LOG_LSW5BLE-1E20-1.06.bin` | LSW5BLE-1E20 | LOG | 467,793 | VALID | OK | `binary:HF-LPx70x1+lzma-id(LSW5BLE_17_1E20_1.06)` |
| `LOG_LSW5BLE-3202-1.10-D1.bin` | LSW5BLE-3202 | LOG | 494,134 | VALID | OK | `binary:HF-LPx70x1+lzma-id(LSW5BLE_17_3202_1.10-D1)` |
| `LOG_LSW5BLE-3202-1.12-D1.bin` | LSW5BLE-3202 | LOG | 538,751 | VALID | OK | `binary:HF-LPx70x1+lzma-id(LSW5BLE_17_3202_1.12_D1)` |
| `LOG_LSW5_SS_04-00.00.00.11.bin` | LSW5_SS_04 | LOG | 615,665 | VALID | OK | `binary:HF-LPx70x1+lzma-id(LSW5_32_5406_SS_04_00.00.00.11)` |
| `LOG_LSW5_SS_04-00.00.00.13.bin` | LSW5_SS_04 | LOG | 616,472 | VALID | OK | `binary:HF-LPx70x1+lzma-id(LSW5_32_5406_SS_04_00.00.00.13)` |

## `LOGGER_ME_ETHERNET/` (1)

*Solarman ME-0E Ethernet logger (raw ARM binary)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `LOG_ME-0E-4.0C.bin` | ME-0E | LOG | 409,600 | UNVERIFIED | OK | `binary:arm-logger-strings` |

## `LOGGER_MW3_MICROINVERTER/` (15)

*Microinverter Wi-Fi comms modules MW3-15U/16U/SSL (HF-LPBX300)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `LOG_MW3-15U-1.47.bin` | MW3-15U | LOG | 437,991 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_15U_5406_1.47)` |
| `LOG_MW3-15U-1.471.bin` | MW3-15U | LOG | 438,282 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_15U_5406_1.471)` |
| `LOG_MW3-15U-1.49R.bin` | MW3-15U | LOG | 443,522 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_15U_5406_1.49R)` |
| `LOG_MW3-16U-1.50.bin` | MW3-16U | LOG | 445,153 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_16U_5406_1.50)` |
| `LOG_MW3-16U-1.53.bin` | MW3-16U | LOG | 446,429 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_16U_5406_1.53)` |
| `LOG_MW3-16U-1.56.bin` | MW3-16U | LOG | 449,164 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_16U_5406_1.56)` |
| `LOG_MW3-16U-1.57-D3.bin` | MW3-16U | LOG | 450,614 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_16U_5406_1.57-D3)` |
| `LOG_MW3-16U-1.57.bin` | MW3-16U | LOG | 449,702 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_16U_5406_1.57)` |
| `LOG_MW3-16U-1.57PT.bin` | MW3-16U | LOG | 449,692 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_16U_5406_1.57PT)` |
| `LOG_MW3-16U-1.60.bin` | MW3-16U | LOG | 399,717 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_16U_5406_1.60)` |
| `LOG_MW3-16U-1.62PT.bin` | MW3-16U | LOG | 400,970 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_16U_5406_1.62PT)` |
| `LOG_MW3-16U-2.04.bin` | MW3-16U | LOG | 455,886 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_16U_5406_2.04)` |
| `LOG_MW3-16U-2.06.bin` | MW3-16U | LOG | 455,856 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_16U_5406_2.06)` |
| `LOG_MW3-16U-2.32-D1.bin` | MW3-16U | LOG | 458,582 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_16U_5406_2.32-D1)` |
| `LOG_MW3-SSL-1.0B.bin` | MW3-SSL | LOG | 479,307 | VALID | OK | `binary:HF-LPBX300+lzma-id(MW3_SSL_5408_1.0B)` |

## `LOGGER_MW4_EV_CSIP/` (2)

*EV charger logger MW4-01 (0x5429, BL602) & CSIP module MW4C-14 (HF-LPD100X)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `LOG_MW4C-14-1.14.bin` | MW4C-14 | LOG | 488,976 | VALID | OK | `binary:HF-LPD100X` |
| `LOG_MW4_01_SS_04-00.00.00.0B.bin` | MW4_01_SS_04 | LOG | 602,451 | VALID | OK | `binary:HF-LPx70x1+lzma-id(MW4_01_5429_SS_04_00.00.00.0B)` |

## `MICROINVERTER_MI800G4/` (1)

*Microinverter 800 W G4 MCU (hw_tag=0xFF03, tid=0xFF)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU1_MI800G4-V0319.bin` | MI800G4 | MCU1 | 71,680 | VALID | OK | `binary:footer(hw=0xFF03,tid=0xFF)` |

## `SHARED_MCU5_FONTS/` (1)

*Shared HMI LCD/OLED font pack (MCU5, usable across LV/HV HMIs)*

| File | Model | MCU | Size | Verify | HW Check | Binary Evidence |
|---|---|---|---:|---|---|---|
| `MCU5_FONT-0009-FFFE-CK.bin` | FONT | MCU5 | 124,928 | VALID | OK | `binary:footer(hw=0xFFFF,tid=0xFF)` |

