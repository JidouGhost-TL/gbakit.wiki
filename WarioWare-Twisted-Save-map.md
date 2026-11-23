> **[← Back to WarioWare - Twisted!](WarioWare-Twisted)** · **[Save Data Index](Save-Data)** · Release Key: `RZWE-r0-ee1f05e0dde1ca1c` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/warioware-twisted/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: WarioWare: Twisted! (USA, Australia)

## 1. Executive Summary & Overall Confidence
- **Game Title:** WarioWare: Twisted! (USA, Australia)
- **Release Key:** `RZWE-r0-ee1f05e0dde1ca1c`
- **Game Code / Header Family:** `RZWE` / `RZW`
- **ROM SHA-256:** `ee1f05e0dde1ca1c3711cc7efddc40e13418b45edc213f70521284444ff87605`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `WarioWare: Twisted! (USA, Australia)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `flash512`
- **Capacity:** 65536 bytes (`0x10000`)
- **SDK Tags:** `FLASH512_V130`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `active_save_sector` | `0x0000` | 4096 (`0x1000`) | `primary` | Primary Flash sector verified via sum16_le at 0x0FFE. |
| `backup_save_sector` | `0x1000` | 4096 (`0x1000`) | `backup` | Backup Flash sector. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x0801f370` | `checksum` | `0x0801f410`, `0x0801f5c0` | Intelligent Systems 16-bit Flash sector checksum routine. |
| `0x0801f410` | `deserialize` | `0x08007a20` | Validates RZW0 magic, gyro bias calibration, and souvenir flags. |
| `0x0801f5c0` | `serialize` | `0x08007be0` | Erases sector and writes updated minigame records. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08007be0` | `0x08007be0` -> `0x0801f5c0` -> `0x0801f370` | Stage clear souvenir capsule award or menu exit. | 0x03001400 (gTwistedSave) | Ghidra decompilation of capsule reward sequence. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `525a5730` | `RZW0` | `0x0801f410` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `sector_sum16` | `sum16_le` | `0x0ffe` | `[0x0, 0xffe)` | 16-bit sum of bytes across [0x0000..0x0FFE). Stored at 0x0FFE. Verified at 0x0801f370. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `magic_rzw0` | `0x0000` | 4B | `ascii` | — | `0x03001400` | `["RZW0"]` | `CONFIRMED_VERIFIED` | WarioWare Twisted save header magic |
| `microgames_unlocked_flags` | `0x0004` | 28B | `bitfield_array` | packed 220×1b flags | `0x03001404` | `[[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Bitflags for all 220 gyro microgames |
| `souvenir_unlocked_flags` | `0x0020` | 17B | `bitfield_array` | packed 130×1b flags | `0x03001420` | `[[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Flags for all 130 unlocked gacha toys in Wario's room |
| `warioman_boss_unlocked` | `0x0032` | 1B | `u8` | when `microgames_unlocked_flags` >= `150` | `0x03001432` | `[1]` | `CONFIRMED_VERIFIED` | Wario-Man final stage unlocked tier |
| `gyro_bias_offset` | `0x0034` | 2B | `i16_le` | — | `0x03001434` | `[0, -12]` | `CONFIRMED_VERIFIED` | NEC/Tokin piezoelectric rate gyro zero-rate calibration bias |
| `sector_checksum` | `0x0ffe` | 2B | `u16_le` | — | `0x030023FE` | `[39304]` | `CONFIRMED_VERIFIED` | 16-bit sector checksum |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0034` | 2B | Calibrate gyro bias to +100 (0x0064). | `True` | Drifts gyro center reference point. |
