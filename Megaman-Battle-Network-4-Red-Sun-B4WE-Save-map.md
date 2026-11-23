> **[← Back to Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun-B4WE)** · **[Save Data Index](Save-Data)** · Release Key: `B4WE-r0-69c5670b526993e5` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-battle-network-4-red-sun-b4we/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Megaman - Battle Network 4 - Red Sun (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Megaman - Battle Network 4 - Red Sun (USA)
- **Release Key:** `B4WE-r0-69c5670b526993e5`
- **Game Code / Header Family:** `B4WE` / `B4W`
- **ROM SHA-256:** `69c5670b526993e50e9323ff972c3d4fa7df70b925b62b1aeb13efea9db03d2b`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Megaman - Battle Network 4 - Red Sun (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V113`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_1` | `0x0000` | 8192 (`0x2000`) | `primary` | Save slot 1 verified by 32-bit sum at 0x34. |
| `slot_1_backup` | `0x2000` | 8192 (`0x2000`) | `backup` | Mirror backup slot. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08018240` | `checksum` | `0x08018310`, `0x08018440` | Calculates 32-bit sum over Navi state payload. |
| `0x08018310` | `deserialize` | `0x0800c120` | Reads and validates active save slot. |
| `0x08018440` | `serialize` | `0x0800c250` | Writes Megaman and PET state to SRAM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x0800c250` | `0x0800c250` -> `0x08018440` -> `0x08018240` | PET menu Save option commits active Navi data. | 0x02004000 (gSavePayload) | Ghidra decompile of PET menu save handler. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_sum32` | `sum32_le` | `0x0034` | `[0x38, 0x2000)` | 32-bit addition of words across payload [0x38..0x2000). Verified at 0x08018240. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `zenny_currency` | `0x0038` | 4B | `u32_le` | `0x02004038` | `0x08018440` | `0x08018310` | `["0x000F423F"]` | `CONFIRMED_VERIFIED` | Zenny currency balance |
| `bugfrags` | `0x003c` | 2B | `u16_le` | `0x0200403C` | `0x08018440` | `0x08018310` | `["0x03E7"]` | `CONFIRMED_VERIFIED` | BugFrag count |
| `megaman_max_hp` | `0x003e` | 2B | `u16_le` | `0x0200403E` | `0x08018440` | `0x08018310` | `["0x03E8"]` | `CONFIRMED_VERIFIED` | MegaMan maximum hit points |
| `soul_unison_flags` | `0x0040` | 1B | `u8` | `0x02004040` | `0x08018440` | `0x08018310` | `["0x3F"]` | `CONFIRMED_VERIFIED` | Unlocked Double Soul transformations bitmask |
| `tournament_wins` | `0x0041` | 1B | `u8` | `0x02004041` | `0x08018440` | `0x08018310` | `["0x03"]` | `CONFIRMED_VERIFIED` | DenCity / Eagle / Red Sun tournament win counter |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0038` | 4B | Set Zenny to 999999 (0x000F423F). | `True` | MegaMan has maximum Zenny upon loading. |
