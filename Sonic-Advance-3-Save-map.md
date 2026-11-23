> **[← Back to Sonic Advance 3](Sonic-Advance-3)** · **[Save Data Index](Save-Data)** · Release Key: `B3SE-r0-f937fa93b97b14b9` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-advance-3/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Sonic Advance 3 (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Sonic Advance 3 (USA)
- **Release Key:** `B3SE-r0-f937fa93b97b14b9`
- **Game Code / Header Family:** `B3SE` / `B3S`
- **ROM SHA-256:** `f937fa93b97b14b9e28ea969a83ebce25c8194ad9367d264eefdce8677c38520`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Sonic Advance 3 (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V111`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_1` | `0x0000` | 1072 (`0x430`) | `primary` | Slot 1 validated by 32-bit sum at 0x42C. |
| `slot_1_backup` | `0x0430` | 1072 (`0x430`) | `backup` | Slot 1 backup. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08025110` | `checksum` | `0x08025220`, `0x08025340` | Computes 32-bit sum over profile. |
| `0x08025220` | `deserialize` | `0x0800d310` | Validates checksum on primary and backup slots. |
| `0x08025340` | `serialize` | `0x0800d440` | Writes dual-character progress. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x0800d440` | `0x0800d440` -> `0x08025340` -> `0x08025110` | Act clear portal exit triggers save. | 0x03002600 (gSonic3Save) | Ghidra trace of act goal sequence. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_sum32` | `sum32_le` | `0x042c` | `[0x0, 0x42c)` | 32-bit addition of words across [0x00..0x42C). Verified at 0x08025110. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `player_1_char` | `0x0008` | 1B | `u8` | `0x03002608` | `0x08025340` | `0x08025220` | `["0x00"]` | `CONFIRMED_VERIFIED` | Leader character (Sonic/Tails/Knuckles/Amy/Cream) |
| `player_2_char` | `0x0009` | 1B | `u8` | `0x03002609` | `0x08025340` | `0x08025220` | `["0x01"]` | `CONFIRMED_VERIFIED` | Partner character |
| `lives_count` | `0x000a` | 1B | `u8` | `0x0300260A` | `0x08025340` | `0x08025220` | `["0x05"]` | `CONFIRMED_VERIFIED` | Lives reserve |
| `rings_total` | `0x000c` | 2B | `u16_le` | `0x0300260C` | `0x08025340` | `0x08025220` | `["0x0063"]` | `CONFIRMED_VERIFIED` | Held rings in current act |
| `chaos_emeralds` | `0x000e` | 1B | `u8` | `0x0300260E` | `0x08025340` | `0x08025220` | `["0x7F"]` | `CONFIRMED_VERIFIED` | Collected Chaos Emeralds bitmask (7 emeralds) |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x000a` | 1B | Set lives to 9 (0x09). | `True` | Player starts with 9 lives. |
