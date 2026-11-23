> **[← Back to Final Fantasy VI Advance](Final-Fantasy-VI-Advance)** · **[Save Data Index](Save-Data)** · Release Key: `BZ6E-r0-1310f2ad3c13f544` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-vi-advance/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Final Fantasy VI Advance (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Final Fantasy VI Advance (USA)
- **Release Key:** `BZ6E-r0-1310f2ad3c13f544`
- **Game Code / Header Family:** `BZ6E` / `BZ6`
- **ROM SHA-256:** `1310f2ad3c13f5446cf6c43d01d48aad640d6b8a4fbba2b92c776f4f6d90e6ff`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Final Fantasy VI Advance (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V112`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_1` | `0x0000` | 6144 (`0x1800`) | `primary` | Save slot 1 with FF6A header magic and sum16 at 0x17FE. |
| `slot_2` | `0x1800` | 6144 (`0x1800`) | `primary` | Save slot 2. |
| `slot_3` | `0x3000` | 6144 (`0x1800`) | `primary` | Save slot 3. |
| `slot_4` | `0x4800` | 6144 (`0x1800`) | `primary` | Save slot 4. |
| `quicksave` | `0x6000` | 6144 (`0x1800`) | `transient` | Quicksave slot. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08048190` | `checksum` | `0x08048210`, `0x08048380` | 16-bit byte accumulator for FF6. |
| `0x08048210` | `deserialize` | `0x08019050` | Validates FF6A magic and slot checksum. |
| `0x08048380` | `serialize` | `0x080191c0` | Writes party, espers, and world state to SRAM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x080191c0` | `0x080191c0` -> `0x08048380` -> `0x08048190` | Save point or airship save prompt. | 0x03005000 (gFF6Save) | Ghidra decompilation of menu save dispatch. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `46463641` | `FF6A` | `0x08048210` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_sum16` | `sum16_le` | `0x17fe` | `[0x4, 0x17fe)` | 16-bit sum of bytes across [0x0004..0x17FE). Stored at 0x17FE. Verified at 0x08048190. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `magic_ff6a` | `0x0000` | 4B | `ascii` | — | `0x03005000` | `["FF6A"]` | `CONFIRMED_VERIFIED` | Final Fantasy VI Advance identifier |
| `save_counter` | `0x0004` | 4B | `u32_le` | — | `0x03005004` | `[1, 20]` | `CONFIRMED_VERIFIED` | Save counter |
| `world_phase` | `0x0008` | 1B | `u8` | — | `0x03005008` | `[0, 1]` | `CONFIRMED_VERIFIED` | 0=World of Balance, 1=World of Ruin |
| `gil` | `0x000c` | 4B | `u32_le` | — | `0x0300500C` | `[50000]` | `CONFIRMED_VERIFIED` | Party funds |
| `esper_acquisition_flags` | `0x0010` | 4B | `bitfield_array` | packed 32×1b flags | `0x03005010` | `[[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Packed flags for 32 magicite espers |
| `dragon_den_keys` | `0x0014` | 1B | `bitfield_array` | packed 8×1b flags | `0x03005014` | `[[0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Defeat flags for the 8 legendary dragons unlocking Dragon's Den in World of Ruin |
| `slot_checksum` | `0x17fe` | 2B | `u16_le` | — | `0x030067FE` | `[21554]` | `CONFIRMED_VERIFIED` | 16-bit slot checksum |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x000c` | 4B | Set Gil to 9999999 (0x0098967F). | `True` | Max party funds. |
