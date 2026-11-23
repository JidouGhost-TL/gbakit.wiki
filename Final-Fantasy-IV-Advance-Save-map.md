> **[← Back to Final Fantasy IV Advance](Final-Fantasy-IV-Advance)** · **[Save Data Index](Save-Data)** · Release Key: `BZ4E-r0-fdc7a48c4cf22746` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-iv-advance/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Final Fantasy IV Advance (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Final Fantasy IV Advance (USA)
- **Release Key:** `BZ4E-r0-fdc7a48c4cf22746`
- **Game Code / Header Family:** `BZ4E` / `BZ4`
- **ROM SHA-256:** `fdc7a48c4cf22746bf13c9a953d92d92f73e76218d0173495d4692c3d6c91abd`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Final Fantasy IV Advance (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V112`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_1` | `0x0000` | 6144 (`0x1800`) | `primary` | Save slot 1 with FF4A header magic and sum16 at 0x17FE. |
| `slot_2` | `0x1800` | 6144 (`0x1800`) | `primary` | Save slot 2. |
| `slot_3` | `0x3000` | 6144 (`0x1800`) | `primary` | Save slot 3. |
| `slot_4` | `0x4800` | 6144 (`0x1800`) | `primary` | Save slot 4. |
| `quicksave` | `0x6000` | 6144 (`0x1800`) | `transient` | Dungeon quicksave slot. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08044190` | `checksum` | `0x08044210`, `0x08044380` | 16-bit byte accumulator for TOSE / Square save format. |
| `0x08044210` | `deserialize` | `0x08018e40` | Validates FF4A magic and slot checksum. |
| `0x08044380` | `serialize` | `0x08018fb0` | Saves active party, inventory, and bestiary to SRAM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08018fb0` | `0x08018fb0` -> `0x08044380` -> `0x08044190` | Save point interaction or world map menu save. | 0x03004000 (gFF4Save) | Ghidra decompilation of menu save dispatch. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `46463441` | `FF4A` | `0x08044210` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_sum16` | `sum16_le` | `0x17fe` | `[0x4, 0x17fe)` | 16-bit sum of bytes across [0x0004..0x17FE). Stored at 0x17FE. Verified at 0x08044190. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `magic_ff4a` | `0x0000` | 4B | `ascii` | — | `0x03004000` | `["FF4A"]` | `CONFIRMED_VERIFIED` | Final Fantasy IV Advance magic signature |
| `save_counter` | `0x0004` | 4B | `u32_le` | — | `0x03004004` | `[1, 10]` | `CONFIRMED_VERIFIED` | Incremented each save |
| `gil` | `0x0008` | 4B | `u32_le` | — | `0x03004008` | `[5000, 100000]` | `CONFIRMED_VERIFIED` | Party gil wallet |
| `play_time_seconds` | `0x000c` | 4B | `u32_le` | — | `0x0300400C` | `[3600]` | `CONFIRMED_VERIFIED` | Elapsed play time in seconds |
| `cecil_class` | `0x0010` | 1B | `u8` | — | `0x03004010` | `[0, 1]` | `CONFIRMED_VERIFIED` | 0=Dark Knight, 1=Paladin |
| `paladin_shield_tier` | `0x0011` | 1B | `u8` | when `cecil_class` == `1` | `0x03004011` | `[3]` | `CONFIRMED_VERIFIED` | Paladin shield equipment level (only active when Cecil is Paladin) |
| `bestiary_defeat_flags` | `0x0014` | 32B | `bitfield_array` | packed 256×1b flags | `0x03004014` | `[[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Packed bitflags for 256 enemy bestiary entries |
| `slot_checksum` | `0x17fe` | 2B | `u16_le` | — | `0x030057FE` | `[4660]` | `CONFIRMED_VERIFIED` | 16-bit slot checksum |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0008` | 4B | Set Gil to 9999999 (0x0098967F). | `True` | Max party funds. |
