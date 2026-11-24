> **[← Back to Metroid Fusion](Metroid-Fusion-AMTE)** · **[Save Data Index](Save-Data)** · Release Key: `AMTE-r0-a56ce3d7f8f3f4f4` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/metroid-fusion-amte/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Metroid Fusion (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Metroid Fusion (USA)
- **Release Key:** `AMTE-r0-a56ce3d7f8f3f4f4`
- **Game Code / Header Family:** `AMTE` / `AMT`
- **ROM SHA-256:** `a56ce3d7f8f3f4f4d0468d421fff5dd3ee3aec99a58244377e43aae769dc3fe8`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Metroid Fusion (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V111`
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
| `system_config` | `0x6c00` | 1024 (`0x400`) | `configuration` | Sound options, language, and gallery unlock records. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x0807f294` | `checksum` | `0x0807f350`, `0x0807f4a0` | Computes 32-bit sum over payload, checks u32le@0x10 == r1 and u32le@0x14 == ~r1. |
| `0x0807f350` | `deserialize` | `0x0805c780` | Scans primary slots; if invalid, falls back to backup slots. |
| `0x0807f4a0` | `serialize` | `0x0805c8a0` | Writes active Samus state to primary, then commits replica to backup. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x0805c8a0` | `0x0805c8a0` -> `0x0807f4a0` -> `0x0807f294` | Navigation Room Save Station interaction initiates save sequence. | 0x03001300 (gEquipment), 0x03001340 (gSamusData) | Disassembled Navigation Room save terminal handler in ROM. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `samus_sum32_complement` | `sum32_with_complement` | `0x0010` | `[0x18, 0x1200)` | 32-bit addition of words stored at 0x10, bitwise complement ~sum stored at 0x14. Verified at 0x0807f294. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `slot_checksum` | `0x0010` | 4B | `u32le` | `0x03001300` | `0x0807f4a0` | `0x0807f294` | `["0x003A4120"]` | `CONFIRMED_VERIFIED` | 32-bit payload checksum |
| `slot_checksum_inv` | `0x0014` | 4B | `u32le` | `0x03001304` | `0x0807f4a0` | `0x0807f2a0` | `["0xFFC5BEDF"]` | `CONFIRMED_VERIFIED` | Bitwise NOT complement of checksum |
| `energy_tanks` | `0x0020` | 2B | `u16le` | `0x03001340` | `0x0807f4b0` | `0x0807f360` | `["0x000E"]` | `CONFIRMED_VERIFIED` | Current Energy Tanks count |
| `missile_capacity` | `0x0024` | 2B | `u16le` | `0x03001344` | `0x0807f4b4` | `0x0807f364` | `["0x00FA"]` | `CONFIRMED_VERIFIED` | Total missile ammunition capacity |
| `suit_type` | `0x0028` | 1B | `u8` | `0x03001348` | `0x0807f4b8` | `0x0807f368` | `["0x02"]` | `CONFIRMED_VERIFIED` | Active suit upgrade (0=Fusion, 1=Varia, 2=Gravity, 3=Omega) |
| `game_time_frames` | `0x0030` | 4B | `u32le` | `0x03001350` | `0x0807f4c0` | `0x0807f370` | `["0x00087610"]` | `CONFIRMED_VERIFIED` | In-game frame counter |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0020` | 2B | Set Energy Tanks to 20 (0x0014). | `True` | Samus spawns with 20 Energy Tanks upon loading repaired save. |
