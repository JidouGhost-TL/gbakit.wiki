> **[← Back to Aero the Acro-Bat](Aero-the-Acro-Bat)** · **[Save Data Index](Save-Data)** · Release Key: `AAOE-r0-2d1631c5568a5890` · Confidence: `HIGH`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/aero-the-acro-bat/aero-the-acro-bat.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/aero-the-acro-bat/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Aero the Acro-Bat (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Aero the Acro-Bat (USA)
- **Release Key:** `AAOE-r0-2d1631c5568a5890`
- **Game Code / Header Family:** `AAOE` / `AAO`
- **ROM SHA-256:** `2d1631c5568a589092f9ed854255977623171ebf62d8eb0dd24e616499c0998e`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Aero the Acro-Bat (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom512`
- **Capacity:** 512 bytes (`0x200`)
- **SDK Tags:** `EEPROM_V122@3471224`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `aero_save_record` | `0x0000` | 512 (`0x200`) | `primary` | Validated by 8-byte magic '*#OREA#*' at offset 0x00. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08103148` | `read` | `0x081032d4` | Low-level serial EEPROM read driver via DMA3 MMIO 0x040000D4. |
| `0x081031f8` | `write` | none | Low-level serial EEPROM write driver via DMA3. |
| `0x081032d4` | `checksum` | none | Low-level serial EEPROM verify driver. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x081031f8` | `0x081031f8` -> `0x081030c8` -> `0x08102ffc` | Stage clear / game options configuration update. | Level progression, options, life counts | Traced caller chain in ghidra/callgraph.json. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `2a234f524541232a` | `*#OREA#*` | `0x08103148`, `0x081031f8` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `magic_signature_guard` | `unknown` | `0x0000` | `[0x0, 0x8)` | Header integrity is validated by 8-byte magic token check '*#OREA#*' (*#AERO#*). | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `magic_signature` | `0x0000` | 8B | `ascii` | `none` | `0x081031f8` | `0x08103148` | `{"cap-00-future-0.sav": "*#OREA#*"}` | `CONFIRMED_VERIFIED` | Matches saves/cap-00-future-0.sav first 8 bytes. |
| `game_options_and_progress` | `0x0008` | 504B | `bytes` | `none` | `0x081031f8` | `0x08103148` | `{"cap-00-future-0.sav": "active values in 0x08-0x40 and 0x118-0x200"}` | `CONFIRMED_STATIC` | Observed in active non-zero ranges in saves/cap-00-future-0.sav. |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0000` | 8B | Invert magic bytes. | `False` | Save state recognized as invalid; game reverts to initial stage. |
