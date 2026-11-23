> **[← Back to Super Robot Taisen - Original Generation](Super-Robot-Taisen-Original-Generation)** · **[Save Data Index](Save-Data)** · Release Key: `AOGE-r0-01a80584a608bd8d` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-robot-taisen-original-generation/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Super Robot Taisen - Original Generation (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Super Robot Taisen - Original Generation (USA)
- **Release Key:** `AOGE-r0-01a80584a608bd8d`
- **Game Code / Header Family:** `AOGE` / `AOG`
- **ROM SHA-256:** `01a80584a608bd8dc9e5f5f6b21be371b29a2886c95f1903ba882febe8e6e5a6`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Super Robot Taisen - Original Generation (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V111`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_1` | `0x0000` | 4096 (`0x1000`) | `primary` | Intermission save slot 1 verified by 32-bit sum at 0x20. |
| `slot_2` | `0x1000` | 4096 (`0x1000`) | `primary` | Slot 2. |
| `slot_3` | `0x2000` | 4096 (`0x1000`) | `primary` | Slot 3. |
| `quick_save` | `0x3000` | 4096 (`0x1000`) | `backup` | Combat quick-save. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x0802f310` | `checksum` | `0x0802f430`, `0x0802f550` | Computes 32-bit word sum. |
| `0x0802f430` | `deserialize` | `0x08011200` | Validates checksum. |
| `0x0802f550` | `serialize` | `0x08011340` | Writes funds, PP, and mech upgrade levels. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08011340` | `0x08011340` -> `0x0802f550` -> `0x0802f310` | Intermission Save option commits fleet funds. | 0x03002D00 (gSRTState) | Ghidra trace of intermission menu handler. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `intermission_sum32` | `sum32_le` | `0x0020` | `[0x24, 0x1000)` | 32-bit sum across [0x24..0x1000). Verified at 0x0802f310. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `pilot_funds` | `0x0024` | 4B | `u32_le` | `0x03002D24` | `0x0802f550` | `0x0802f430` | `["0x000F423F"]` | `CONFIRMED_VERIFIED` | Intermission treasury funds |
| `pilot_turns` | `0x0028` | 2B | `u16_le` | `0x03002D28` | `0x0802f550` | `0x0802f430` | `["0x0028"]` | `CONFIRMED_VERIFIED` | Total turn counter |
| `active_route` | `0x002a` | 1B | `u8` | `0x03002D2A` | `0x0802f550` | `0x0802f430` | `["0x00"]` | `CONFIRMED_VERIFIED` | Ryusei (0) or Kyosuke (1) route |
| `mech_upgrade_level` | `0x002b` | 1B | `u8` | `0x03002D2B` | `0x0802f550` | `0x0802f430` | `["0x05"]` | `CONFIRMED_VERIFIED` | Gespenst upgrade step |
| `stage_index` | `0x002c` | 2B | `u16_le` | `0x03002D2C` | `0x0802f550` | `0x0802f430` | `["0x000C"]` | `CONFIRMED_VERIFIED` | Current scenario stage number |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0024` | 4B | Set funds to 999999 (0x000F423F). | `True` | Fleet has 999999 funds for upgrades. |
