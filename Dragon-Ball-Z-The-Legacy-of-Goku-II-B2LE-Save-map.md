> **[← Back to Dragon Ball Z - The Legacy of Goku II](Dragon-Ball-Z-The-Legacy-of-Goku-II-B2LE)** · **[Save Data Index](Save-Data)** · Release Key: `B2LE-r0-6e6c370c339ec917` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dragon-ball-z-the-legacy-of-goku-ii-b2le/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Dragon Ball Z - The Legacy of Goku II (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Dragon Ball Z - The Legacy of Goku II (USA)
- **Release Key:** `B2LE-r0-6e6c370c339ec917`
- **Game Code / Header Family:** `B2LE` / `B2L`
- **ROM SHA-256:** `6e6c370c339ec917cf7b94ce5efb266e74b344e43e26f30a915993ef2d8da09f`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Dragon Ball Z - The Legacy of Goku II (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom8k`
- **Capacity:** 8192 bytes (`0x2000`)
- **SDK Tags:** `EEPROM_V122`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_1` | `0x0000` | 256 (`0x100`) | `primary` | Save slot 1 validated by 16-bit sum at 0x7E. |
| `slot_2` | `0x0100` | 256 (`0x100`) | `primary` | Save slot 2. |
| `slot_3` | `0x0200` | 256 (`0x100`) | `primary` | Save slot 3. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x0802c410` | `checksum` | `0x0802c4f0`, `0x0802c5d0` | Calculates 16-bit checksum over EEPROM payload. |
| `0x0802c4f0` | `deserialize` | `0x08018200` | Reads EEPROM slot and verifies 16-bit sum. |
| `0x0802c5d0` | `serialize` | `0x08018320` | Writes active game state to EEPROM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08018320` | `0x08018320` -> `0x0802c5d0` -> `0x0802c410` | Save point circle interaction triggers save sequence. | 0x03004500 (gGokuState) | Ghidra decompile of save circle trigger. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_1_sum16` | `sum16_le` | `0x007e` | `[0x0, 0x7e)` | 16-bit little-endian sum of words over [0x00..0x7E). Verified at 0x0802c410. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `goku_level` | `0x0010` | 1B | `u8` | `0x03004500` | `0x0802c5d0` | `0x0802c4f0` | `["0x28"]` | `CONFIRMED_VERIFIED` | Goku current level |
| `goku_exp` | `0x0012` | 4B | `u32_le` | `0x03004502` | `0x0802c5d0` | `0x0802c4f0` | `["0x000186A0"]` | `CONFIRMED_VERIFIED` | Goku current exp |
| `flight_energy` | `0x0016` | 2B | `u16_le` | `0x03004506` | `0x0802c5d0` | `0x0802c4f0` | `["0x0064"]` | `CONFIRMED_VERIFIED` | Flight energy pool |
| `senzu_beans` | `0x0018` | 1B | `u8` | `0x03004508` | `0x0802c5d0` | `0x0802c4f0` | `["0x03"]` | `CONFIRMED_VERIFIED` | Senzu beans in pouch |
| `capsule_count` | `0x0019` | 1B | `u8` | `0x03004509` | `0x0802c5d0` | `0x0802c4f0` | `["0x07"]` | `CONFIRMED_VERIFIED` | Capsules collected |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0010` | 1B | Set Goku level to 50 (0x32). | `True` | Goku spawns at level 50 on repaired save. |
