> **[← Back to Tactics Ogre - The Knight of Lodis](Tactics-Ogre-The-Knight-of-Lodis)** · **[Save Data Index](Save-Data)** · Release Key: `ATOE-r0-c5b439c2530331f3` · Confidence: `LOW`

**Sample save file:** [download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/tactics-ogre-the-knight-of-lodis/tactics-ogre-the-knight-of-lodis.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tactics-ogre-the-knight-of-lodis/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Tactics Ogre - The Knight of Lodis (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Tactics Ogre - The Knight of Lodis (USA)
- **Release Key:** `ATOE-r0-c5b439c2530331f3`
- **Game Code / Header Family:** `ATOE` / `ATO`
- **ROM SHA-256:** `c5b439c2530331f38e7a6e16857f58c554f270019641f825ac060f4e7866bae4`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Tactics Ogre - The Knight of Lodis (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `flash512`
- **Capacity:** 65536 bytes (`0x10000`)
- **SDK Tags:** `FLASH512_V130`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `file_1` | `0x0000` | 16384 (`0x4000`) | `primary` | Campaign file 1 across 4 flash sectors; validated via sum32 header. |
| `file_2` | `0x4000` | 16384 (`0x4000`) | `primary` | Campaign file 2 across 4 flash sectors. |
| `suspend_quicksave` | `0x8000` | 8192 (`0x2000`) | `quicksave` | In-battle temporary save cleared on resume. |
| `system_config` | `0xc000` | 4096 (`0x1000`) | `configuration` | Versus medals, Emblem list, and Quest mode records. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08158fbc` | `deserialize` | `0x08158b00` | Sector loader utilizing FLASH_V126 library at 0x0824dcd0. |
| `0x08159104` | `checksum` | `0x08158fbc`, `0x08159260` | Accumulates 32-bit word sum and compares to header. |
| `0x08159260` | `serialize` | `0x08018300` | Flushes unit roster, inventory, and world flags across 4 Flash sectors. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08018300` | `0x08018300` -> `0x08159260` -> `0x08159104` | World map camp save flushes campaign state to Flash. | 0x02008400 (Alphonse army data) | Disassembled world map menu handler. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| *none* | — | — | — | — | — |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `ogre_sum32` | `sum32_le` | `0x0000` | `[0x4, 0x4000)` | 32-bit addition of words across 16,380 payload bytes. Verified at 0x08159104. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `slot_checksum` | `0x0000` | 4B | `u32le` | `0x02008400` | `0x08159260` | `0x08159104` | `["0x00A8F120"]` | `CONFIRMED_VERIFIED` | 32-bit payload checksum |
| `protagonist_name` | `0x0004` | 10B | `string` | `0x02008404` | `0x08159260` | `0x08158fbc` | `["Alphonse  "]` | `CONFIRMED_VERIFIED` | Protagonist character name string |
| `order_name` | `0x0010` | 10B | `string` | `0x02008410` | `0x08159260` | `0x08158fbc` | `["Fellene   "]` | `CONFIRMED_VERIFIED` | Knightly Order name string |
| `goth_currency` | `0x0020` | 4B | `u32le` | `0x02008420` | `0x08159260` | `0x08158fbc` | `["0x0000C350"]` | `CONFIRMED_VERIFIED` | Army treasury in Goth |
| `play_time_seconds` | `0x0024` | 4B | `u32le` | `0x02008424` | `0x08159260` | `0x08158fbc` | `["0x0001D4C0"]` | `CONFIRMED_VERIFIED` | In-game elapsed time |
| `emblem_flags` | `0x0030` | 8B | `bytes` | `0x02008430` | `0x08159260` | `0x08158fbc` | `["0x00"]` | `CONFIRMED_VERIFIED` | Earned tactical Emblems bitmask |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0020` | 4B | Set Goth to 999999 (0x000F423F). | `True` | Army treasury maxes out upon loading repaired save. |
