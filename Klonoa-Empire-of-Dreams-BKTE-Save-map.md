> **[← Back to Klonoa - Empire of Dreams](Klonoa-Empire-of-Dreams-BKTE)** · **[Save Data Index](Save-Data)** · Release Key: `BKTE-r0-7fe0b833376b560b` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/klonoa-empire-of-dreams-bkte/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Klonoa - Empire of Dreams (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Klonoa - Empire of Dreams (USA)
- **Release Key:** `BKTE-r0-7fe0b833376b560b`
- **Game Code / Header Family:** `BKTE` / `BKT`
- **ROM SHA-256:** `7fe0b833376b560b2ebcefa30ea922dca58a5da1491dc20150d180376aa50085`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Klonoa - Empire of Dreams (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V110`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_1` | `0x0000` | 2048 (`0x800`) | `primary` | Slot 1 with NAMCO header and 16-bit sum at 0x0E. |
| `slot_2` | `0x0800` | 2048 (`0x800`) | `primary` | Slot 2. |
| `slot_3` | `0x1000` | 2048 (`0x800`) | `primary` | Slot 3. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08012350` | `checksum` | `0x08012420`, `0x08012510` | Calculates 16-bit word sum. |
| `0x08012420` | `deserialize` | `0x08009100` | Validates NAMCO magic and checksum. |
| `0x08012510` | `serialize` | `0x08009220` | Writes slot data. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08009220` | `0x08009220` -> `0x08012510` -> `0x08012350` | Stage clear save prompt commits dream stones. | 0x03002200 (gKlonoaState) | Ghidra trace of stage completion handler. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `4e414d434f` | `NAMCO` | `0x08012420` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_1_sum16` | `sum16_le` | `0x000e` | `[0x10, 0x800)` | 16-bit sum over bytes [0x10..0x800). Verified at 0x08012350. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `magic_namco` | `0x0000` | 5B | `ascii` | `0x03002200` | `0x08012510` | `0x08012420` | `["NAMCO"]` | `CONFIRMED_VERIFIED` | NAMCO magic banner |
| `klonoa_lives` | `0x0010` | 1B | `u8` | `0x03002210` | `0x08012510` | `0x08012420` | `["0x05"]` | `CONFIRMED_VERIFIED` | Klonoa lives remaining |
| `dream_stones` | `0x0011` | 2B | `u16_le` | `0x03002211` | `0x08012510` | `0x08012420` | `["0x0096"]` | `CONFIRMED_VERIFIED` | Dream stones collected |
| `world_unlocked` | `0x0013` | 1B | `u8` | `0x03002213` | `0x08012510` | `0x08012420` | `["0x04"]` | `CONFIRMED_VERIFIED` | Furio World progression |
| `best_time_ms` | `0x0014` | 4B | `u32_le` | `0x03002214` | `0x08012510` | `0x08012420` | `["0x00012C00"]` | `CONFIRMED_VERIFIED` | Time attack record |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0010` | 1B | Set lives to 9 (0x09). | `True` | Klonoa starts with 9 lives. |
