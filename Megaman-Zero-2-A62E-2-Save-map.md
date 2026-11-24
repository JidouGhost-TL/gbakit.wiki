> **[← Back to Megaman Zero 2](Megaman-Zero-2-A62E-2)** · **[Save Data Index](Save-Data)** · Release Key: `A62E-r0-4bb8b71ca8d50b5a` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-zero-2-a62e-2/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Megaman Zero 2 (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Megaman Zero 2 (USA)
- **Release Key:** `A62E-r0-4bb8b71ca8d50b5a`
- **Game Code / Header Family:** `A62E` / `A62`
- **ROM SHA-256:** `4bb8b71ca8d50b5a8f0c737082d8f86c9ad31bd0abebddfa519b3af1ff3853a5`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Megaman Zero 2 (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V113`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_0_primary` | `0x0000` | 2730 (`0xaaa`) | `primary` | File 1 primary; verified by 'INTI' magic and u32le sum at offset 0x04. |
| `slot_1_primary` | `0x0aaa` | 2730 (`0xaaa`) | `primary` | File 2 primary. |
| `slot_0_backup` | `0x4000` | 2730 (`0xaaa`) | `backup` | File 1 backup replica. |
| `slot_1_backup` | `0x4aaa` | 2730 (`0xaaa`) | `backup` | File 2 backup replica. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08004124` | `deserialize` | `0x08003a50` | Validates 'INTI' magic and checks 32-bit sum over slot. |
| `0x08004248` | `serialize` | `0x08008100` | Writes 'INTI' magic, accumulates sum32, flushes to SRAM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08008100` | `0x08008100` -> `0x08004248` -> `0x0800413c` | Resistance Base transerver terminal interaction initiates save. | 0x02002300 (RAM Zero state buffer) | Traced save terminal caller chain. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `494e5449` | `INTI` | `0x08004124`, `0x08004248` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `inti_sum32` | `sum32_le` | `0x0004` | `[0x8, 0xaaa)` | 32-bit addition of words across 2722 payload bytes. Verified at 0x0800413c. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `magic_inti` | `0x0000` | 4B | `string` | `0x02002300` | `0x08004248` | `0x08004124` | `["INTI"]` | `CONFIRMED_VERIFIED` | Inti Creates studio signature |
| `slot_checksum` | `0x0004` | 4B | `u32le` | `0x02002304` | `0x08004260` | `0x0800413c` | `["0x00A45B20"]` | `CONFIRMED_VERIFIED` | 32-bit payload checksum |
| `zero_crystals` | `0x0008` | 4B | `u32le` | `0x02002308` | `0x08004270` | `0x08004150` | `["0x000007D0"]` | `CONFIRMED_VERIFIED` | Energy Crystals count |
| `chain_rod_level` | `0x000c` | 1B | `u8` | `0x0200230C` | `0x08004278` | `0x08004158` | `["0x03"]` | `CONFIRMED_VERIFIED` | Chain Rod weapon proficiency |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0008` | 4B | Set Energy Crystals to 9999 (0x0000270F). | `True` | Zero possesses 9999 EC upon loading repaired save. |
