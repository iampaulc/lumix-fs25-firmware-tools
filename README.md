# Panasonic Lumix DMC-FS25 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (5 864 functions / 253 987 lines of C)** for the **Panasonic Lumix DMC-FS25** (Venus Engine IV (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key across 18 verified Lumix models).
  - MD5 verified (`@0x040`): `9caa02d286f93a2261e6357a6a572d1e`.
  - Roundtrip verified: `SHA-256 = 74fc807c1c42f671b8613894d041a6d3fa919a8ff3efce5c1a32e432a1b09fd3`.
- **Full C Decompilation Included (`decompiled/fs25_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x75be0000`** (`mn10300:LE:32:default`).
  - **5 864 functions** decompiled (**99.97% clean**, **253 987 lines of C**, ~6.15 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 11 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/fs25_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x75be0000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 11 extracted partitions + `partitions.json` |
| `FS25_110.bin` / `FS25_110_DECRYPTED.bin` | Official & decrypted v1.10 firmware images |
| `FS25_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info FS25_110.bin
node lumix_fw_tool.mjs decrypt FS25_110.bin FS25_110_DECRYPTED.bin
node lumix_fw_tool.mjs scan FS25_110_DECRYPTED.bin
node lumix_fw_tool.mjs unpack FS25_110_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack FS25_110_DECRYPTED.bin decrypted_partitions FS25_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt FS25_MOD_DEC.bin FS25_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fs25_program.elf auto
```
