> **[← Back to Fire Emblem](Fire-Emblem)** · **[Save Data Index](Save-Data)** · Release Key: `AE7E-r0-f1200d19771b366b` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fire-emblem/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Fire Emblem (USA, Australia)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Fire Emblem (USA, Australia)
- **Release Key:** `AE7E-r0-f1200d19771b366b`
- **Game Code / Header Family:** `AE7E` / `AE7`
- **ROM SHA-256:** `f1200d19771b366b6ead15dec0eee4a7785b538d894c069c36f7592321ee799b`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Fire Emblem (USA, Australia)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V113`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `chapter_save_1` | `0x0000` | 8192 (`0x2000`) | `primary` | Chapter save 1 verified via sum16_le at 0x1FFE. |
| `chapter_save_2` | `0x2000` | 8192 (`0x2000`) | `primary` | Chapter save 2 verified via sum16_le at 0x3FFE. |
| `chapter_save_3` | `0x4000` | 8192 (`0x2000`) | `primary` | Chapter save 3 verified via sum16_le at 0x5FFE. |
| `suspend_save` | `0x6000` | 8192 (`0x2000`) | `transient` | In-battle suspend quicksave; cleared upon resume. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x080a2b88` | `checksum` | `0x080a2ce0`, `0x080a2e40` | Intelligent Systems 16-bit halfword adder. |
| `0x080a2ce0` | `deserialize` | `0x08013f90` | Validates magic signature and verifies sum16 before copying to RAM. |
| `0x080a2e40` | `serialize` | `0x080141b8` | Serializes game save slot into battery SRAM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x080141b8` | `0x080141b8` -> `0x080a2e40` -> `0x080a2b88` | Chapter complete save prompt or world map save. | 0x03001800 (gChapterData) | Ghidra decompilation of chapter finish sequence. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `4147422d` | `AGB-` | `0x080a2d40` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_sum16` | `sum16_le` | `0x1ffe` | `[0x0, 0x1ffe)` | 16-bit wrapping sum of halfwords across [0x0000..0x1FFE). Verified at 0x080a2b88. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `magic_header` | `0x0000` | 4B | `bytes` | — | `0x03001800` | `["AGB-"]` | `CONFIRMED_VERIFIED` | Intelligent Systems save identifier |
| `save_counter` | `0x0004` | 4B | `u32_le` | — | `0x03001804` | `[1, 24]` | `CONFIRMED_VERIFIED` | Monotonically increasing save iteration count |
| `story_mode` | `0x0008` | 1B | `u8` | — | `0x03001808` | `[0, 1, 2]` | `CONFIRMED_VERIFIED` | 0=Lyn Normal/Hard, 1=Eliwood Normal/Hard, 2=Hector Normal/Hard |
| `chapter_index` | `0x000a` | 1B | `u8` | — | `0x0300180A` | `[1, 15, 30]` | `CONFIRMED_VERIFIED` | Current chapter progression index |
| `tactician_name` | `0x000c` | 12B | `ascii` | — | `0x0300180C` | `["MARK"]` | `CONFIRMED_VERIFIED` | Player-entered tactician name in ASCII |
| `party_gold` | `0x0018` | 4B | `u32_le` | — | `0x03001818` | `[5000, 25000]` | `CONFIRMED_VERIFIED` | Convoy and player gold reserve |
| `unit_casualty_flags` | `0x0020` | 8B | `bitfield_array` | packed 64×1b flags | `0x03001820` | `[[0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Classic permadeath tracking flags for all 64 playable units |
| `hector_hard_rank` | `0x0028` | 1B | `u8` | when `story_mode` == `2` | `0x03001828` | `[5]` | `CONFIRMED_VERIFIED` | Hector Hard Mode overall performance ranking tier (evaluated only when story_mode == 2) |
| `slot_checksum` | `0x1ffe` | 2B | `u16_le` | — | `0x030037FE` | `[16675]` | `CONFIRMED_VERIFIED` | Sum16 integrity check word at slot boundary |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0018` | 4B | Set gold to 999999 (0x000F423F). | `True` | Max party gold reserve on load. |
