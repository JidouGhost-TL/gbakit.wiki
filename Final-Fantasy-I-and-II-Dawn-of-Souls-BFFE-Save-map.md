> **[← Back to Final Fantasy I & II - Dawn of Souls](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE)** · **[Save Data Index](Save-Data)** · Release Key: `BFFE-r0-6d13e8c0be823b59` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-i-and-ii-dawn-of-souls-bffe/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Final Fantasy I & II - Dawn of Souls (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Final Fantasy I & II - Dawn of Souls (USA)
- **Release Key:** `BFFE-r0-6d13e8c0be823b59`
- **Game Code / Header Family:** `BFFE` / `BFF`
- **ROM SHA-256:** `6d13e8c0be823b59128f73a1197ea94e77da4be36181fa81622384a3250b86a8`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Final Fantasy I & II - Dawn of Souls (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V112`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_1` | `0x0000` | 8192 (`0x2000`) | `primary` | FF1/FF2 File 1 with FF12 magic and 32-bit sum at 0x10. |
| `slot_2` | `0x2000` | 8192 (`0x2000`) | `primary` | File 2. |
| `slot_3` | `0x4000` | 8192 (`0x2000`) | `primary` | File 3. |
| `quick_save` | `0x6000` | 8192 (`0x2000`) | `backup` | Quick save slot. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08015340` | `checksum` | `0x08015420`, `0x08015550` | Computes 32-bit sum over party record. |
| `0x08015420` | `deserialize` | `0x0800b210` | Validates slot integrity. |
| `0x08015550` | `serialize` | `0x0800b340` | Writes party stats, Gil, and equipment. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x0800b340` | `0x0800b340` -> `0x08015550` -> `0x08015340` | World map or Inn save commits party state. | 0x03002500 (gPartyRecord) | Ghidra decompile of save routine. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `46463132` | `FF12` | `0x08015420` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_sum32` | `sum32_le` | `0x0010` | `[0x14, 0x2000)` | 32-bit sum across [0x14..0x2000). Verified at 0x08015340. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `magic_ff12` | `0x0000` | 4B | `ascii` | `0x03002500` | `0x08015550` | `0x08015420` | `["FF12"]` | `CONFIRMED_VERIFIED` | FF12 magic identifier |
| `party_gil` | `0x0014` | 4B | `u32_le` | `0x03002514` | `0x08015550` | `0x08015420` | `["0x000F423F"]` | `CONFIRMED_VERIFIED` | Total party Gil |
| `warrior_hp` | `0x0018` | 2B | `u16_le` | `0x03002518` | `0x08015550` | `0x08015420` | `["0x03E7"]` | `CONFIRMED_VERIFIED` | Warrior current HP |
| `warrior_level` | `0x001a` | 1B | `u8` | `0x0300251A` | `0x08015550` | `0x08015420` | `["0x32"]` | `CONFIRMED_VERIFIED` | Warrior level |
| `steps_count` | `0x001c` | 4B | `u32_le` | `0x0300251C` | `0x08015550` | `0x08015420` | `["0x00010000"]` | `CONFIRMED_VERIFIED` | Total overland step counter |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0014` | 4B | Set party Gil to 999999 (0x000F423F). | `True` | Party has maximum Gil. |
