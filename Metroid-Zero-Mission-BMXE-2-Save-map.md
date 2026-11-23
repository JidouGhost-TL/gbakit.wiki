> **[← Back to Metroid - Zero Mission](Metroid-Zero-Mission-BMXE-2)** · **[Save Data Index](Save-Data)** · Release Key: `BMXE-r0-fc94f65380b65b87` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/metroid-zero-mission-bmxe-2/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Metroid - Zero Mission (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Metroid - Zero Mission (USA)
- **Release Key:** `BMXE-r0-fc94f65380b65b87`
- **Game Code / Header Family:** `BMXE` / `BMX`
- **ROM SHA-256:** `fc94f65380b65b870a30b9b04b39cca1dc63d6e46a4a373d3904adc0912ebc37`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Metroid - Zero Mission (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V113`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `file_1_primary` | `0x0000` | 4608 (`0x1200`) | `primary` | Samus file 1 primary; verified by sum32 at 0x10 and ~sum32 at 0x14. |
| `file_2_primary` | `0x1200` | 4608 (`0x1200`) | `primary` | Samus file 2 primary. |
| `file_3_primary` | `0x2400` | 4608 (`0x1200`) | `primary` | Samus file 3 primary. |
| `file_1_backup` | `0x3600` | 4608 (`0x1200`) | `backup` | Samus file 1 backup replica. |
| `file_2_backup` | `0x4800` | 4608 (`0x1200`) | `backup` | Samus file 2 backup replica. |
| `file_3_backup` | `0x5a00` | 4608 (`0x1200`) | `backup` | Samus file 3 backup replica. |
| `system_config` | `0x6c00` | 1024 (`0x400`) | `configuration` | Time attack, gallery unlocks, and classic Metroid ROM unlock. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08073a66` | `checksum` | `0x08073b10`, `0x08073c40` | Calculates 32-bit word sum and checks dual-complement invariant. |
| `0x08073b10` | `deserialize` | `0x08051200` | Reads primary slots; if invalid, falls back to backup slots. |
| `0x08073c40` | `serialize` | `0x08051390` | Writes active Samus state to primary and backup SRAM slots. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08051390` | `0x08051390` -> `0x08073c40` -> `0x08073a66` | Save Room pod interaction flushes profile to SRAM. | 0x03001500 (gEquipment), 0x03001540 (gSamusData) | Traced Save Room interaction event routine. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `samus_sum32_complement` | `sum32_with_complement` | `0x0010` | `[0x18, 0x1200)` | 32-bit word sum at 0x10, bitwise complement ~sum at 0x14. Verified at 0x08073a66. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `slot_checksum` | `0x0010` | 4B | `u32le` | `0x03001500` | `0x08073c40` | `0x08073a66` | `["0x00412B90"]` | `CONFIRMED_VERIFIED` | 32-bit payload checksum |
| `slot_checksum_inv` | `0x0014` | 4B | `u32le` | `0x03001504` | `0x08073c40` | `0x08073a70` | `["0xFFBED46F"]` | `CONFIRMED_VERIFIED` | Bitwise NOT complement of checksum |
| `energy_tanks` | `0x0020` | 2B | `u16le` | `0x03001540` | `0x08073c50` | `0x08073b20` | `["0x000C"]` | `CONFIRMED_VERIFIED` | Energy Tanks collected |
| `missiles_count` | `0x0024` | 2B | `u16le` | `0x03001544` | `0x08073c54` | `0x08073b24` | `["0x00FA"]` | `CONFIRMED_VERIFIED` | Missile ammunition capacity |
| `power_bombs` | `0x0028` | 2B | `u16le` | `0x03001548` | `0x08073c58` | `0x08073b28` | `["0x0012"]` | `CONFIRMED_VERIFIED` | Power Bomb capacity |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0020` | 2B | Set Energy Tanks to 20 (0x0014). | `True` | Samus has 20 Energy Tanks upon loading repaired save. |
