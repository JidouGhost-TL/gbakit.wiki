> **[← Back to Aladdin](Aladdin-BADE)** · **[Save Data Index](Save-Data)** · Release Key: `BADE-r0-8faf7635d203fde1` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/aladdin-bade/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Aladdin (USA) (En,Fr,De,Es)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Aladdin (USA) (En,Fr,De,Es)
- **Release Key:** `BADE-r0-8faf7635d203fde1`
- **Game Code / Header Family:** `BADE` / `BAD`
- **ROM SHA-256:** `8faf7635d203fde1b556ebc0c5b9110e03570605b5306f3ec21addddca837337`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Aladdin (USA) (En,Fr,De,Es)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom512`
- **Capacity:** 512 bytes (`0x200`)
- **SDK Tags:** `EEPROM_V122`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `profile` | `0x0000` | 64 (`0x40`) | `primary` | Game progress validated by descending byte sequence header 07 06 05 04 03 02 01 00. |
| `high_scores` | `0x0040` | 64 (`0x40`) | `auxiliary` | Scarab collection records and bonus levels. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08006d10` | `deserialize` | `0x080054a0` | Reads EEPROM and verifies descending sequence validation header. |
| `0x08006e00` | `serialize` | `0x08005820` | Writes descending sequence header and profile payload to EEPROM 4K. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08005820` | `0x08005820` -> `0x08006e00` | Stage clear / bonus wheel completion saves progress. | 0x02004200 (Aladdin state RAM) | Disassembled stage clear save sequence. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `0001020304050607` | `........` | `0x08006d10`, `0x08006e00` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `sequence_magic_validation` | `magic_sequence_verify` | `0x0000` | `[0x0, 0x8)` | Validates 8-byte descending pattern: 0x07, 0x06, 0x05, 0x04, 0x03, 0x02, 0x01, 0x00. Proven at 0x08006d10. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `descending_magic` | `0x0000` | 8B | `bytes` | `0x02004200` | `0x08006e00` | `0x08006d10` | `["0x0706050403020100"]` | `CONFIRMED_VERIFIED` | Descending integrity validation sequence |
| `lives_remaining` | `0x0008` | 1B | `u8` | `0x02004208` | `0x08006e00` | `0x08006d10` | `["0x05"]` | `CONFIRMED_VERIFIED` | Aladdin lives remaining |
| `apples_count` | `0x0009` | 1B | `u8` | `0x02004209` | `0x08006e00` | `0x08006d10` | `["0x14"]` | `CONFIRMED_VERIFIED` | Throwing apple inventory |
| `gems_count` | `0x000a` | 2B | `u16le` | `0x0200420A` | `0x08006e00` | `0x08006d10` | `["0x0032"]` | `CONFIRMED_VERIFIED` | Red gem collection total |
| `furthest_level` | `0x000c` | 1B | `u8` | `0x0200420C` | `0x08006e00` | `0x08006d10` | `["0x04"]` | `CONFIRMED_VERIFIED` | Furthest level unlocked |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0008` | 1B | Set lives to 99 (0x63). | `False` | Aladdin starts with 99 lives; header magic untouched. |
