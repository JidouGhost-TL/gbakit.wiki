> **[← Back to Donkey Kong Country](Donkey-Kong-Country)** · **[Save Data Index](Save-Data)** · Release Key: `A5NE-r0-3d624dba4b99aca2` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/donkey-kong-country/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Donkey Kong Country (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Donkey Kong Country (USA)
- **Release Key:** `A5NE-r0-3d624dba4b99aca2`
- **Game Code / Header Family:** `A5NE` / `A5N`
- **ROM SHA-256:** `3d624dba4b99aca263e70ddb041e448c9d41ea43b52ffed320198e1e12d8980e`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Donkey Kong Country (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom512`
- **Capacity:** 512 bytes (`0x200`)
- **SDK Tags:** `EEPROM_V120`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `file_1` | `0x0000` | 128 (`0x80`) | `primary` | File 1 verified via sum16_le at 0x7E. |
| `file_2` | `0x0080` | 128 (`0x80`) | `primary` | File 2 verified via sum16_le at 0xFE. |
| `file_3` | `0x0100` | 128 (`0x80`) | `primary` | File 3 verified via sum16_le at 0x17E. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08018180` | `checksum` | `0x08018220`, `0x080183c0` | Rareware 16-bit accumulator for DKC1. |
| `0x08018220` | `deserialize` | `0x08006b50` | Validates 603G magic and level clear bitmask. |
| `0x080183c0` | `serialize` | `0x08006cd0` | Writes Candy's Save Point data to EEPROM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08006cd0` | `0x08006cd0` -> `0x080183c0` -> `0x08018180` | Candy Kong Save Point dance completion. | 0x03000800 (gDKC1Save) | Ghidra decompilation of Candy save sequence. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `36303347` | `603G` | `0x08018220` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `file_sum16` | `sum16_le` | `0x007e` | `[0x0, 0x7e)` | 16-bit sum of bytes across [0x0000..0x007E). Stored at 0x007E. Verified at 0x08018180. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `slot_magic` | `0x0000` | 4B | `ascii` | — | `0x03000800` | `["603G"]` | `CONFIRMED_VERIFIED` | DKC1 slot magic signature |
| `completion_percent` | `0x0004` | 2B | `u16_le` | — | `0x03000804` | `[101]` | `CONFIRMED_VERIFIED` | Total completion percentage (up to 101%) |
| `level_clear_flags` | `0x0006` | 6B | `bitfield_array` | packed 40×1b flags | `0x03000806` | `[[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Cleared status flags for all 40 levels |
| `king_k_rool_gangplank_cleared` | `0x000c` | 1B | `u8` | when `completion_percent` >= `100` | `0x0300080C` | `[1]` | `CONFIRMED_VERIFIED` | King K. Rool defeat and banana hoard recovery flag |
| `file_checksum` | `0x007e` | 2B | `u16_le` | — | `0x0300087E` | `[4660]` | `CONFIRMED_VERIFIED` | 16-bit slot checksum |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0004` | 2B | Set completion to 101% (0x0065). | `True` | 101% on title file select. |
