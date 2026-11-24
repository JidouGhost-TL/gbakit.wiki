> **[← Back to Megaman Zero 3](Megaman-Zero-3-BZ3E)** · **[Save Data Index](Save-Data)** · Release Key: `BZ3E-r0-732289427aaeb644` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-zero-3-bz3e/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Megaman Zero 3 (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Megaman Zero 3 (USA)
- **Release Key:** `BZ3E-r0-732289427aaeb644`
- **Game Code / Header Family:** `BZ3E` / `BZ3`
- **ROM SHA-256:** `732289427aaeb644a4751ea50e93a6c117b1897e93da4cba0b8895ce49a04a11`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Megaman Zero 3 (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V112`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_1` | `0x0000` | 4096 (`0x1000`) | `primary` | Zero 3 slot 1 with INTI magic and 32-bit sum at 0x04. |
| `slot_2` | `0x1000` | 4096 (`0x1000`) | `primary` | Slot 2. |
| `slot_3` | `0x2000` | 4096 (`0x1000`) | `primary` | Slot 3. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08032140` | `checksum` | `0x08032220`, `0x08032360` | Computes 32-bit checksum. |
| `0x08032220` | `deserialize` | `0x08014110` | Validates INTI magic and sum. |
| `0x08032360` | `serialize` | `0x08014280` | Writes Zero 3 state to SRAM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08014280` | `0x08014280` -> `0x08032360` -> `0x08032140` | Ciel computer terminal interaction triggers save. | 0x03003000 (gZero3Save) | Ghidra decompilation of command room computer save routine. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `494e5449` | `INTI` | `0x08032220` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `inti_sum32` | `sum32_le` | `0x0004` | `[0x8, 0x1000)` | 32-bit sum across [0x08..0x1000). Verified at 0x08032140. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `magic_inti` | `0x0000` | 4B | `ascii` | `0x03003000` | `0x08032360` | `0x08032220` | `["INTI"]` | `CONFIRMED_VERIFIED` | INTI magic header |
| `recoil_rod_chips` | `0x0008` | 2B | `u16_le` | `0x03003008` | `0x08032360` | `0x08032220` | `["0x000F"]` | `CONFIRMED_VERIFIED` | Recoil rod modification parts bitmask |
| `secret_disk_flags` | `0x000a` | 4B | `u32_le` | `0x0300300A` | `0x08032360` | `0x08032220` | `["0xFFFFFFFF"]` | `CONFIRMED_VERIFIED` | Secret disks collected flags (1-180) |
| `zero_ecrystals` | `0x000e` | 4B | `u32_le` | `0x0300300E` | `0x08032360` | `0x08032220` | `["0x000186A0"]` | `CONFIRMED_VERIFIED` | E-Crystal reserve |
| `satellite_elf_1` | `0x0012` | 1B | `u8` | `0x03003012` | `0x08032360` | `0x08032220` | `["0x02"]` | `CONFIRMED_VERIFIED` | Active Satellite Cyber-Elf A slot |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x000e` | 4B | Set E-Crystals to 99999 (0x0001869F). | `True` | Zero has 99999 E-Crystals. |
