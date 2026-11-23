> **[← Back to Advance Guardian Heroes](Advance-Guardian-Heroes)** · **[Save Data Index](Save-Data)** · Release Key: `BGCE-r0-9b34f8aa61f9b306` · Confidence: `HIGH`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/advance-guardian-heroes/advance-guardian-heroes.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/advance-guardian-heroes/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Advance Guardian Heroes (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Advance Guardian Heroes (USA)
- **Release Key:** `BGCE-r0-9b34f8aa61f9b306`
- **Game Code / Header Family:** `BGCE` / `BGC`
- **ROM SHA-256:** `9b34f8aa61f9b3065bf5d2c5816f259c3ce348ba5a507c83aa9343690e0bdb4c`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Advance Guardian Heroes (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom512`
- **Capacity:** 512 bytes (`0x200`)
- **SDK Tags:** `EEPROM_V124@7689668`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `system_header_block` | `0x0000` | 64 (`0x40`) | `global_config` | Verified if ASCII magic at 0x00 matches '     AGH' and format version tag at 0x0C matches '005\xfa'. |
| `story_and_characters_block` | `0x0040` | 448 (`0x1c0`) | `primary` | Direct persistent record for character stat points, campaign unlocks, and vs modes. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x080e45c0` | `read` | `0x080e47e4` | Low-level serial EEPROM read driver: streams 64 bits from EEPROM via DMA3 MMIO 0x040000D4 into stack. |
| `0x080e4684` | `write` | none | Low-level serial EEPROM write driver: serializes 64 bits to EEPROM bus address via DMA3 bitstream. |
| `0x080e47e4` | `checksum` | `0x080e483c` | Low-level serial EEPROM verify driver: reads 64 bits and compares against source buffer. |
| `0x080e483c` | `serialize` | none | EEPROM multi-block transfer loop: processes 64-bit blocks sequentially with verify retry. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x080e483c` | `0x080e483c` -> `0x080e47e4` -> `0x080e45c0` -> `0x080e4540` | Save trigger flushes active hero stats and progress to EEPROM blocks. | 0x02000000-0x0203FFFF (gameplay RAM state) | Traced caller hierarchy in ghidra/callgraph.json and ghidra/save_related_functions.c. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `2020202020484741` | `     AGH` | `0x080e45c0`, `0x080e4684` | `True` | `True` |
| `0x000c` | `fa353030` | `.500` | `0x080e45c0`, `0x080e4684` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `magic_and_version_guard` | `unknown` | `0x0000` | `[0x0, 0x10)` | Integrity is guarded by exact 8-byte ASCII title tag ('     AGH') and 4-byte revision tag ('005\xfa') comparison; no algebraic checksum loop is used. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `game_id_magic` | `0x0000` | 8B | `ascii` | `none` | `0x080e4684` | `0x080e45c0` | `{"cap-00-future-0.sav": "     AGH"}` | `CONFIRMED_VERIFIED` | saves/cap-00-future-0.sav bytes 0x00-0x07 match '     AGH' exactly. |
| `version_tag` | `0x000c` | 4B | `bytes` | `none` | `0x080e4684` | `0x080e45c0` | `{"cap-00-future-0.sav": "fa353030"}` | `CONFIRMED_VERIFIED` | saves/cap-00-future-0.sav bytes 0x0C-0x0F match fa353030. |
| `hero_stats_and_story_unlocks` | `0x0010` | 496B | `bytes` | `none` | `0x080e483c` | `0x080e483c` | `{"cap-00-future-0.sav": "partially populated state bytes"}` | `CONFIRMED_STATIC` | Active bytes in saves/cap-00-future-0.sav at offsets 0x17, 0x2B-0x2E, 0x1B0-0x1D8, 0x1DE-0x200. |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0000` | 8B | Corrupt ASCII '     AGH' to '     XXX'. | `False` | EEPROM validation check fails on boot; save is treated as unformatted. |
