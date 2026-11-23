> **[← Back to Breath of Fire](Breath-of-Fire)** · **[Save Data Index](Save-Data)** · Release Key: `ABFE-r0-3289aec193497c86` · Confidence: `HIGH`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/breath-of-fire/breath-of-fire.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/breath-of-fire/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Breath of Fire (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Breath of Fire (USA)
- **Release Key:** `ABFE-r0-3289aec193497c86`
- **Game Code / Header Family:** `ABFE` / `ABF`
- **ROM SHA-256:** `3289aec193497c86c3c769b42c1024a1d491d48f15b90fcb58910dca0a79647a`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Breath of Fire (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V112@998516`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_0` | `0x0000` | 1280 (`0x500`) | `primary` | Validated by 6-byte ASCII magic 'CAPCOM' at offset 0x29E and sum16_le checksum at 0x00. |
| `slot_1` | `0x0500` | 1280 (`0x500`) | `primary` | Validated by 'CAPCOM' at offset 1280 + 0x29E and sum16_le at 1280. |
| `slot_2` | `0x0a00` | 1280 (`0x500`) | `primary` | Validated by 'CAPCOM' at offset 2560 + 0x29E and sum16_le at 2560. |
| `slot_3` | `0x0f00` | 1280 (`0x500`) | `primary` | Validated by 'CAPCOM' at offset 3840 + 0x29E and sum16_le at 3840. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x080040e4` | `serialize` | `0x08043ae0`, `0x08043b3e` | SRAM slot transfer coordinator: converts slot index (r * 0x500 + 0x0E000000) and delegates to copy primitives. |
| `0x080a0664` | `write` | `0x08004120` | Nintendo AGB SDK WriteSram primitive. |
| `0x080a06d4` | `checksum` | `0x08004128` | Nintendo AGB SDK VerifySram primitive. |
| `0x080440f8` | `deserialize` | `0x08043ae6` | Magic validation: compares 6 bytes at offset 0x29E against 'CAPCOM'. |
| `0x08043aa8` | `deserialize` | none | Save slot loader: reads 1280 bytes, validates 'CAPCOM' magic at 0x29E, and checks sum16_le checksum against offset 0. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08043aa8` | `0x08043aa8` -> `0x080040e4` -> `0x080440f8` | Inn / save point record book save event. | Ryu and party stats, gold, item bag, dragon transformations | Traced disassembly from 0x08043aa8 down to 0x080040e4 and 0x080440f8. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x029e` | `434150434f4d` | `CAPCOM` | `0x080440f8` | `True` | `False` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_0_checksum` | `sum16_le` | `0x0000` | `[0x2, 0x4fb)` | 16-bit sum of all bytes from byte offset 2 to 0x4FA (1273 bytes). Computed by loop at 0x08043af8-0x08043b10. | `CONFIRMED_STATIC` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `slot_checksum` | `0x0000` | 2B | `u16_le` | `none` | `0x080040e4` | `0x08043b12` | `{"sample": "0x0000"}` | `CONFIRMED_STATIC` | Decompiled routine at 0x08043af6. |
| `party_data_block_a` | `0x0002` | 668B | `bytes` | `none` | `0x080040e4` | `0x08043afe` | `{"sample": "Party stats, gold, equipment"}` | `CONFIRMED_STATIC` | Payload preceding magic. |
| `magic_signature` | `0x029e` | 6B | `ascii` | `none` | `0x080040e4` | `0x080440f8` | `{"sample": "CAPCOM"}` | `CONFIRMED_STATIC` | Literal string in ROM at 0x08044120 checked by 0x08044104. |
| `party_data_block_b` | `0x02a4` | 604B | `bytes` | `none` | `0x080040e4` | `0x08043afe` | `{"sample": "Storyline events, world map flags"}` | `CONFIRMED_STATIC` | Payload following magic up to byte 1280. |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x029e` | 6B | Corrupt 'CAPCOM' to 'XXXXXX'. | `False` | 0x080440f8 check fails; slot rejected as empty. |
| `0x0000` | 2B | Invert checksum halfword. | `False` | 0x08043b14 sum comparison fails; slot rejected as corrupted. |
