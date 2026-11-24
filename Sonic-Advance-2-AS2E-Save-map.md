> **[← Back to Sonic Advance 2](Sonic-Advance-2-AS2E)** · **[Save Data Index](Save-Data)** · Release Key: `AS2E-r0-f2b7a3329401a027` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-advance-2-as2e/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Sonic Advance 2 (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Sonic Advance 2 (USA)
- **Release Key:** `AS2E-r0-f2b7a3329401a027`
- **Game Code / Header Family:** `AS2E` / `AS2`
- **ROM SHA-256:** `f2b7a3329401a0279c13d800a7fae51922c222ffda9dd73489feee72da01a88b`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Sonic Advance 2 (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V112`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `system_and_char_data` | `0x0000` | 1072 (`0x430`) | `primary` | Verified by sum32 at offset 0x042C. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x080029b4` | `checksum` | `0x08002a20` | Accumulates 32-bit word sum across slot. |
| `0x08002a20` | `serialize` | `0x08008410` | Writes Sonic state to SRAM and commits checksum. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08008410` | `0x08008410` -> `0x08002a20` -> `0x080029b4` | Stage clear / Act results screen triggers save. | 0x02001400 (Active character state) | Traced Act results clear dispatcher. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_sum32` | `sum32_le` | `0x042c` | `[0x0, 0x42c)` | 32-bit addition of words across 1068 payload bytes. Verified at 0x080029b4. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `sonic_lives` | `0x0000` | 1B | `u8` | `0x02001400` | `0x08002a20` | `0x080029b4` | `["0x05"]` | `CONFIRMED_VERIFIED` | Sonic lives counter |
| `rings_bank` | `0x0002` | 2B | `u16_le` | `0x02001402` | `0x08002a20` | `0x080029b4` | `["0x012C"]` | `CONFIRMED_VERIFIED` | Banked rings count |
| `emeralds_bitmask` | `0x0004` | 1B | `u8` | `0x02001404` | `0x08002a20` | `0x080029b4` | `["0x7F"]` | `CONFIRMED_VERIFIED` | 7 Chaos Emeralds collected flags |
| `sound_test_unlocked` | `0x0005` | 1B | `u8` | `0x02001405` | `0x08002a20` | `0x080029b4` | `["0x01"]` | `CONFIRMED_VERIFIED` | 1=Sound test menu unlocked |
| `slot_checksum` | `0x042c` | 4B | `u32_le` | `0x0200182C` | `0x08002a20` | `0x080029b4` | `["0x005C2B10"]` | `CONFIRMED_VERIFIED` | 32-bit payload checksum |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0000` | 1B | Set Sonic lives to 99 (0x63). | `True` | Sonic spawns with 99 lives. |
