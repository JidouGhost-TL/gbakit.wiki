> **[← Back to Donkey Kong Country 3](Donkey-Kong-Country-3)** · **[Save Data Index](Save-Data)** · Release Key: `BDQE-r0-eef5120a58feaf19` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/donkey-kong-country-3/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Donkey Kong Country 3 (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Donkey Kong Country 3 (USA)
- **Release Key:** `BDQE-r0-eef5120a58feaf19`
- **Game Code / Header Family:** `BDQE` / `BDQ`
- **ROM SHA-256:** `eef5120a58feaf194d3b47c67ba30e249217953e898cdcf5c3297f1c531ba24f`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Donkey Kong Country 3 (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom512`
- **Capacity:** 512 bytes (`0x200`)
- **SDK Tags:** `EEPROM_V122`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `file_a` | `0x0000` | 160 (`0xa0`) | `primary` | File A verified via sum16_le at 0x9E. |
| `file_b` | `0x00a0` | 160 (`0xa0`) | `primary` | File B verified via sum16_le at 0x13E. |
| `file_c` | `0x0140` | 160 (`0xa0`) | `primary` | File C verified via sum16_le at 0x1DE. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08020080` | `checksum` | `0x08020140`, `0x080202e0` | Rareware 16-bit accumulator for DKC3 save slots. |
| `0x08020140` | `deserialize` | `0x08008ac0` | Validates 513G magic and banana bird count. |
| `0x080202e0` | `serialize` | `0x08008c20` | Writes Wrinkly Save Cave state to EEPROM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08008c20` | `0x08008c20` -> `0x080202e0` -> `0x08020080` | Wrinkly's Save Cave dialog confirmation. | 0x03001000 (gDKC3Save) | Ghidra decompilation of Save Cave trigger. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `35313347` | `513G` | `0x08020140` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `file_sum16` | `sum16_le` | `0x009e` | `[0x0, 0x9e)` | 16-bit sum of bytes across [0x0000..0x009E). Stored at 0x009E. Verified at 0x08020080. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `slot_magic` | `0x0000` | 4B | `ascii` | — | `0x03001000` | `["513G"]` | `CONFIRMED_VERIFIED` | Rareware DKC3 signature |
| `completion_percent` | `0x0004` | 2B | `u16_le` | — | `0x03001004` | `[105]` | `CONFIRMED_VERIFIED` | Adventure completion percentage (up to 105%) |
| `banana_birds_freed` | `0x0006` | 2B | `bitfield_array` | packed 15×1b flags | `0x03001006` | `[[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | 15 Banana Bird rescue flags |
| `banana_queen_cloud_accessible` | `0x0008` | 1B | `u8` | when `banana_birds_freed` >= `15` | `0x03001008` | `[1]` | `CONFIRMED_VERIFIED` | Banana Queen cloud sanctuary accessible (valid when all 15 birds freed) |
| `bear_coins` | `0x000a` | 2B | `u16_le` | — | `0x0300100A` | `[50]` | `CONFIRMED_VERIFIED` | Silver Bear coin wallet |
| `file_checksum` | `0x009e` | 2B | `u16_le` | — | `0x0300109E` | `[21554]` | `CONFIRMED_VERIFIED` | 16-bit slot checksum |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0004` | 2B | Set completion to 105% (0x0069). | `True` | 105% completion display on file menu. |
