# Deye three-phase HV: 15-25 kW DSP firmware changelog (MCU2)

These SG15-25KHP3 images all initialize the DSP series word to `3002` and the adjacent build word to the identifier linked below. That pair identifies the build in the binary; it does not establish which menus a particular HMI displays. The eleven `V300x` files carry hardware marker `0x30FF`. The `F094` file has a wildcard marker and is compared separately, not as an upgrade from `1135`.

## Numbered builds (`V300x`)

- **[1135-1012-Released](MCU2_SG15-25KHP3-V300x-1135-1012-Released.bin) - One default changes from 1134.** An exhaustive comparison finds only four changed 16-bit words: one initializer for RAM `0x8012` changes from `0` to `3333`, the build word advances, and the two footer checksum words change. All executable code and the co-processor program are identical. The setting and its units were not identified. CRC32: `75438693`.
- **[1134-0921](MCU2_SG15-25KHP3-V300x-1134-0921.bin)** - The co-processor program grows from 6,704 to 6,754 words relative to `1122`. This is the code baseline for `1135`, not just an earlier version label. CRC32: `016F0F4B`.
- **[1122-0526](MCU2_SG15-25KHP3-V300x-1122-0526.bin)** - Same overall file size as `1110`, but not a repack: the co-processor program grows from 6,650 to 6,704 words and the main DSP code differs. CRC32: `F3E2B8A8`.
- **[1110-0212](MCU2_SG15-25KHP3-V300x-1110-0212.bin)** - The image grows by 14 KiB from `1098`; only 20 words of that growth are in the co-processor program (6,630 to 6,650). CRC32: `641DFAE6`.
- **[1098-0709](MCU2_SG15-25KHP3-V300x-1098-0709.bin)** - First numbered build here after `1091` to change the co-processor program: 6,630 words instead of 6,612. CRC32: `5A40C826`.
- **[1096-0416](MCU2_SG15-25KHP3-V300x-1096-0416.bin)** - Same file size and byte-identical co-processor program as `1095`. The main DSP code changes and its startup routine moves; this is not a filename-only revision. CRC32: `995F3F65`.
- **[1095-0407](MCU2_SG15-25KHP3-V300x-1095-0407.bin)** - Main DSP code changes from `1091`, but the 6,612-word co-processor program is byte-for-byte identical despite moving in flash. CRC32: `EE2FD033`.
- **[1091-0124](MCU2_SG15-25KHP3-V300x-1091-0124.bin)** - Introduces the 6,612-word co-processor program retained in `1095` and `1096`, up from 6,556 words in `1087`. CRC32: `84CEE434`.
- **[1087-1223](MCU2_SG15-25KHP3-V300x-1087-1223.bin)** - The image is 4 KiB larger than `1086` and the main DSP code changes. The co-processor program is unchanged. CRC32: `339DFA48`.
- **[1086-1030](MCU2_SG15-25KHP3-V300x-1086-1030.bin)** - The co-processor program grows from 6,240 to 6,556 words relative to `1077`; this same program is present in `1087`. CRC32: `E97E4995`.
- **[1077-0620](MCU2_SG15-25KHP3-V300x-1077-0620.bin)** - Earliest numbered reference in this folder. Its startup code copies a 6,240-word co-processor program. CRC32: `FE493829`.

## Wildcard build (`V3x0x`)

- **[F094-250723](MCU2_SG15-25KHP3-V3x0x-F094-250723.bin) - Distinct build, not a universal image.** Its internal version pair is `3002-F094`, but its hardware marker is `0xFFFF` rather than `0x30FF`. Among the numbered images, `1095` shares the most normalized IDA function signatures with it (117 of `F094`'s 189 distinct signatures of at least ten instructions). Its 6,314-word co-processor program matches none of the eleven. Similarity does not establish direct ancestry or board compatibility. CRC32: `C36883C0`.

**Evidence:** CRC32 values are the recomputed payload checksums verified against each file's footer. No specific change to an LCD setting, grid limit or transfer time was established from these static comparisons. Return to the [Repository README](../../README.md) or [Firmware Index](../../model_index.md).
