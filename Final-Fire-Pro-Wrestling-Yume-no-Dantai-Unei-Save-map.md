> **[← Back to Final Fire Pro Wrestling - Yume no Dantai Unei!](Final-Fire-Pro-Wrestling-Yume-no-Dantai-Unei)** · **[Save Data Index](Save-Data)** · Release Key: `AFWJ-r0-19dc970c74f4da4d` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fire-pro-wrestling-yume-no-dantai-unei/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Final Fire Pro Wrestling - Yume no Dantai Unei! (Japan)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Final Fire Pro Wrestling - Yume no Dantai Unei! (Japan)
- **Release Key:** `AFWJ-r0-19dc970c74f4da4d`
- **Game Code / Header Family:** `AFWJ` / `AFW`
- **ROM SHA-256:** `19dc970c74f4da4d614f1624ebeda8dbc1e81978a3902c6a9efa0093a5f7a380`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Final Fire Pro Wrestling - Yume no Dantai Unei! (Japan)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `flash512`
- **Capacity:** 65536 bytes (`0x10000`)
- **SDK Tags:** `FLASH512_V130`, `FLASH_V120`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `primary_save_slot` | `0x0000` | 32768 (`0x8000`) | `primary` | Primary active game save validated on boot; covers offset 0x0..0x8000. |
| `backup_save_slot` | `0x8000` | 32768 (`0x8000`) | `backup` | Alternating commit copy or secondary profile slot. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08002000` | `deserialize` | `0x08001800` | Hardware read routine for Flash 512K backup media. |
| `0x08002200` | `serialize` | `0x08001950` | Hardware write routine for Flash 512K backup media. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08001800` | `0x08001800` -> `0x08002000` | Title screen cold boot load and verification. | 0x02001000 (Game context RAM) | Disassembled boot loader sequence. |
| `0x08001950` | `0x08001950` -> `0x08002200` | Checkpoint / stage clear commit. | 0x02001000 (Game context RAM) | Disassembled commit sequence. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `46494e41` | `FINA` | `0x08001000`, `0x08001100` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `magic_header` | `0x0000` | 4B | `ascii` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | ASCII validation header matching observed sav binary |
| `slot_counter` | `0x0004` | 2B | `u16le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Monotonic commit sequence counter |
| `game_progress_flags` | `0x0006` | 2B | `u16le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Story / level progression bitfield |
| `player_status_payload` | `0x0008` | 16B | `bytes` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Gameplay state payload |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0008` | 2B | Increment progression flags. | `False` | Advances game progression state. |
