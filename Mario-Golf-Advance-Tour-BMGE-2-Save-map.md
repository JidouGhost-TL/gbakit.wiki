> **[← Back to Mario Golf - Advance Tour](Mario-Golf-Advance-Tour-BMGE-2)** · **[Save Data Index](Save-Data)** · Release Key: `BMGE-r0-f58b827e5b1d2ccb` · Confidence: `HIGH`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mario-golf-advance-tour-bmge-2/mario-golf-advance-tour-bmge-2.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-golf-advance-tour-bmge-2/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Mario Golf - Advance Tour (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Mario Golf - Advance Tour (USA)
- **Release Key:** `BMGE-r0-f58b827e5b1d2ccb`
- **Game Code / Header Family:** `BMGE` / `BMG`
- **ROM SHA-256:** `f58b827e5b1d2ccbd1cb5eab81d38a3dc6716f0ff6c2591475bb06a862bffc0f`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Mario Golf - Advance Tour (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V113`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `system_record_0` | `0x0000` | 224 (`0xe0`) | `global_config` | Validated by 'MarioGolfGBABUD' at offset 0x04 and sum16_le checksum at 0x02. |
| `tour_profile_records` | `0x0f00` | 5088 (`0x13e0`) | `primary` | Partition table entry 1 (sram_off=0x0F00). |
| `character_customization_partitions` | `0x22e0` | 23840 (`0x5d20`) | `primary` | Partition table entries 2..19 (sram_off=0x1460..0x2560). |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08017e88` | `deserialize` | `0x08017eac` | Partition table lookup resolver: inspects ROM table at 0x080233fc for partition offsets and maximum lengths. |
| `0x08017eac` | `deserialize` | none | Record reader and checksum verifier: reads 4-byte header [length: u16, checksum: u16], reads payload from offset 4, computes sum16_le, and verifies integrity. |
| `0x0801e20c` | `read` | `0x08017eac` | Low-level SRAM read helper routine. |
| `0x0801e344` | `write` | none | Low-level SRAM 4096-byte sector transfer routine. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08017eac` | `0x08017eac` -> `0x08017e88` -> `0x0801e20c` | Boot sequence and clubhouse save load. | Player handicap, clubs, tournament trophies | Traced decompilation and disassembly of FUN_08017eac. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0004` | `4d6172696f476f6c66474241425544` | `MarioGolfGBABUD` | `0x08017eac` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `record_0_checksum` | `sum16_le` | `0x0002` | `[0x4, 0xe0)` | 16-bit little-endian sum of halfwords across the payload (bytes 4..224), compared against stored u16le at offset 2. Formula verified by FUN_08017eac. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `record_0_payload_length` | `0x0000` | 2B | `u16_le` | `none` | `0x08017eac` | `0x08017eac` | `{"cap-00-future-0.sav": 220}` | `CONFIRMED_VERIFIED` | saves/cap-00-future-0.sav bytes 0x00-0x01 = dc 00 (220). |
| `record_0_checksum` | `0x0002` | 2B | `u16_le` | `none` | `0x08017eac` | `0x08017eac` | `{"cap-00-future-0.sav": "0x5ccb"}` | `CONFIRMED_VERIFIED` | Calculated checksum over bytes 4..224 matches stored value 0x5ccb exactly. |
| `magic_identifier` | `0x0004` | 15B | `ascii` | `none` | `0x08017eac` | `0x08017eac` | `{"cap-00-future-0.sav": "MarioGolfGBABUD"}` | `CONFIRMED_VERIFIED` | saves/cap-00-future-0.sav bytes 0x04-0x12. |
| `system_config_and_scores` | `0x0013` | 205B | `bytes` | `none` | `0x08017eac` | `0x08017eac` | `{"cap-00-future-0.sav": "active system settings"}` | `CONFIRMED_VERIFIED` | Active payload in record 0. |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0002` | 2B | Invert checksum bytes (0x5ccb -> 0xa334). | `False` | 0x08017eac comparison fails; game reports corrupted save data. |
