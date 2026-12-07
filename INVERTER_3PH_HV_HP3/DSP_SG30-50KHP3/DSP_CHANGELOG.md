# Deye 3-phase HV: 30-50 kW HP3 DSP firmware changelog (MCU2)

These notes compare the `V310x` images in this folder. Each entry is compared with the next lower build number listed here, not necessarily its release predecessor. The findings describe what the DSP code does differently; they are not manufacturer release notes, compatibility guidance, or measurements on an inverter.

## What changed

- **[1135-1012-Released](MCU2_SG30-50KHP3-V310x-1135-1012-Released.bin) - Two configuration fields are programmed differently.** The same setup routine preserves the top two bits of each word and sets the remaining bits to `100` instead of `50`. The writes go to word addresses `0x4B51` and `0x4B53` in both builds. The file grew, but the code block copied to RAM got smaller. The field values are not established as percentages or physical units. CRC32: `34B4D90C`.
- **[1110-0212](MCU2_SG30-50KHP3-V310x-1110-0212.bin) - An internal setup value drops from `500` to `300`.** All three paths through the matched setup routine write the new value to the same field; the neighboring field still receives `200`. Two routines call this setup code. No user setting or unit was identified for it. CRC32: `C51D1CA3`.
- **[1100-1121](MCU2_SG30-50KHP3-V310x-1100-1121.bin) - More working memory is cleared during initialization.** The first zero-fill in a matched routine grows from 20 to 40 words and moves to a different buffer address. Several later zero-fills in the same routine also change length. This is an initialization change, not evidence of more storage available to the user. CRC32: `44C4F29F`.
- **[1098-0709](MCU2_SG30-50KHP3-V310x-1098-0709.bin) - Two more words are cleared in a shared buffer.** The zero-fill starting at word address `0xC6C0` grows from 194 to 196 words. In a separate dispatch routine, a comparison changes from `0` to `4`; input `0` is handled earlier, and input `4` bypasses the call in both versions. The changed comparison alone does not establish a new operating mode. CRC32: `2AA5CC37`.
- **[1096-0416](MCU2_SG30-50KHP3-V310x-1096-0416.bin) - Same file size as 1095, but not the same firmware.** A setup routine now writes `0xFFFF` to an additional field just before returning; the old routine returned without that write. The startup copy to RAM also grows by 45 words. CRC32: `F9800F99`.
- **[1095-0407](MCU2_SG30-50KHP3-V310x-1095-0407.bin) - One calculation path now uses `5` instead of `50`.** When an internal selector is `4`, the routine checks a stored value and, if needed, writes `5` before recalculating. In `1087` both the check and the write used `50`. The calculation is visible in the code; what the selector represents on the inverter is not. CRC32: `598C1DCE`.
- **[1087-1223](MCU2_SG30-50KHP3-V310x-1087-1223.bin) - An internal selector now distinguishes `2` from the fallback value.** In `1083` the routine tested `1` twice: input `1` took the first branch, and input `2` fell through to a stored `0`. The second test now checks `2` and stores `2` for that input. Both builds write the result to `0xC0E2`; no named mode was identified. CRC32: `70EAD0E4`.
- **[1083-0826](MCU2_SG30-50KHP3-V310x-1083-0826.bin) - Larger RAM code block, smaller zero-fill in one helper.** Startup copies 30,170 words to RAM, up from 26,138 in `1061`. Separately, a two-buffer clearing routine now zeros 64 words in its first buffer instead of 86; its second fill remains two words. CRC32: `1EF9E0A4`.
- **[1061-0814](MCU2_SG30-50KHP3-V310x-1061-0814.bin) - Comparison baseline.** Startup copies a 26,138-word block to RAM at `0x10000` and calls into it. There is no earlier image in this folder against which to identify additions. CRC32: `87F8EC37`.

## Evidence and coverage

Each original was checksummed in full. A private copy of **each of the nine** was loaded separately in headless IDA Pro 9.5 using `tms32028`, with flash starting at word address `0x84000`. The opening long branch was followed to startup. In each image the flash source, copy length, RAM destination (`0x10000`) and subsequent call into the copied range were traced. C28x addresses and copy lengths below are in **16-bit words**; file sizes and byte differences are in **bytes**.

| Build | File bytes | Unequal bytes at shared offsets | RAM copy (words) | Unique routine matches | Example IDA word address in this build |
|---|---:|---:|---:|---:|---|
| 1061 | 261,120 | - | 26,138 | - | `0x962FA`: startup copy call |
| 1083 | 294,912 | 248,255 | 30,170 | 136 | `0x8D8B0`: repeat count 63, followed by a zero store |
| 1087 | 302,080 | 276,104 | 31,187 | 176 | `0x90C23-0x90C34`: selector tests and result stores |
| 1095 | 307,200 | 279,470 | 31,939 | 182 | `0x98434-0x98449`: selector, compare, store and multiply |
| 1096 | 307,200 | 277,112 | 31,984 | 207 | `0x91566`: added store; `0x997F3`: copy call |
| 1098 | 310,272 | 283,372 | 32,046 | 195 | `0x8CCFC`: repeat count 195, followed by a zero store |
| 1100 | 317,440 | 288,382 | 32,390 | 193 | `0x8B1A2`: repeat count 39, followed by a zero store |
| 1110 | 325,632 | 296,195 | 32,638 | 186 | `0x92642`, `0x9264C`, `0x92656`: three writes of 300 |
| 1135 | 342,016 | 307,604 | 31,458 | 186 | `0x9C7AA-0x9C7B3`: two mask-and-write sequences |

**Byte differences:** Compared with the row above. Bytes beyond the shorter file are excluded. A moved routine can change thousands of bytes at fixed offsets without changing its behavior.

**Routine matches:** Counts are candidate matches, **not counts of unchanged routines**. Each pair has the same sequence of at least six decoded instructions, register choices and operand forms, unique on both sides; literal values and absolute targets are ignored at this stage. The examples above were checked against the actual operands, surrounding branches, stores or callees. The added `1096` store was identified by aligning the surrounding instructions rather than requiring an exact shape match. On C28x, a repeat count of `N` executes the following store `N + 1` times.

Coverage is all files and all eight adjacent file comparisons, not every execution path. The sampled flash routines and directly called RAM entries do not cover all indirect calls, interrupts or data tables. The notes do not establish changes to power limits, grid certification, or compatibility. No firmware was executed on hardware or flashed. Listed CRC32 values cover the payload specified by the Deye footer, not the complete file. They do not establish board compatibility. Return to the [Repository README](../../README.md) or [Firmware Index](../../model_index.md).
