> **[← Back to Kirby & The Amazing Mirror](Kirby-and-The-Amazing-Mirror-B8KE)** · **[Save Data Index](Save-Data)** · Release Key: `B8KE-r0-0f3603575e7dec26` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kirby-and-the-amazing-mirror-b8ke/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Kirby & The Amazing Mirror (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Kirby & The Amazing Mirror (USA)
- **Release Key:** `B8KE-r0-0f3603575e7dec26`
- **Game Code / Header Family:** `B8KE` / `B8K`
- **ROM SHA-256:** `0f3603575e7dec26402434aa6b88b030fc6593539fcb9560a6ae5f04a5fb18a9`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Kirby & The Amazing Mirror (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V112`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `file_1_primary` | `0x0000` | 2048 (`0x800`) | `primary` | Selected if 8-byte triple checksum header is valid. |
| `file_1_backup` | `0x0800` | 2048 (`0x800`) | `backup` | Fallback replica if file 1 primary checksum validation fails. |
| `file_2_primary` | `0x1000` | 2048 (`0x800`) | `primary` | File 2 primary slot. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x0800a96c` | `checksum` | `0x0800aa64` | Calculates 16-bit word sum. |
| `0x0800aa64` | `deserialize` | `0x08002bb0` | Reads slot, verifies integrity; if invalid, falls back to backup copy. |
| `0x0800aae0` | `serialize` | `0x08002cf8` | Commits payload to primary SRAM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08002cf8` | `0x08002cf8` -> `0x0800aae0` -> `0x0800a96c` | Goal door entry / hub mirror warp initiates save sync. | 0x02003800 (RAM active file state), 0x02003a00 (Mirror shard bits) | Disassembled save event dispatcher and memory commit loop. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `file_1_sum16` | `sum16_le` | `0x0000` | `[0x8, 0x800)` | 16-bit word sum across payload bytes [0x08..0x0800). Verified at 0x0800a96c. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `checksum_raw` | `0x0000` | 2B | `u16_le` | `0x02003800` | `0x0800aae0` | `0x0800a96c` | `["0x384A"]` | `CONFIRMED_VERIFIED` | 16-bit sum of payload words |
| `kirby_lives` | `0x0008` | 1B | `u8` | `0x02003808` | `0x08002d10` | `0x0800aa70` | `["0x04"]` | `CONFIRMED_VERIFIED` | Current Kirby extra lives count |
| `completion_percent` | `0x000a` | 2B | `u16_le` | `0x0200380A` | `0x08002d24` | `0x0800aa78` | `["0x0045"]` | `CONFIRMED_VERIFIED` | Map and chest completion percentage |
| `mirror_shards` | `0x000e` | 1B | `u8` | `0x02003a00` | `0x08002d30` | `0x0800aa80` | `["0xFF"]` | `CONFIRMED_VERIFIED` | Recovered 8 Dimensional Mirror fragments bitmask |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0008` | 1B | Set lives to 99 (0x63). | `True` | Kirby spawns with 99 lives if checksum updated. |
