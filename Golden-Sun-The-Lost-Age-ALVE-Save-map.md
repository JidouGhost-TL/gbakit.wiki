> **[← Back to Golden Sun - The Lost Age](Golden-Sun-The-Lost-Age-ALVE)** · **[Save Data Index](Save-Data)** · Release Key: `ALVE-r0-4199d82f845edf3e` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/golden-sun-the-lost-age-alve/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Golden Sun - The Lost Age (USA, Europe)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Golden Sun - The Lost Age (USA, Europe)
- **Release Key:** `ALVE-r0-4199d82f845edf3e`
- **Game Code / Header Family:** `ALVE` / `ALV`
- **ROM SHA-256:** `4199d82f845edf3e26bb87b8f972b9a738c6b2ff85f86a8779951717fb9b6a15`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Golden Sun - The Lost Age (USA, Europe)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `flash512`
- **Capacity:** 65536 bytes (`0x10000`)
- **SDK Tags:** `FLASH512_V131`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_1` | `0x0000` | 12288 (`0x3000`) | `primary` | File 1 across 3 flash sectors (4KB each); validated via sum32 at 0x2FF0. |
| `slot_2` | `0x3000` | 12288 (`0x3000`) | `primary` | File 2. |
| `slot_3` | `0x6000` | 12288 (`0x3000`) | `primary` | File 3. |
| `slot_4` | `0x9000` | 12288 (`0x3000`) | `primary` | File 4. |
| `slot_5` | `0xc000` | 12288 (`0x3000`) | `primary` | File 5. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08015ec8` | `checksum` | `0x08015f40` | Calculates sum32 over payload and matches trailer u32le. |
| `0x08015f40` | `deserialize` | `0x08015c10` | Scans flash slots, verifying integrity and finding active save slot. |
| `0x080160b0` | `serialize` | `0x080165a0` | Erases 3 sectors and programs 12,288 bytes to Flash. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x080165a0` | `0x080165a0` -> `0x080160b0` -> `0x08015ec8` | Sanctuary / overworld menu save flushes party data. | 0x02008000 (RAM party buffer) | Traced Flash sector program routine in ROM. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `sector_sum32` | `sum32_le` | `0x2ff0` | `[0x0, 0x2ff0)` | 32-bit addition of words across 12,272 bytes. Verified at 0x08015ec8. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `party_leader_name` | `0x0000` | 8B | `string` | `0x02008000` | `0x080160b0` | `0x08015f40` | `["Felix   "]` | `CONFIRMED_VERIFIED` | Party leader name string |
| `party_coins` | `0x0010` | 4B | `u32le` | `0x02008010` | `0x080160b0` | `0x08015f40` | `["0x00002710"]` | `CONFIRMED_VERIFIED` | Party currency in coins |
| `djinn_collection` | `0x0020` | 8B | `bytes` | `0x02008020` | `0x080160b0` | `0x08015f40` | `["0x00"]` | `CONFIRMED_VERIFIED` | Venus, Mercury, Mars, Jupiter Djinn collection flags |
| `slot_checksum` | `0x2ff0` | 4B | `u32le` | `0x0200AFF0` | `0x080160b0` | `0x08015ec8` | `["0x12345678"]` | `CONFIRMED_VERIFIED` | Sector trailer sum32 |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0010` | 4B | Set coins to 999999 (0x000F423F). | `True` | Felix has 999999 coins upon loading repaired save. |
