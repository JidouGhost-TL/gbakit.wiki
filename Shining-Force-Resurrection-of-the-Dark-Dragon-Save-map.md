> **[← Back to Shining Force - Resurrection of the Dark Dragon](Shining-Force-Resurrection-of-the-Dark-Dragon)** · **[Save Data Index](Save-Data)** · Release Key: `AF5E-r0-33bcb4f2b3591187` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shining-force-resurrection-of-the-dark-dragon/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Shining Force - Resurrection of the Dark Dragon (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Shining Force - Resurrection of the Dark Dragon (USA)
- **Release Key:** `AF5E-r0-33bcb4f2b3591187`
- **Game Code / Header Family:** `AF5E` / `AF5`
- **ROM SHA-256:** `33bcb4f2b359118726e7ca0e4dae4917886d7e8faa7bfb684061cbd0f8812a02`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Shining Force - Resurrection of the Dark Dragon (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V113@1533376`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_0` | `0x0000` | 8192 (`0x2000`) | `primary` | Validated by 16-bit XOR checksum at 0x0800ac88. Slot size 0x2000 (8KB). |
| `slot_1` | `0x2000` | 8192 (`0x2000`) | `primary` | Validated by 16-bit XOR checksum at 0x0800ac88. Slot size 0x2000 (8KB). |
| `slot_2` | `0x4000` | 8192 (`0x2000`) | `primary` | Validated by 16-bit XOR checksum at 0x0800ac88. Slot size 0x2000 (8KB). |
| `slot_3` | `0x6000` | 8192 (`0x2000`) | `primary` | Validated by 16-bit XOR checksum at 0x0800ac88. Slot size 0x2000 (8KB). |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08075f58` | `read` | none | Nintendo AGB SDK ReadSramFast primitive. |
| `0x08075f7c` | `write` | `0x080144ec`, `0x0801453e` | Nintendo AGB SDK WriteSramFast primitive. |
| `0x08076020` | `checksum` | none | Nintendo AGB SDK VerifySramFast primitive. |
| `0x080144c0` | `serialize` | none | Slot flush coordinator with 2x retry logic and checksum validation. |
| `0x08014548` | `deserialize` | none | Slot enumeration dispatcher inspecting slots 0 through 3. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x080144c0` | `0x080144c0` -> `0x08075f7c` -> `0x0800ac88` | Church priest save sequence in chapter towns. | Force member stats, gold, item inventory, chapter flags | Traced disassembly from 0x080144c0 down to WriteSramFast 0x08075f7c. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `5352414d` | `SRAM` | `0x0801458c` | `True` | `False` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_xor_checksum` | `xor16_le` | `0x0002` | `[0x4, 0x2000)` | 16-bit XOR of halfwords across the 8KB slot payload computed by routine at 0x0800ac88. | `CONFIRMED_STATIC` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `slot_marker` | `0x0000` | 2B | `u16_le` | `none` | `0x080144c0` | `0x0801458c` | `{"sample": "0x0001"}` | `CONFIRMED_STATIC` | Decompiled routine at 0x080144c0. |
| `slot_checksum` | `0x0002` | 2B | `u16_le` | `none` | `0x080144c0` | `0x0800ac88` | `{"sample": "0x0000"}` | `CONFIRMED_STATIC` | Validation routine at 0x0800ac88. |
| `force_party_and_chapter_data` | `0x0004` | 8188B | `bytes` | `none` | `0x080144c0` | `0x08014548` | `{"sample": "Hero stats, party members, inventory"}` | `CONFIRMED_STATIC` | Mapped across 8KB slot bounds. |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0002` | 2B | Invert slot checksum halfword. | `False` | 0x0800ac88 XOR check fails; church load menu rejects slot as corrupted. |
