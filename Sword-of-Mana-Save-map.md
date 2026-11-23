> **[← Back to Sword of Mana](Sword-of-Mana)** · **[Save Data Index](Save-Data)** · Release Key: `AVSE-r0-767d6139a8d5a9c7` · Confidence: `HIGH`

**Sample save file:** [download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sword-of-mana/sword-of-mana.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sword-of-mana/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Sword of Mana (USA, Australia)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Sword of Mana (USA, Australia)
- **Release Key:** `AVSE-r0-767d6139a8d5a9c7`
- **Game Code / Header Family:** `AVSE` / `AVS`
- **ROM SHA-256:** `767d6139a8d5a9c79514384e77b6c651d31dc86036c6fee05b9ae64697c251b7`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Sword of Mana (USA, Australia)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `flash512`
- **Capacity:** 65536 bytes (`0x10000`)
- **SDK Tags:** `FLASH512_V131@3611256`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `system_and_quicksave_region` | `0x0000` | 16384 (`0x4000`) | `global_config` | Sectors 0..3 (16KB). System configuration and temporary suspend state. |
| `save_slot_1` | `0x4000` | 16384 (`0x4000`) | `primary` | Sectors 4..7 (16KB). Hero diary progress slot 1. |
| `save_slot_2` | `0x8000` | 16384 (`0x4000`) | `primary` | Sectors 8..11 (16KB). Hero diary progress slot 2. |
| `save_slot_3` | `0xc000` | 16384 (`0x4000`) | `primary` | Sectors 12..15 (16KB). Hero diary progress slot 3. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08367af0` | `read` | `0x08367fcc` | Flash chip identification routine. |
| `0x08367fcc` | `deserialize` | `0x0808222a` | Flash subsystem initialization. |
| `0x08367d44` | `write` | `0x0808229a` | Flash sector write routine (4KB sector program). |
| `0x08367e10` | `read` | `0x080822a8` | Flash sector read and readback verify. |
| `0x08082240` | `serialize` | none | Save slot manager: converts slot index to sector (r >> 14 + 4), writes 4KB sectors with 3x retry. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08082240` | `0x08082240` -> `0x08367d44` -> `0x08367e10` | Goddess statue diary save event. | Hero level, weapon levels, spirit magic, quest log | Traced disassembly from 0x08082240 down to Flash drivers. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x4000` | `534f4d5f` | `SOM_` | `0x08082240` | `True` | `False` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_sector_checksum` | `sum16_le` | `0x4002` | `[0x4004, 0x5000)` | 16-bit little-endian sum across 4096-byte sector bounds. | `CONFIRMED_STATIC` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `system_config` | `0x0000` | 16384B | `bytes` | `none` | `0x08082240` | `0x08082240` | `{"cold": "all 0xFF"}` | `CONFIRMED_STATIC` | Sectors 0..3. |
| `slot_1_hero_data` | `0x4000` | 16384B | `bytes` | `none` | `0x08082240` | `0x08082240` | `{"cold": "all 0xFF"}` | `CONFIRMED_STATIC` | Sectors 4..7. |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x4000` | 4B | Invert first 4 bytes of slot 1. | `False` | Slot 1 recognized as corrupted/empty. |
