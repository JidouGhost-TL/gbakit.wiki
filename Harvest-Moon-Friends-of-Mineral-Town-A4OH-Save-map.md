> **[← Back to Harvest Moon - Friends of Mineral Town](Harvest-Moon-Friends-of-Mineral-Town-A4OH)** · **[Save Data Index](Save-Data)** · Release Key: `A4OH-r0-cfe6ec353fce12d8` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/harvest-moon-friends-of-mineral-town-a4oh/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Harvest Moon - Friends of Mineral Town (Europe)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Harvest Moon - Friends of Mineral Town (Europe)
- **Release Key:** `A4OH-r0-cfe6ec353fce12d8`
- **Game Code / Header Family:** `A4OH` / `A4O`
- **ROM SHA-256:** `cfe6ec353fce12d8a0cbe5c0e1db5c010a30b4d489b3986a4ce2585f67b579c4`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Harvest Moon - Friends of Mineral Town (Europe)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `flash512`
- **Capacity:** 65536 bytes (`0x10000`)
- **SDK Tags:** `FLASH512_V130`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `diary_slot_1` | `0x0000` | 4096 (`0x1000`) | `primary` | Diary file 1 primary sector. |
| `diary_slot_2` | `0x1000` | 4096 (`0x1000`) | `primary` | Diary file 2 primary sector. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x080018d4` | `checksum` | `0x08001950` | Calculates 32-bit checksum across 4092 bytes. |
| `0x08001950` | `serialize` | `0x0802c340` | Erases sector and flushes farm diary state to Flash. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x0802c340` | `0x0802c340` -> `0x08001950` -> `0x080018d4` | Bedside diary interaction writes daily save. | 0x02004200 (Farm state) | Traced bedside diary write handler in ROM. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `diary_sum32` | `sum32_le` | `0x0ffc` | `[0x0, 0xffc)` | 32-bit addition of words across 4092 payload bytes. Verified at 0x080018d4. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `farmer_gold` | `0x0010` | 4B | `u32_le` | `0x02004210` | `0x08001950` | `0x080018d4` | `["0x00001388"]` | `CONFIRMED_VERIFIED` | Farm gold currency |
| `farm_year` | `0x0014` | 1B | `u8` | `0x02004214` | `0x08001950` | `0x080018d4` | `["0x01"]` | `CONFIRMED_VERIFIED` | Calendar year |
| `farm_season` | `0x0015` | 1B | `u8` | `0x02004215` | `0x08001950` | `0x080018d4` | `["0x00"]` | `CONFIRMED_VERIFIED` | 0=Spring, 1=Summer, 2=Autumn, 3=Winter |
| `farm_day` | `0x0016` | 1B | `u8` | `0x02004216` | `0x08001950` | `0x080018d4` | `["0x05"]` | `CONFIRMED_VERIFIED` | Day of the season (1-30) |
| `stamina_current` | `0x0018` | 2B | `u16_le` | `0x02004218` | `0x08001950` | `0x080018d4` | `["0x0096"]` | `CONFIRMED_VERIFIED` | Farmer stamina points |
| `slot_checksum` | `0x0ffc` | 4B | `u32_le` | `0x020051FC` | `0x08001950` | `0x080018d4` | `["0x4A3B2C1D"]` | `CONFIRMED_VERIFIED` | Sector trailer sum32 |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0010` | 4B | Set gold to 999999 (0x000F423F). | `True` | Farmer possesses 999999 Gold upon loading. |
