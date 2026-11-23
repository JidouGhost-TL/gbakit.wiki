> **[← Back to Megaman Zero 4](Megaman-Zero-4)** · **[Save Data Index](Save-Data)** · Release Key: `B4ZE-r0-61c344754f25f8ec` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-zero-4/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Megaman Zero 4 (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Megaman Zero 4 (USA)
- **Release Key:** `B4ZE-r0-61c344754f25f8ec`
- **Game Code / Header Family:** `B4ZE` / `B4Z`
- **ROM SHA-256:** `61c344754f25f8ec56531731718d9b60e561662bc86e8589f4426493cf42aaec`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Megaman Zero 4 (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom8k`
- **Capacity:** 8192 bytes (`0x2000`)
- **SDK Tags:** `EEPROM_V124`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_0_primary` | `0x0000` | 1360 (`0x550`) | `primary` | File 1 primary on EEPROM 64K; 'INTI' magic and sum32 at 0x04. |
| `slot_1_primary` | `0x0550` | 1360 (`0x550`) | `primary` | File 2 primary. |
| `slot_2_primary` | `0x0aa0` | 1360 (`0x550`) | `primary` | File 3 primary. |
| `slot_0_backup` | `0x1000` | 1360 (`0x550`) | `backup` | File 1 backup replica. |
| `slot_1_backup` | `0x1550` | 1360 (`0x550`) | `backup` | File 2 backup replica. |
| `slot_2_backup` | `0x1aa0` | 1360 (`0x550`) | `backup` | File 3 backup replica. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08004810` | `deserialize` | `0x080040f0` | EEPROM 64K DMA3 stream reader and 'INTI' integrity check. |
| `0x08004928` | `serialize` | `0x08008d50` | EEPROM 64K serializer updating sum32 at 0x04. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08008d50` | `0x08008d50` -> `0x08004928` -> `0x08004834` | Caravan trailer terminal interaction saves mission profile. | 0x02002700 (RAM Zero state buffer) | Traced Caravan save terminal handler. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `494e5449` | `INTI` | `0x08004810`, `0x08004928` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `inti_sum32_eeprom` | `sum32_le` | `0x0004` | `[0x8, 0x550)` | 32-bit addition of words across 1352 payload bytes. Verified at 0x08004834. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `magic_inti` | `0x0000` | 4B | `string` | `0x02002700` | `0x08004928` | `0x08004810` | `["INTI"]` | `CONFIRMED_VERIFIED` | Inti Creates studio signature |
| `slot_checksum` | `0x0004` | 4B | `u32le` | `0x02002704` | `0x08004940` | `0x08004834` | `["0x00523A10"]` | `CONFIRMED_VERIFIED` | 32-bit payload checksum |
| `zero_ec` | `0x0008` | 4B | `u32le` | `0x02002708` | `0x08004950` | `0x08004840` | `["0x000007D0"]` | `CONFIRMED_VERIFIED` | Energy Crystals balance |
| `weather_report` | `0x000c` | 1B | `u8` | `0x0200270C` | `0x08004958` | `0x08004848` | `["0x01"]` | `CONFIRMED_VERIFIED` | Mission Weather selection flag |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0008` | 4B | Set EC to 9999 (0x0000270F). | `True` | Zero has 9999 EC upon loading repaired save. |
