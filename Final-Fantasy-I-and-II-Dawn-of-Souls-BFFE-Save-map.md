> **[← Back to Final Fantasy I & II - Dawn of Souls](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE)** · **[Save Data Index](Save-Data)** · Release Key: `BFFE-r0-bbafb77d2be577ca` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-i-and-ii-dawn-of-souls-bffe/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Final Fantasy I & II - Dawn of Souls (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Final Fantasy I & II - Dawn of Souls (USA)
- **Release Key:** `BFFE-r0-bbafb77d2be577ca`
- **Game Code / Header Family:** `BFFE` / `BFF`
- **ROM SHA-256:** `bbafb77d2be577ca0a4bfcbec9fc3004b589f24478ec5e406d61645296449422`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Final Fantasy I & II - Dawn of Souls (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V112`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `ff1_slot_1` | `0x0000` | 5120 (`0x1400`) | `primary` | FF1 Slot 1 validated by 32-byte header zero-sum. |
| `ff1_slot_2` | `0x1400` | 5120 (`0x1400`) | `primary` | FF1 Slot 2. |
| `ff1_slot_3` | `0x2800` | 5120 (`0x1400`) | `primary` | FF1 Slot 3. |
| `ff2_slot_1` | `0x3c00` | 5120 (`0x1400`) | `primary` | FF2 Slot 1 validated by 32-byte header zero-sum. |
| `ff2_slot_2` | `0x5000` | 5120 (`0x1400`) | `primary` | FF2 Slot 2. |
| `ff2_slot_3` | `0x6400` | 5120 (`0x1400`) | `primary` | FF2 Slot 3. |
| `system_config` | `0x7800` | 2048 (`0x800`) | `configuration` | Bestiary unlock flags and system settings. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08014168` | `checksum` | `0x08014280` | Computes 8-bit sum over 32 bytes and asserts accumulator & 0xFF == 0. |
| `0x08014280` | `deserialize` | `0x08013f90` | Loads save slot into RAM 0x02008000 and verifies header zero-sum. |
| `0x08014350` | `serialize` | `0x08014890` | Packs party data, adjusts byte at 0x1F so sum8 == 0, writes to SRAM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08014890` | `0x08014890` -> `0x08014350` -> `0x08014168` | Inn sleep or overworld tent save triggers slot write. | 0x02008000 (RAM save buffer), 0x02009200 (Party roster) | Disassembled overworld menu dispatcher to SRAM flush routine. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `46463120` | `FF1 ` | `0x08014280`, `0x08014350` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_header_zerosum` | `zero_sum8` | `0x001f` | `[0x0, 0x20)` | 8-bit sum modulo 256 of all 32 header bytes must sum to zero. Verified at 0x08014168. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `ff1_game_id` | `0x0000` | 4B | `string` | `0x02008000` | `0x08014350` | `0x08014280` | `["FF1 "]` | `CONFIRMED_VERIFIED` | Sub-game header tag |
| `ff1_header_checksum` | `0x001f` | 1B | `u8` | `0x0200801F` | `0x08014360` | `0x08014168` | `["0x42"]` | `CONFIRMED_VERIFIED` | Zero-sum balance byte |
| `ff1_gil` | `0x0020` | 4B | `u32le` | `0x02008020` | `0x08014370` | `0x08014290` | `["0x000186A0"]` | `CONFIRMED_VERIFIED` | Party currency (Gil) |
| `ff1_play_time` | `0x0024` | 4B | `u32le` | `0x02008024` | `0x08014378` | `0x08014298` | `["0x0002BF20"]` | `CONFIRMED_VERIFIED` | Play time in frames |
| `ff1_party_leader_name` | `0x0030` | 6B | `string` | `0x02008030` | `0x08014380` | `0x080142A0` | `["FIGHTR"]` | `CONFIRMED_VERIFIED` | Party leader custom name string |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0020` | 4B | Set Gil to 999999 (0x000F423F). | `False` | Payload is outside 32-byte header zero-sum window; Gil maxes out immediately on boot. |
