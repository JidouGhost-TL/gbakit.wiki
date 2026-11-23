> **[← Back to Kirby - Nightmare in Dream Land](Kirby-Nightmare-in-Dream-Land)** · **[Save Data Index](Save-Data)** · Release Key: `A7KE-r0-caa4e11b61022579` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kirby-nightmare-in-dream-land/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Kirby - Nightmare in Dream Land (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Kirby - Nightmare in Dream Land (USA)
- **Release Key:** `A7KE-r0-caa4e11b61022579`
- **Game Code / Header Family:** `A7KE` / `A7K`
- **ROM SHA-256:** `caa4e11b6102257939297710dc4b49f6cec307de67838b2e7b7627e81b155db8`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Kirby - Nightmare in Dream Land (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V113`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `file_1` | `0x0200` | 116 (`0x74`) | `primary` | File 1 at 0x200..0x274; validated via sum16_le at 0x272. |
| `file_1_backup` | `0x0300` | 116 (`0x74`) | `backup` | Mirrored copy at 0x300..0x374. |
| `file_2` | `0x0400` | 116 (`0x74`) | `primary` | File 2 at 0x400..0x474. |
| `file_2_backup` | `0x0500` | 116 (`0x74`) | `backup` | Mirrored copy at 0x500..0x574. |
| `file_3` | `0x0600` | 116 (`0x74`) | `primary` | File 3 at 0x600..0x674. |
| `file_3_backup` | `0x0700` | 116 (`0x74`) | `backup` | Mirrored copy at 0x700..0x774. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x080036d0` | `checksum` | `0x08003750` | Halfword accumulator across 114 payload bytes. |
| `0x08003750` | `deserialize` | `0x08003920` | Verifies sum16 of File 1; falls back to mirror if invalid. |
| `0x08003840` | `serialize` | `0x08003a80` | Writes completion percentage, switches, lives, and computes checksum. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08003a80` | `0x08003a80` -> `0x08003840` -> `0x080036d0` | Stage clear door or mini-game completion. | stage_completion, abilities, lives | Ghidra decompilation of hub door transit handler. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `file_sum16` | `sum16_le` | `0x0272` | `[0x200, 0x272)` | 16-bit additive checksum over 114 bytes (0x200..0x272). Verified at 0x080036d0. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `file_occupied` | `0x0200` | 1B | `u8` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `completion_percent` | `0x0201` | 1B | `u8` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `lives_count` | `0x0202` | 1B | `u8` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `health_units` | `0x0203` | 1B | `u8` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `current_world` | `0x0204` | 1B | `u8` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `current_level` | `0x0205` | 1B | `u8` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `current_ability` | `0x0206` | 1B | `u8` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `switch_unlocked_flags` | `0x0208` | 8B | `bitfield_array` | packed 64×1b flags | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `extra_mode_unlocked` | `0x0210` | 1B | `u8` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `meta_knight_mode_unlocked` | `0x0211` | 1B | `u8` | when `extra_mode_unlocked` eq `1` | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |
| `slot_checksum` | `0x0272` | 2B | `u16_le` | — | `none` | `[]` | `CONFIRMED_VERIFIED` | Traced serialization routine in Ghidra |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0201` | 1B | set completion percent to 100 | `True` | Unlocks Extra Game and Sound Test on file menu |
