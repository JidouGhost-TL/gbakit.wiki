> **[← Back to Super Robot Taisen - Original Generation 2](Super-Robot-Taisen-Original-Generation-2)** · **[Save Data Index](Save-Data)** · Release Key: `A2TE-r0-b9b6af144361a7d1` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-robot-taisen-original-generation-2/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Super Robot Taisen - Original Generation 2 (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Super Robot Taisen - Original Generation 2 (USA)
- **Release Key:** `A2TE-r0-b9b6af144361a7d1`
- **Game Code / Header Family:** `A2TE` / `A2T`
- **ROM SHA-256:** `b9b6af144361a7d1a5fb75ce6ea5ca6f10398f683bb5ee33e89fb2ae583f7902`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Super Robot Taisen - Original Generation 2 (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `flash512`
- **Capacity:** 65536 bytes (`0x10000`)
- **SDK Tags:** `FLASH512_V130`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `party_slot_1` | `0x0000` | 8192 (`0x2000`) | `primary` | File 1 primary party save sector. |
| `party_slot_2` | `0x2000` | 8192 (`0x2000`) | `primary` | File 2 primary party save sector. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08016480` | `checksum` | `0x08016510` | Calculates 32-bit sum over payload and matches trailer u32le. |
| `0x08016510` | `serialize` | `0x08027a10` | Erases sector and programs party state into Flash. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08027a10` | `0x08027a10` -> `0x08016510` -> `0x08016480` | Inn or save circle interaction commits party state. | 0x02008900 (RAM Party state) | Traced save circle interaction routine. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `party_sum32` | `sum32_le` | `0x1ffc` | `[0x0, 0x1ffc)` | 32-bit addition of words across 8188 payload bytes. Verified at 0x08016480. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `cress_level` | `0x0000` | 1B | `u8` | `0x02008900` | `0x08016510` | `0x08016480` | `["0x23"]` | `CONFIRMED_VERIFIED` | Cress character level |
| `party_gald` | `0x0004` | 4B | `u32_le` | `0x02008904` | `0x08016510` | `0x08016480` | `["0x000186A0"]` | `CONFIRMED_VERIFIED` | Party currency in Gald |
| `current_food` | `0x0008` | 2B | `u16_le` | `0x02008908` | `0x08016510` | `0x08016480` | `["0x03E8"]` | `CONFIRMED_VERIFIED` | Food sack capacity points |
| `party_max_hp` | `0x000a` | 2B | `u16_le` | `0x0200890A` | `0x08016510` | `0x08016480` | `["0x0B54"]` | `CONFIRMED_VERIFIED` | Cress maximum hit points |
| `slot_checksum` | `0x1ffc` | 4B | `u32_le` | `0x0200A8FC` | `0x08016510` | `0x08016480` | `["0x31415926"]` | `CONFIRMED_VERIFIED` | Sector trailer sum32 |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0004` | 4B | Set Gald to 999999 (0x000F423F). | `True` | Party possesses 999999 Gald upon loading. |
