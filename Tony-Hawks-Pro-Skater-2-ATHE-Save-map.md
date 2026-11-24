> **[← Back to Tony Hawk's Pro Skater 2](Tony-Hawks-Pro-Skater-2-ATHE)** · **[Save Data Index](Save-Data)** · Release Key: `ATHE-r0-2b499d56f17ffe89` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tony-hawks-pro-skater-2-athe/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Tony Hawk's Pro Skater 2 (USA, Europe)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Tony Hawk's Pro Skater 2 (USA, Europe)
- **Release Key:** `ATHE-r0-2b499d56f17ffe89`
- **Game Code / Header Family:** `ATHE` / `ATH`
- **ROM SHA-256:** `2b499d56f17ffe895ce9fb56154a2c5274048400462790b383212a69fa184b16`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Tony Hawk's Pro Skater 2 (USA, Europe)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom512`
- **Capacity:** 512 bytes (`0x200`)
- **SDK Tags:** `EEPROM_V111`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `profile_1` | `0x0000` | 96 (`0x60`) | `primary` | Career profile slot 1. |
| `profile_2` | `0x0060` | 96 (`0x60`) | `primary` | Career profile slot 2. |
| `profile_3` | `0x00c0` | 96 (`0x60`) | `primary` | Career profile slot 3. |
| `profile_4` | `0x0120` | 96 (`0x60`) | `primary` | Career profile slot 4. |
| `high_scores` | `0x0180` | 64 (`0x40`) | `auxiliary` | High scores records. |
| `settings` | `0x01c0` | 64 (`0x40`) | `configuration` | Audio options and button bindings. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08003120` | `checksum` | `0x080031d4` | Computes 16-bit sum across profile payload. |
| `0x080031d4` | `serialize` | `0x08007200` | Writes profile payload, calculates sum16, flushes to EEPROM 4K. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08007200` | `0x08007200` -> `0x080031d4` -> `0x08003120` | Career competition end or options menu save. | 0x02005400 (Active career RAM buffer) | Traced career progression save handler. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| *none* | — | — | — | — | — |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `profile_sum16` | `sum16_le` | `0x005e` | `[0x0, 0x5e)` | 16-bit sum across 94 bytes of profile block. Verified at 0x08003120. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `skater_id` | `0x0000` | 1B | `u8` | `0x02005400` | `0x080031d4` | `0x08003120` | `["0x00"]` | `CONFIRMED_VERIFIED` | 0=Tony Hawk, 1=Bob Burnquist, 2=Steve Caballero, etc. |
| `career_cash` | `0x0004` | 4B | `u32le` | `0x02005404` | `0x080031d4` | `0x08003120` | `["0x000124F0"]` | `CONFIRMED_VERIFIED` | Career cash earned |
| `stat_air` | `0x0008` | 1B | `u8` | `0x02005408` | `0x080031d4` | `0x08003120` | `["0x07"]` | `CONFIRMED_VERIFIED` | Air stat points |
| `stat_hangtime` | `0x0009` | 1B | `u8` | `0x02005409` | `0x080031d4` | `0x08003120` | `["0x06"]` | `CONFIRMED_VERIFIED` | Hangtime stat points |
| `stat_ollie` | `0x000a` | 1B | `u8` | `0x0200540A` | `0x080031d4` | `0x08003120` | `["0x08"]` | `CONFIRMED_VERIFIED` | Ollie stat points |
| `profile_checksum` | `0x005e` | 2B | `u16le` | `0x0200545E` | `0x080031d4` | `0x08003120` | `["0x2A15"]` | `CONFIRMED_VERIFIED` | 16-bit profile checksum |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0004` | 4B | Set cash to 999999 (0x000F423F). | `True` | Career cash maxed out if checksum repaired. |
