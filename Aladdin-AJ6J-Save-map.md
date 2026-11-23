> **[← Back to Aladdin](Aladdin-AJ6J)** · **[Save Data Index](Save-Data)** · Release Key: `AJ6J-r0-8774705c3069564e` · Confidence: `HIGH`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/aladdin-aj6j/aladdin-aj6j.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/aladdin-aj6j/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Aladdin (Japan)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Aladdin (Japan)
- **Release Key:** `AJ6J-r0-8774705c3069564e`
- **Game Code / Header Family:** `AJ6J` / `AJ6`
- **ROM SHA-256:** `8774705c3069564e3a45a4a109f45b112699d1fd15ffed33aa17d31d31e7c9a8`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Aladdin (Japan)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom512`
- **Capacity:** 512 bytes (`0x200`)
- **SDK Tags:** `EEPROM_V122@2401688`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `save_block_0` | `0x0000` | 40 (`0x28`) | `primary` | Validated by 8-byte sequence pattern at offset 0x00. |
| `unmapped_tail` | `0x0028` | 472 (`0x1d8`) | `unknown` | Retained as unformatted 0xFF fill in cold capture. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08049244` | `read` | `0x080493d0` | Low-level serial EEPROM read driver via DMA3 MMIO 0x040000D4. |
| `0x080492f4` | `write` | `0x08049428` | Low-level serial EEPROM write driver via DMA3. |
| `0x080493d0` | `checksum` | `0x08049428` | Low-level serial EEPROM verify driver. |
| `0x08049428` | `serialize` | none | EEPROM block transfer coordinator. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08049428` | `0x08049428` -> `0x080492f4` -> `0x080493d0` -> `0x08049244` | Stage progression / options configuration update. | Level unlocked, red gems count, settings | Traced callgraph in ghidra/callgraph.json. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `0706050403020100` | `........` | `0x08049244`, `0x080492f4` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `sequence_pattern_validation` | `unknown` | `0x0000` | `[0x0, 0x8)` | Integrity validation is enforced by an 8-byte descending pattern (0x07..0x00) check at offset 0x00. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `validation_pattern` | `0x0000` | 8B | `bytes` | `none` | `0x080492f4` | `0x08049244` | `{"cap-00-future-0.sav": "0706050403020100"}` | `CONFIRMED_VERIFIED` | Matches saves/cap-00-future-0.sav bytes 0x00-0x07. |
| `stage_and_gem_progress` | `0x0008` | 32B | `bytes` | `none` | `0x08049428` | `0x08049428` | `{"cap-00-future-0.sav": "active payload in 0x08-0x28"}` | `CONFIRMED_STATIC` | Active range 0x00-0x28 in saves/cap-00-future-0.sav. |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0000` | 8B | Zero out pattern bytes. | `False` | Validation pattern fails; game treats slot as uninitialized. |
