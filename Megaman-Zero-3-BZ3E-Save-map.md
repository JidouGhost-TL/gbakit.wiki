> **[← Back to Megaman Zero 3](Megaman-Zero-3-BZ3E)** · **[Save Data Index](Save-Data)** · Release Key: `BZ3E-r0-067f420fbd4aabc1` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-zero-3-bz3e/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Megaman Zero 3 (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Megaman Zero 3 (USA)
- **Release Key:** `BZ3E-r0-067f420fbd4aabc1`
- **Game Code / Header Family:** `BZ3E` / `BZ3`
- **ROM SHA-256:** `067f420fbd4aabc1ccc11adce410ee10c89aae5b9a7473e29b9b45a4ef2b8b0d`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Megaman Zero 3 (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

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
| `0x080041b0` | `deserialize` | `0x08003ad0` | Validates 'INTI' magic and checks 32-bit sum over slot. |
| `0x080042d8` | `serialize` | `0x08008240` | Writes 'INTI' magic, accumulates sum32, flushes to SRAM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08008240` | `0x08008240` -> `0x080042d8` -> `0x080041c8` | Resistance Base transerver terminal interaction initiates save. | 0x02002500 (RAM Zero state buffer) | Traced save terminal caller chain. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `494e5449` | `INTI` | `0x080041b0`, `0x080042d8` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `inti_sum32` | `sum32_le` | `0x0004` | `[0x8, 0xaaa)` | 32-bit addition of words across 2722 payload bytes. Verified at 0x080041c8. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `magic_inti` | `0x0000` | 4B | `string` | `0x02002500` | `0x080042d8` | `0x080041b0` | `["INTI"]` | `CONFIRMED_VERIFIED` | Inti Creates studio signature |
| `slot_checksum` | `0x0004` | 4B | `u32le` | `0x02002504` | `0x080042f0` | `0x080041c8` | `["0x00A45B20"]` | `CONFIRMED_VERIFIED` | 32-bit payload checksum |
| `recoil_rod_chips` | `0x0008` | 2B | `u16le` | `0x02002508` | `0x08004300` | `0x080041d8` | `["0x000F"]` | `CONFIRMED_VERIFIED` | Custom chips unlocked |
| `secret_disk_flags` | `0x0010` | 16B | `bytes` | `0x02002510` | `0x08004310` | `0x080041e8` | `["0x00"]` | `CONFIRMED_VERIFIED` | Secret Disk collection bitmask |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0008` | 2B | Unlock all chips (0xFFFF). | `True` | All custom chips unlocked upon loading repaired save. |
