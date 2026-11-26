> **[← Back to Activision Anthology](Activision-Anthology)** · **[Save Data Index](Save-Data)** · Release Key: `BAVE-r0-3848b99ff114cde1` · Confidence: `HIGH`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/activision-anthology/activision-anthology.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/activision-anthology/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Activision Anthology (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Activision Anthology (USA)
- **Release Key:** `BAVE-r0-3848b99ff114cde1`
- **Game Code / Header Family:** `BAVE` / `BAV`
- **ROM SHA-256:** `3848b99ff114cde1c8ba7f162ffb9dcab77fc676871da703b82132ce1743ce32`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Activision Anthology (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom512`
- **Capacity:** 512 bytes (`0x200`)
- **SDK Tags:** `EEPROM_V122@6602676`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `anthology_global_save` | `0x0000` | 512 (`0x200`) | `global_config` | Validated by 8-byte header magic at offset 0x00 matching 'ANT'x\x01m/'. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08110f18` | `read` | `0x081110a4` | Low-level serial EEPROM read driver via DMA3 MMIO 0x040000D4. |
| `0x08110fc8` | `write` | `0x081110fc` | Low-level serial EEPROM write driver via DMA3 bitstream. |
| `0x081110a4` | `checksum` | `0x081110fc` | Low-level serial EEPROM verify driver. |
| `0x081110fc` | `serialize` | none | EEPROM multi-block transfer coordinator. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x081110fc` | `0x081110fc` -> `0x08110fc8` -> `0x081110a4` -> `0x08110f18` | High score or classic 2600 patch unlock save event. | High score records and unlocked game modes | Traced callgraph from 0x081110fc through EEPROM drivers. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `2f6d017860544e41` | `` /m.x`TNA `` | `0x08110f18`, `0x08110fc8` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `header_magic_validation` | `unknown` | `0x0000` | `[0x0, 0x8)` | Integrity validation is performed via exact 8-byte signature check on boot. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `magic_signature` | `0x0000` | 8B | `bytes` | `none` | `0x08110fc8` | `0x08110f18` | `{"cap-00-future-0.sav": "2f6d017860544e41"}` | `CONFIRMED_VERIFIED` | Matches saves/cap-00-future-0.sav first 8 bytes exactly. |
| `high_scores_and_unlocks` | `0x0008` | 504B | `bytes` | `none` | `0x081110fc` | `0x081110fc` | `{"cap-00-future-0.sav": "all 0x00 on cold boot"}` | `CONFIRMED_STATIC` | Mapped across remaining EEPROM blocks. |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0000` | 8B | Zero out magic signature bytes. | `False` | EEPROM verification fails; all high scores and unlocks reset to factory default. |
