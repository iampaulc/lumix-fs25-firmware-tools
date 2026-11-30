# Panasonic Lumix DMC-FS25 - Reverse Engineering & Modding Blueprint

## 1. Hardware & Encryption Summary

- **Camera**: Panasonic Lumix DMC-FS25
- **SoC / CPU**: Venus Engine IV (MN103S / AM33) (`mn10300:LE:32:default`)
- **RTOS**: uITRON
- **Firmware**: `FS25_110.bin` (v1.10, `6489600` bytes / `0x630600`)
- **UPD Mode 2 Integrity**:
  - MD5 (`@0x040..0x04F`): `9caa02d286f93a2261e6357a6a572d1e` (100% verified)
  - Bit-for-bit roundtrip SHA-256: `74fc807c1c42f671b8613894d041a6d3fa919a8ff3efce5c1a32e432a1b09fd3`
- **SDRAM Load Address (VMA)**: `0x75be0000`
- **Ghidra 12.2 C Decompilation**: **5 864 functions** (**99.97% clean**, 253 987 lines, 6.15 MB) in `decompiled/fs25_program_all.c`

---

## 2. Partition Table (11 Partitions)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x2c0000` (2816 KB) | `0x00010000` |
| `02` | `storage` | `0x2c4600` | `0x0` (0 KB) | `0x00320000` |
| `03` | `eep_ow_a` | `0x2c4600` | `0x2000` (8 KB) | `0x00320000` |
| `04` | `eep_ow_b` | `0x2c6600` | `0x2000` (8 KB) | `0x00324000` |
| `05` | `eep_adj` | `0x2c8600` | `0x3000` (12 KB) | `0x00328000` |
| `06` | `eep_fix` | `0x2cb600` | `0x5000` (20 KB) | `0x0032b000` |
| `07` | `history` | `0x2d0600` | `0x10000` (64 KB) | `0x00330000` |
| `08` | `osdover` | `0x2e0600` | `0x180000` (1536 KB) | `0x00340000` |
| `09` | `osddata` | `0x460600` | `0x180000` (1536 KB) | `0x004c0000` |
| `10` | `frame_pack` | `0x5e0600` | `0x50000` (320 KB) | `0x00bd0000` |

---

## 3. Automated Firmware X-Ray (`lumix_fw_tool.mjs scan`)

```text
=== LUMIX FIRMWARE X-RAY: FS25 v1.10 ===
Partitions: 11
Program VMA (detected): 0x75be0000
Free Code Cave (0xFF) : 0x24d15c..0x2bffff (459.7 KB)
  DMC-          -> 0xff10:"DMC-FS25"
  .upd          -> 0x1f0141:"A:\\FS25e.upd", 0x1f014d:"A:\\FS25.upd"
  .AHX          -> 0x1fbfd5:"u\\FS25.AHX", 0x1fbfe0:"\\FS25E.AHX"
  FIRMWARE.BIN  -> 0x2142f1:"B:\\FIRMWARE.BIN", 0x214301:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x2142d3:"B:\\ROMDATA.BIN", 0x2142e2:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x2140c7:"B:\\SETUP.ADJ", 0x2140d5:"A:\\SETUP.ADJ", 0x2142b7:"uB:\\SETUP.ADJ"
  .RW2          -> 0x2143b0:".RW2", 0x2156ef:".RW2"
  .RAW          -> 0x2143aa:".RAW", 0x2156f5:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0x961cc
```
