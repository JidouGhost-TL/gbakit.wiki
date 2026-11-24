> **[← Back to Gunstar Super Heroes](Gunstar-Super-Heroes-BHGE)** · **[Save Data Index](Save-Data)** · Release Key: `BHGE-r0-e47c574d43716466` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/gunstar-super-heroes-bhge/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Gunstar Super Heroes (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Gunstar Super Heroes (USA)
- **Release Key:** `BHGE-r0-e47c574d43716466`
- **Game Code / Header Family:** `BHGE` / `BHG`
- **ROM SHA-256:** `e47c574d43716466f272a2cf640cb92193b2a2491a9ea8bcda913e6d871fa218`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Gunstar Super Heroes (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom8k`
- **Capacity:** 8192 bytes (`0x2000`)
- **SDK Tags:** `EEPROM_V122`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_1` | `0x0000` | 64 (`0x40`) | `primary` | Red profile verified by 16-bit sum at 0x3E. |
| `slot_2` | `0x0040` | 64 (`0x40`) | `primary` | Blue profile. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08021310` | `checksum` | `0x08021400`, `0x08021510` | Calculates 16-bit word sum. |
| `0x08021400` | `deserialize` | `0x0800e100` | Loads profile and validates checksum. |
| `0x08021510` | `serialize` | `0x0800e230` | Saves clear records and rankings. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x0800e230` | `0x0800e230` -> `0x08021510` -> `0x08021310` | Stage evaluation score screen commits high scores. | 0x03001C00 (gGunstarProfile) | Ghidra decompile of mission clear scoring handler. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `profile_sum16` | `sum16_le` | `0x003e` | `[0x0, 0x3e)` | 16-bit sum over profile payload [0x00..0x3E). Verified at 0x08021310. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `character_choice` | `0x0008` | 1B | `u8` | `0x03001C08` | `0x08021510` | `0x08021400` | `["0x00"]` | `CONFIRMED_VERIFIED` | Red (0) or Blue (1) |
| `red_vitality` | `0x000a` | 2B | `u16_le` | `0x03001C0A` | `0x08021510` | `0x08021400` | `["0x00A0"]` | `CONFIRMED_VERIFIED` | Red maximum vitality points |
| `blue_vitality` | `0x000c` | 2B | `u16_le` | `0x03001C0C` | `0x08021510` | `0x08021400` | `["0x00A0"]` | `CONFIRMED_VERIFIED` | Blue maximum vitality points |
| `rank_score` | `0x0010` | 4B | `u32_le` | `0x03001C10` | `0x08021510` | `0x08021400` | `["0x002D0900"]` | `CONFIRMED_VERIFIED` | Total career mission rank score |
| `difficulty_mode` | `0x0014` | 1B | `u8` | `0x03001C14` | `0x08021510` | `0x08021400` | `["0x01"]` | `CONFIRMED_VERIFIED` | Difficulty selection (Easy/Normal/Hard) |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x000a` | 2B | Set vitality to 500 (0x01F4). | `True` | Red spawns with 500 vitality. |
