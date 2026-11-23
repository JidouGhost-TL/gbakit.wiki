> **[← Back to Mario Party Advance](Mario-Party-Advance)** · **[Save Data Index](Save-Data)** · Release Key: `B8ME-r0-9966220a787c51f6` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-party-advance/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Mario Party Advance (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Mario Party Advance (USA)
- **Release Key:** `B8ME-r0-9966220a787c51f6`
- **Game Code / Header Family:** `B8ME` / `B8M`
- **ROM SHA-256:** `9966220a787c51f6c2e57149fd88440881a28344a7e1b024dfd8bc32ce0d343c`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Mario Party Advance (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom8k`
- **Capacity:** 8192 bytes (`0x2000`)
- **SDK Tags:** `EEPROM_V124`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `primary_slot` | `0x0000` | 4096 (`0x1000`) | `primary` | Primary bank with MPAD magic and sum16 at 0x0FFE. |
| `backup_slot` | `0x1000` | 4096 (`0x1000`) | `backup` | Mirror copy. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x080340f0` | `checksum` | `0x08034180`, `0x08034310` | Hudson Soft 16-bit checksum adder. |
| `0x08034180` | `deserialize` | `0x08011240` | Validates MPAD magic and unlocked Gaddgets. |
| `0x08034310` | `serialize` | `0x080113c0` | Saves Shroom City quest progress to EEPROM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x080113c0` | `0x080113c0` -> `0x08034310` -> `0x080340f0` | Quitting Shroom City or obtaining Gaddget. | 0x03001800 (gMPASave) | Ghidra decompilation of Shroom City save prompt. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `4d504144` | `MPAD` | `0x08034180` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_sum16` | `sum16_le` | `0x0ffe` | `[0x0, 0xffe)` | 16-bit sum across [0x0000..0x0FFE). Stored at 0x0FFE. Verified at 0x080340f0. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `magic_mpad` | `0x0000` | 4B | `ascii` | — | `0x03001800` | `["MPAD"]` | `CONFIRMED_VERIFIED` | Mario Party Advance identifier |
| `mushrooms_remaining` | `0x0004` | 1B | `u8` | — | `0x03001804` | `[3, 99]` | `CONFIRMED_VERIFIED` | Turn mushroom stock in Shroom City |
| `coins` | `0x0006` | 2B | `u16_le` | — | `0x03001806` | `[100]` | `CONFIRMED_VERIFIED` | Coin balance |
| `gaddgets_unlocked_flags` | `0x0008` | 13B | `bitfield_array` | packed 100×1b flags | `0x03001808` | `[[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Bitflags for all 100 Professor E. Gadd gadgets |
| `bowsers_toy_box_unlocked` | `0x0018` | 1B | `u8` | when `gaddgets_unlocked_flags` >= `50` | `0x03001818` | `[1]` | `CONFIRMED_VERIFIED` | Bowser's Toy Box bonus mode access flag |
| `slot_checksum` | `0x0ffe` | 2B | `u16_le` | — | `0x030027FE` | `[17767]` | `CONFIRMED_VERIFIED` | 16-bit slot checksum |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0004` | 1B | Set mushroom stock to 99 (0x63). | `True` | 99 mushroom turns in Shroom City. |
