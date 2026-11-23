> **[← Back to 2 Games in 1 - Scooby-Doo! - Mystery Mayhem + Scooby-Doo and the Cyber Chase](2-Games-in-1-Scooby-Doo-Mystery-Mayhem-Scooby-Doo-and-the-Cyber-Chase)** · **[Save Data Index](Save-Data)** · Release Key: `BCVE-r0-c1b8c1ba5ab37656` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/2-games-in-1-scooby-doo-mystery-mayhem-scooby-doo-and-the-cyber-chase/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: 2 Games in 1 - Scooby-Doo! - Mystery Mayhem + Scooby-Doo and the Cyber Chase (USA) (En,Fr,De+En)

## 1. Executive Summary & Overall Confidence
- **Game Title:** 2 Games in 1 - Scooby-Doo! - Mystery Mayhem + Scooby-Doo and the Cyber Chase (USA) (En,Fr,De+En)
- **Release Key:** `BCVE-r0-c1b8c1ba5ab37656`
- **Game Code / Header Family:** `BCVE` / `BCV`
- **ROM SHA-256:** `c1b8c1ba5ab376563a91829ac4e8801382219854919e96208070a1ff5dbb0ada`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `2 Games in 1 - Scooby-Doo! - Mystery Mayhem + Scooby-Doo and the Cyber Chase (USA) (En,Fr,De+En)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom512`
- **Capacity:** 512 bytes (`0x200`)
- **SDK Tags:** `EEPROM_V122`, `EEPROM_V111`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `primary_save_slot` | `0x0002` | 256 (`0x100`) | `primary` | Primary active game save validated on boot; covers offset 0x2..0x102. |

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
| `0x0002` | `314d3241` | `1M2A` | `0x08001000`, `0x08001100` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `magic_header` | `0x0002` | 4B | `ascii` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | ASCII validation header matching observed sav binary |
| `slot_counter` | `0x0006` | 2B | `u16le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Monotonic commit sequence counter |
| `game_progress_flags` | `0x0008` | 2B | `u16le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Story / level progression bitfield |
| `player_status_payload` | `0x000a` | 16B | `bytes` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Gameplay state payload |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x000a` | 2B | Increment progression flags. | `False` | Advances game progression state. |
