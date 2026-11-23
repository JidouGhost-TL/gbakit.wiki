> **[← Back to 007 - NightFire](007-NightFire)** · **[Save Data Index](Save-Data)** · Release Key: `A7OE-r0-b39b223cfa5a6e19` · Confidence: `HIGH`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/007-nightfire/007-nightfire.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/007-nightfire/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: 007 - NightFire (USA, Europe) (En,Fr,De)

## 1. Executive Summary & Overall Confidence
- **Game Title:** 007 - NightFire (USA, Europe) (En,Fr,De)
- **Release Key:** `A7OE-r0-b39b223cfa5a6e19`
- **Game Code / Header Family:** `A7OE` / `A7O`
- **ROM SHA-256:** `b39b223cfa5a6e19de3f7c3a9aca254a41eb2eebcf2718c8e0d0575291f7e903`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `007 - NightFire (USA, Europe) (En,Fr,De)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom512`
- **Capacity:** 512 bytes (`0x200`)
- **SDK Tags:** `EEPROM_V122`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_0` | `0x0000` | 128 (`0x80`) | `primary` | Verified valid if u32le@0x00 == 0x23456789 AND sum16_le(0x00..0x7E) == u16le@0x7E. Selected by in-game profile selector. |
| `slot_1` | `0x0080` | 128 (`0x80`) | `primary` | Verified valid if u32le@0x80 == 0x23456789 AND sum16_le(0x80..0xFE) == u16le@0xFE. |
| `slot_2` | `0x0100` | 128 (`0x80`) | `primary` | Verified valid if u32le@0x100 == 0x23456789 AND sum16_le(0x100..0x17E) == u16le@0x17E. |
| `slot_3` | `0x0180` | 128 (`0x80`) | `primary` | Verified valid if u32le@0x180 == 0x23456789 AND sum16_le(0x180..0x1FE) == u16le@0x1FE. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x0801c714` | `read` | `0x080044d2`, `0x0801c8c8` | Low-level serial EEPROM read driver: streams 64 bits (8 bytes) from EEPROM address via DMA3 MMIO 0x040000D4 into stack/RAM. |
| `0x0801c7c4` | `write` | `0x080044fe`, `0x0801c912` | Low-level serial EEPROM write driver: serializes 64 bits (8 bytes) to EEPROM bus address via DMA3 bitstream. |
| `0x0801c8a0` | `checksum` | `0x0800452e`, `0x0801c922` | Low-level serial EEPROM verify driver: reads 64 bits from EEPROM and performs byte-by-byte comparison against source buffer. |
| `0x08004498` | `serialize` | `0x080096b0`, `0x08010fbe` | EEPROM block transfer coordinator. Loops through 8-byte blocks, converting byte offsets to block indices (r >> 3), managing retry logic up to 3 times on verify failure. |
| `0x08003038` | `checksum` | `0x080096ca`, `0x08010fb0` | 16-bit halfword addition checksum accumulator over 126 bytes (63 halfwords), returning 16-bit sum in r0. |
| `0x08009660` | `deserialize` | none | Save file loader: reads 512 bytes from EEPROM into RAM buffer 0x0201f080, checks magic 0x23456789 and verifies sum16_le checksum. |
| `0x08010f80` | `serialize` | none | Save file serializer: checks dirty flags in 0x0203a264, writes magic 0x23456789, computes sum16_le at offset 0x7E, and flushes 128-byte slot to EEPROM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08010f80` | `0x08010f80` -> `0x08003038` -> `0x08004498` -> `0x0801c7c4` -> `0x0801c8a0` | Mission complete / options menu save trigger flushes active mission profile to designated EEPROM slot. | 0x0201f080 (RAM save buffer), 0x0203a264 (slot dirty bitmask) | Disassembled caller branch from 0x08010f80 down to 0x08004498 block writer and 0x08003038 checksum calculator in ROM. |
| `0x08009660` | `0x08009660` -> `0x08004498` -> `0x0801c714` -> `0x08003038` | Boot-time title sequence save discovery and profile integrity validation. | 0x0201f080 (RAM save buffer mirror) | Traced ROM loader at 0x08009660 comparing header magic against literal pool constant 0x23456789. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `89674523` | `.gE#` | `0x080096bc`, `0x08010fa8` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_0_checksum` | `sum16_le` | `0x007e` | `[0x0, 0x7e)` | 16-bit little-endian sum of all 16-bit halfwords across the 126-byte payload (bytes 0x00..0x7E). Computed by loop at 0x08003038. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `magic_signature` | `0x0000` | 4B | `u32_le` | `0x0201f080` | `0x08010faa` | `0x080096ba` | `{"cap-01-future-1.sav": "0x23456789"}` | `CONFIRMED_VERIFIED` | Ghidra decompilation at 0x08010faa stores literal 0x23456789; loader at 0x080096bc validates cmp r1, r0; verified in saves/cap-01-future-1.sav. |
| `profile_status_flags` | `0x0004` | 4B | `u32_le` | `0x0201f084` | `0x08010f80` | `0x08009660` | `{"cap-01-future-1.sav": "0x00000001"}` | `CONFIRMED_VERIFIED` | saves/cap-01-future-1.sav shows bytes 0x04-0x07 = 01 00 00 00. |
| `mission_progress_and_stats` | `0x0008` | 118B | `bytes` | `0x0201f088` | `0x08010f80` | `0x08009660` | `{"cap-01-future-1.sav": "fill 0xff"}` | `CONFIRMED_STATIC` | Mapped across slot 0 bounds [0x08..0x7E] before stored checksum. |
| `slot_checksum` | `0x007e` | 2B | `u16_le` | `0x0201f0fe` | `0x08010fb4` | `0x080096d0` | `{"cap-01-future-1.sav": "0x9489"}` | `CONFIRMED_VERIFIED` | Decompiled routine at 0x08003038; matches stored value 0x9489 exactly in cap-01-future-1.sav. |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0000` | 4B | Corrupt magic 0x23456789 to 0x00000000. | `False` | 0x080096bc magic comparison fails; game treats slot 0 as empty/unformatted. |
| `0x007e` | 2B | Invert slot checksum bits (0x9489 -> 0x6B76). | `False` | 0x080096d6 checksum comparison fails; game alerts save corruption or reverts to default. |
