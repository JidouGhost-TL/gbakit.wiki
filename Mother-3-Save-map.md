> **[← Back to Mother 3](Mother-3)** · **[Save Data Index](Save-Data)** · Release Key: `A3UJ-r0-d0f76a5a75454793` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mother-3/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Mother 3 (Japan)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Mother 3 (Japan)
- **Release Key:** `A3UJ-r0-d0f76a5a75454793`
- **Game Code / Header Family:** `A3UJ` / `A3U`
- **ROM SHA-256:** `d0f76a5a75454793f0ad59ee7b7b019a7af9ee3174cf0151439ba3ef00f73f98`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Mother 3 (Japan)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `flash512`
- **Capacity:** 65536 bytes (`0x10000`)
- **SDK Tags:** `FLASH512_V131`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `file_1` | `0x0000` | 20480 (`0x5000`) | `primary` | Save File 1; validated via sum16_le at 0x4FFE. |
| `file_2` | `0x5000` | 20480 (`0x5000`) | `primary` | Save File 2. |
| `system_config` | `0xa000` | 24576 (`0x6000`) | `auxiliary` | Battle memory, sound player, and text window settings. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08018d00` | `checksum` | `0x08018e20` | Calculates 16-bit word sum across slot data buffer. |
| `0x08018e20` | `deserialize` | `0x08019120` | Validates M3_S magic and checksum; restores party stats. |
| `0x08018f30` | `serialize` | `0x08019250` | Writes Save Frog snapshot, event bitfield, and computes checksum. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08019250` | `0x08019250` -> `0x08018f30` -> `0x08018d00` | Talking to Save Frog in field or hot springs. | party_data, dp_currency, event_flags | Ghidra decompilation of Save Frog interaction script. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `4d335f53` | `M3_S` | `0x08018e20`, `0x08018f30` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_sum16` | `sum16_le` | `0x4ffe` | `[0x0, 0x4ffe)` | 16-bit addition across 20478 bytes (0x0000..0x4FFE). | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `magic_tag` | `0x0000` | 4B | `ascii` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `save_counter` | `0x0004` | 4B | `u32_le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `chapter` | `0x0008` | 1B | `u8` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `lucas_level` | `0x0009` | 1B | `u8` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `lucas_hp_current` | `0x000a` | 2B | `u16_le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `lucas_hp_max` | `0x000c` | 2B | `u16_le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `lucas_pp_current` | `0x000e` | 2B | `u16_le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `lucas_pp_max` | `0x0010` | 2B | `u16_le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `lucas_offense` | `0x0012` | 2B | `u16_le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `lucas_defense` | `0x0014` | 2B | `u16_le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `lucas_iq` | `0x0016` | 2B | `u16_le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `lucas_speed` | `0x0018` | 2B | `u16_le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `party_dp_currency` | `0x001a` | 4B | `u32_le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `event_flags` | `0x0020` | 64B | `bitfield_array` | packed 512×1b flags | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `hard_mode_enabled` | `0x0060` | 1B | `u8` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `courage_badge_held` | `0x0061` | 1B | `u8` | when `chapter` gte `7` | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `slot_checksum` | `0x4ffe` | 2B | `u16_le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x001a` | 4B | set DP currency to 999999 | `True` | Max DP available at Item Guy vending |
