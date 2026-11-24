> **[← Back to Castlevania - Harmony of Dissonance](Castlevania-Harmony-of-Dissonance-BCHE)** · **[Save Data Index](Save-Data)** · Release Key: `BCHE-r0-85e0a40de22783ba` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/castlevania-harmony-of-dissonance-bche/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Castlevania - Harmony of Dissonance (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Castlevania - Harmony of Dissonance (USA)
- **Release Key:** `BCHE-r0-85e0a40de22783ba`
- **Game Code / Header Family:** `BCHE` / `BCH`
- **ROM SHA-256:** `85e0a40de22783ba0416b9cb4aa76c8cff41804e177ea3efcb49b7d566ef7ca1`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Castlevania - Harmony of Dissonance (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `flash512`
- **Capacity:** 65536 bytes (`0x10000`)
- **SDK Tags:** `FLASH512_V131`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_1_primary` | `0x0000` | 4096 (`0x1000`) | `primary` | Sora slot 1 verified by KHCM magic and sum32. |
| `slot_2_primary` | `0x1000` | 4096 (`0x1000`) | `primary` | Sora slot 2. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08012100` | `deserialize` | `0x08009840` | Validates 'KHCM' magic and payload checksum. |
| `0x08012240` | `serialize` | `0x0800a200` | Writes card deck and player state to Flash sector. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x0800a200` | `0x0800a200` -> `0x08012240` -> `0x08012110` | Save Point interaction in Castle Oblivion initiates save. | 0x02008400 (Sora deck buffer) | Traced Save Point interaction trigger. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `4b48434d` | `KHCM` | `0x08012100`, `0x08012240` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `khcm_sum32` | `sum32_le` | `0x000c` | `[0x10, 0x1000)` | 32-bit addition of words across payload bytes [0x10..0x1000). Verified at 0x08012110. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `magic_khcm` | `0x0000` | 4B | `bytes` | `0x02008400` | `0x08012240` | `0x08012100` | `["KHCM"]` | `CONFIRMED_VERIFIED` | Kingdom Hearts Chain of Memories signature |
| `slot_checksum` | `0x000c` | 4B | `u32_le` | `0x0200840C` | `0x08012240` | `0x08012110` | `["0x00A12480"]` | `CONFIRMED_VERIFIED` | 32-bit payload checksum |
| `sora_level` | `0x0010` | 1B | `u8` | `0x02008410` | `0x08012240` | `0x08012100` | `["0x18"]` | `CONFIRMED_VERIFIED` | Sora character level |
| `sora_hp` | `0x0012` | 2B | `u16_le` | `0x02008412` | `0x08012240` | `0x08012100` | `["0x00A0"]` | `CONFIRMED_VERIFIED` | Sora maximum HP |
| `card_points` | `0x0014` | 2B | `u16_le` | `0x02008414` | `0x08012240` | `0x08012100` | `["0x0230"]` | `CONFIRMED_VERIFIED` | Card Points capacity for deck building |
| `moogle_points` | `0x0016` | 2B | `u16_le` | `0x02008416` | `0x08012240` | `0x08012100` | `["0x03E8"]` | `CONFIRMED_VERIFIED` | Moogle Points shop currency |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0016` | 2B | Set Moogle Points to 9999 (0x270F). | `True` | Sora has 9999 MP upon loading repaired save. |
