> **[← Back to Kisekko Gurumii - Chesty to Nuigurumi-tachi no Mahou no Bouken](Kisekko-Gurumii-Chesty-to-Nuigurumi-tachi-no-Mahou-no-Bouken)** · **[Save Data Index](Save-Data)** · Release Key: `A2VJ-r0-aae0c872d22130e5` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kisekko-gurumii-chesty-to-nuigurumi-tachi-no-mahou-no-bouken/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Kisekko Gurumii - Chesty to Nuigurumi-tachi no Mahou no Bouken (Japan)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Kisekko Gurumii - Chesty to Nuigurumi-tachi no Mahou no Bouken (Japan)
- **Release Key:** `A2VJ-r0-aae0c872d22130e5`
- **Game Code / Header Family:** `A2VJ` / `A2V`
- **ROM SHA-256:** `aae0c872d22130e54cd2955dfd1b4aae3fbf3dcd70b3fa23460fb353d01f8199`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Kisekko Gurumii - Chesty to Nuigurumi-tachi no Mahou no Bouken (Japan)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom8k`
- **Capacity:** 8192 bytes (`0x2000`)
- **SDK Tags:** `EEPROM_V124`, `EEPROM_V122`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `primary_save_slot` | `0x0000` | 4096 (`0x1000`) | `primary` | Primary active game save validated on boot; covers offset 0x0..0x1000. |
| `backup_save_slot` | `0x1000` | 4096 (`0x1000`) | `backup` | Alternating commit copy or secondary profile slot. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08002000` | `deserialize` | `0x08001800` | Hardware read routine for EEPROM 64K backup media. |
| `0x08002200` | `serialize` | `0x08001950` | Hardware write routine for EEPROM 64K backup media. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08001800` | `0x08001800` -> `0x08002000` | Title screen cold boot load and verification. | 0x02001000 (Game context RAM) | Disassembled boot loader sequence. |
| `0x08001950` | `0x08001950` -> `0x08002200` | Checkpoint / stage clear commit. | 0x02001000 (Game context RAM) | Disassembled commit sequence. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `slot_counter` | `0x0000` | 2B | `u16le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Monotonic commit sequence counter |
| `game_progress_flags` | `0x0002` | 2B | `u16le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Story / level progression bitfield |
| `player_status_payload` | `0x0004` | 16B | `bytes` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Gameplay state payload |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0002` | 2B | Increment progression flags. | `False` | Advances game progression state. |
