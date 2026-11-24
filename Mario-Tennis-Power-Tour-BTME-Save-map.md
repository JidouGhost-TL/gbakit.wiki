> **[← Back to Mario Tennis - Power Tour](Mario-Tennis-Power-Tour-BTME)** · **[Save Data Index](Save-Data)** · Release Key: `BTME-r0-bffa41f7ca1bd0c2` · Confidence: `HIGH`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mario-tennis-power-tour-btme/mario-tennis-power-tour-btme.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-tennis-power-tour-btme/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Mario Tennis - Power Tour (USA, Australia) (En,Fr,De,Es,It)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Mario Tennis - Power Tour (USA, Australia) (En,Fr,De,Es,It)
- **Release Key:** `BTME-r0-bffa41f7ca1bd0c2`
- **Game Code / Header Family:** `BTME` / `BTM`
- **ROM SHA-256:** `bffa41f7ca1bd0c26920c752fc08b01f754a89f6411b16e17fe375bacc595082`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Mario Tennis - Power Tour (USA, Australia) (En,Fr,De,Es,It)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V113`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `system_record_0` | `0x0000` | 1012 (`0x3f4`) | `global_config` | Validated by 'MarioTennisABUD' at offset 0x04 and sum16_le checksum at 0x02. |
| `academy_and_tour_records` | `0x1000` | 28672 (`0x7000`) | `primary` | Partition table partitions across remaining 7 x 4KB SRAM sectors. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08015f74` | `deserialize` | `0x08015f98` | Partition table lookup resolver. |
| `0x08015f98` | `deserialize` | none | Record reader and checksum verifier. |
| `0x0801c3fc` | `write` | none | Low-level SRAM sector transfer routine. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08015f98` | `0x08015f98` -> `0x08015f74` -> `0x0801c3fc` | Boot sequence and tennis academy save load. | Player level, power shots unlocked, court rankings | Traced disassembly and decompilation of FUN_08015f98. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0004` | `4d6172696f54656e6e697341425544` | `MarioTennisABUD` | `0x08015f98` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `record_0_checksum` | `sum16_le` | `0x0002` | `[0x4, 0x3f4)` | 16-bit little-endian sum of halfwords across payload (bytes 4..1012), verified against stored u16le at offset 2. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `record_0_payload_length` | `0x0000` | 2B | `u16_le` | `none` | `0x08015f98` | `0x08015f98` | `{"cap-00-future-0.sav": 1008}` | `CONFIRMED_VERIFIED` | saves/cap-00-future-0.sav bytes 0x00-0x01 = f0 03 (1008). |
| `record_0_checksum` | `0x0002` | 2B | `u16_le` | `none` | `0x08015f98` | `0x08015f98` | `{"cap-00-future-0.sav": "0x8dfb"}` | `CONFIRMED_VERIFIED` | Computed sum over bytes 4..1012 matches stored value 0x8dfb exactly. |
| `magic_identifier` | `0x0004` | 15B | `ascii` | `none` | `0x08015f98` | `0x08015f98` | `{"cap-00-future-0.sav": "MarioTennisABUD"}` | `CONFIRMED_VERIFIED` | saves/cap-00-future-0.sav bytes 0x04-0x12. |
| `academy_and_player_stats` | `0x0013` | 993B | `bytes` | `none` | `0x08015f98` | `0x08015f98` | `{"cap-00-future-0.sav": "active player profile bytes"}` | `CONFIRMED_VERIFIED` | Active payload in record 0. |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0002` | 2B | Invert checksum bytes (0x8dfb -> 0x7204). | `False` | 0x08015f98 comparison fails; save data rejected. |
