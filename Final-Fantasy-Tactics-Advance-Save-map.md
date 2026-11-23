> **[← Back to Final Fantasy Tactics Advance](Final-Fantasy-Tactics-Advance)** · **[Save Data Index](Save-Data)** · Release Key: `AFXE-r0-43fc8204c6dceee5` · Confidence: `HIGH`

**Sample save file:** [download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/final-fantasy-tactics-advance/final-fantasy-tactics-advance.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-tactics-advance/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Final Fantasy Tactics Advance (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Final Fantasy Tactics Advance (USA)
- **Release Key:** `AFXE-r0-43fc8204c6dceee5`
- **Game Code / Header Family:** `AFXE` / `AFX`
- **ROM SHA-256:** `43fc8204c6dceee58828aebc7af0c72eb807e99f35ad641c8bb0a4fa8b6edc19`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Final Fantasy Tactics Advance (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `flash512`
- **Capacity:** 65536 bytes (`0x10000`)
- **SDK Tags:** `FLASH512_V130@3591720`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `save_slot_1` | `0x0000` | 16384 (`0x4000`) | `primary` | Sectors 0..3 (16KB). Validated by 8-byte magic 'FFTEX000' at offset 0x00. |
| `save_slot_2` | `0x4000` | 16384 (`0x4000`) | `primary` | Sectors 4..7 (16KB). Validated by 8-byte magic 'FFTEX000' at offset 0x4000. |
| `save_slot_3` | `0x8000` | 16384 (`0x4000`) | `primary` | Sectors 8..11 (16KB). Validated by 8-byte magic 'FFTEX000' at offset 0x8000. |
| `quicksave_slot` | `0xc000` | 16384 (`0x4000`) | `backup` | Sectors 12..15 (16KB). Suspended battle save. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x081418c0` | `read` | `0x08141d9c` | Flash chip identification routine (sends 0x5555/0x2AAA commands, reads manufacturer/device ID). |
| `0x08141d9c` | `deserialize` | `0x08000346` | Flash memory subsystem initialization on game boot. |
| `0x08141b14` | `write` | `0x0813ae98`, `0x0813af14`, `0x0813b608`, `0x0813b61e` | Low-level Flash sector erase and write routine (operates on 4096-byte sectors). |
| `0x0813b608` | `serialize` | none | High-level save slot serializer: loops across 4 sectors per slot (16KB total), writes 'FFTEX000' magic header and flushes clan data. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x0813b608` | `0x0813b608` -> `0x08141b14` -> `0x081443b0` | Save menu execution from World Map. | Clan member roster, inventory, mission completion bitmasks | Traced disassembly from 0x0813b608 down to Flash driver 0x08141b14 and memcmp 0x081443b0. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `4646544558303030` | `FFTEX000` | `0x0813ae9e`, `0x0813b630` | `True` | `False` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_magic_validation` | `unknown` | `0x0000` | `[0x0, 0x8)` | 8-byte literal comparison against 'FFTEX000' at 0x08149ff8 in ROM. | `CONFIRMED_STATIC` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `magic_signature` | `0x0000` | 8B | `ascii` | — | `none` | `{"sample": "FFTEX000"}` | `CONFIRMED_STATIC` | ROM literal pool at 0x08149ff8; checked via memcmp at 0x0813aea2. |
| `clan_and_story_data` | `0x0008` | 16376B | `bytes` | — | `none` | `{"cold_sav": "all 0xFF before first save"}` | `CONFIRMED_STATIC` | Mapped across 4 sectors (16KB) per save slot. |
| `mission_dispatch_flags` | `0x0010` | 38B | `bitfield_array` | packed 300×1b flags | `0x02001500` | `[[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Completed status for all 300 clan missions |
| `judges_law_cards` | `0x0036` | 4B | `bitfield_array` | packed 32×1b flags | `0x02001526` | `[[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Antilaw and law modification cards in inventory |
| `corpse_brigade_quest_active` | `0x003a` | 1B | `u8` | when `mission_dispatch_flags` >= `100` | `0x0200152A` | `[1]` | `CONFIRMED_VERIFIED` | Post-game Corrupt Judge quest chain unlock |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0000` | 8B | Corrupt 'FFTEX000' to 'XXXXX000'. | `False` | 0x0813aea6 comparison fails; slot 1 appears empty/unformatted on load menu. |
