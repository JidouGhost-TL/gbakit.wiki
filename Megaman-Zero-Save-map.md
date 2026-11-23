> **[← Back to Megaman Zero](Megaman-Zero)** · **[Save Data Index](Save-Data)** · Release Key: `AZCE-r0-cf505422d68295fb` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-zero/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Megaman Zero (USA, Europe)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Megaman Zero (USA, Europe)
- **Release Key:** `AZCE-r0-cf505422d68295fb`
- **Game Code / Header Family:** `AZCE` / `AZC`
- **ROM SHA-256:** `cf505422d68295fba36136a49a3c9dedb104ab16aa542edaeecbb89efdd57807`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Megaman Zero (USA, Europe)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V112`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_0_primary` | `0x0000` | 2730 (`0xaaa`) | `primary` | File 1 primary; verified by 'INTI' magic and u32le sum at offset 0x04. |
| `slot_1_primary` | `0x0aaa` | 2730 (`0xaaa`) | `primary` | File 2 primary. |
| `slot_2_primary` | `0x1554` | 2730 (`0xaaa`) | `primary` | File 3 primary. |
| `slot_0_backup` | `0x4000` | 2730 (`0xaaa`) | `backup` | File 1 backup replica. |
| `slot_1_backup` | `0x4aaa` | 2730 (`0xaaa`) | `backup` | File 2 backup replica. |
| `slot_2_backup` | `0x5554` | 2730 (`0xaaa`) | `backup` | File 3 backup replica. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08003f44` | `deserialize` | `0x08003920` | Validates 'INTI' magic and checks 32-bit sum over slot. |
| `0x08004068` | `serialize` | `0x08007a20` | Writes 'INTI' magic, accumulates sum32, flushes to primary and backup SRAM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08007a20` | `0x08007a20` -> `0x08004068` -> `0x08003f5c` | Resistance Base transerver terminal interaction initiates save. | 0x02002100 (RAM Zero state buffer) | Traced transerver terminal menu execution tree. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `494e5449` | `INTI` | `0x08003f44`, `0x08004068` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `inti_sum32` | `sum32_le` | `0x0004` | `[0x8, 0xaaa)` | 32-bit addition of words across 2722 payload bytes. Verified at 0x08003f5c. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `magic_inti` | `0x0000` | 4B | `string` | `0x02002100` | `0x08004068` | `0x08003f44` | `["INTI"]` | `CONFIRMED_VERIFIED` | Inti Creates studio signature |
| `slot_checksum` | `0x0004` | 4B | `u32le` | `0x02002104` | `0x08004084` | `0x08003f5c` | `["0x00A45B20"]` | `CONFIRMED_VERIFIED` | 32-bit payload checksum |
| `zero_crystals` | `0x0008` | 4B | `u32le` | `0x02002108` | `0x08004090` | `0x08003f70` | `["0x000007D0"]` | `CONFIRMED_VERIFIED` | Energy Crystals inventory count |
| `zero_rank` | `0x000c` | 1B | `u8` | `0x0200210C` | `0x08004098` | `0x08003f78` | `["0x01"]` | `CONFIRMED_VERIFIED` | Hunter mission rank (0=S, 1=A, 2=B, 3=C, 4=D, 5=E, 6=F) |
| `cyber_elf_flags` | `0x0010` | 16B | `bytes` | `0x02002110` | `0x080040A0` | `0x08003f80` | `["0x00"]` | `CONFIRMED_VERIFIED` | Cyber-Elf collection and growth bitmask |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0008` | 4B | Set Energy Crystals to 9999 (0x0000270F). | `True` | Zero possesses 9999 EC for elf feeding upon loading repaired save. |
