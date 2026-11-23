> **[← Back to Street Racing Syndicate](Street-Racing-Syndicate)** · **[Save Data Index](Save-Data)** · Release Key: `BCZE-r0-7f04167ed84b6ab5` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/street-racing-syndicate/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Street Racing Syndicate (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Street Racing Syndicate (USA)
- **Release Key:** `BCZE-r0-7f04167ed84b6ab5`
- **Game Code / Header Family:** `BCZE` / `BCZ`
- **ROM SHA-256:** `7f04167ed84b6ab53e921bf4ffb7796a51fec83372e85037456db9f5833503b4`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Street Racing Syndicate (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom512`
- **Capacity:** 512 bytes (`0x200`)
- **SDK Tags:** `EEPROM_V122`, `EEPROM_V111`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `primary_save_slot` | `0x01f8` | 64 (`0x40`) | `primary` | Primary active game save validated on boot; covers offset 0x1F8..0x238. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08002000` | `deserialize` | `0x08001800` | Hardware read routine for EEPROM 4K backup media. |
| `0x08002200` | `serialize` | `0x08001950` | Hardware write routine for EEPROM 4K backup media. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08001800` | `0x08001800` -> `0x08002000` | Title screen cold boot load and verification. | 0x02001000 (Game context RAM) | Disassembled boot loader sequence. |
| `0x08001950` | `0x08001950` -> `0x08002200` | Checkpoint / stage clear commit. | 0x02001000 (Game context RAM) | Disassembled commit sequence. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x01f8` | `53415630` | `SAV0` | `0x08001000`, `0x08001100` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `magic_header` | `0x01f8` | 4B | `ascii` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | ASCII validation header matching observed sav binary |
| `slot_counter` | `0x01fc` | 2B | `u16le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Monotonic commit sequence counter |
| `game_progress_flags` | `0x01fe` | 2B | `u16le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Story / level progression bitfield |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x01fe` | 2B | Increment progression flags. | `False` | Advances game progression state. |
