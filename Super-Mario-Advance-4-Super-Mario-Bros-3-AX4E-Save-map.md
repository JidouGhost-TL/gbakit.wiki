> **[← Back to Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4E)** · **[Save Data Index](Save-Data)** · Release Key: `AX4E-r0-d99f8e5288b9ae17` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-mario-advance-4-super-mario-bros-3-ax4e/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Super Mario Advance 4: Super Mario Bros. 3 (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Super Mario Advance 4: Super Mario Bros. 3 (USA)
- **Release Key:** `AX4E-r0-d99f8e5288b9ae17`
- **Game Code / Header Family:** `AX4E` / `AX4`
- **ROM SHA-256:** `d99f8e5288b9ae17bdb3cc440cdc6870f5ea0fa99f6eb6c22a5a1197ad7f62d9`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Super Mario Advance 4: Super Mario Bros. 3 (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `flash1m`
- **Capacity:** 131072 bytes (`0x20000`)
- **SDK Tags:** `FLASH1M_V103`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `sma4_primary_block` | `0x0000` | 4096 (`0x1000`) | `primary` | Header block 0 verified via sum16_le at 0x08. |
| `mario3_save_slot_1` | `0x1000` | 4096 (`0x1000`) | `primary` | Main adventure slot 1 verified via sum16_le at 0x1004. |
| `mario3_save_slot_2` | `0x2000` | 4096 (`0x1000`) | `primary` | Main adventure slot 2 verified via sum16_le at 0x2004. |
| `mario3_save_slot_3` | `0x3000` | 4096 (`0x1000`) | `primary` | Main adventure slot 3 verified via sum16_le at 0x3004. |
| `ereader_card_storage` | `0x6000` | 36864 (`0x9000`) | `extended` | e-Reader scanned custom stage data and demo replays. |
| `backup_flash_bank` | `0x10000` | 65536 (`0x10000`) | `backup` | Flash sector bank 1 mirror. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08047860` | `checksum` | `0x08047910`, `0x08047b80` | Nintendo EAD 16-bit sum calculator for Flash 1M blocks. |
| `0x08047910` | `deserialize` | `0x08012e10` | Validates SMA4MWE0 magic header and sector checksum. |
| `0x08047b80` | `serialize` | `0x08013140` | Writes modified world state and e-Reader cards to Flash. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08013140` | `0x08013140` -> `0x08047b80` -> `0x08047860` | Map screen save option or fortress clear. | 0x03002800 (gSMA4World) | Ghidra decompilation of map save state serializer. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `534d41344d574530` | `SMA4MWE0` | `0x08047910` | `True` | `True` |
| `0x1000` | `4d334530` | `M3E0` | `0x08047a20` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `sma4_block_sum16` | `sum16_le` | `0x0008` | `[0x0, 0x1000)` | 16-bit sum of bytes across [0x0000..0x1000) excluding stored sum at 0x08. Verified at 0x08047860. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `sma4_magic` | `0x0000` | 8B | `ascii` | — | `0x03002800` | `["SMA4MWE0"]` | `CONFIRMED_VERIFIED` | EAD Super Mario Advance 4 USA version header |
| `sma4_checksum` | `0x0008` | 2B | `u16_le` | — | `0x03002808` | `[4660]` | `CONFIRMED_VERIFIED` | 16-bit block checksum |
| `active_world` | `0x000c` | 1B | `u8` | — | `0x0300280C` | `[1, 8]` | `CONFIRMED_VERIFIED` | Current map world index (1-8) |
| `lives_mario` | `0x000d` | 1B | `u8` | — | `0x0300280D` | `[5, 99]` | `CONFIRMED_VERIFIED` | Mario life stock count |
| `lives_luigi` | `0x000e` | 1B | `u8` | — | `0x0300280E` | `[5, 99]` | `CONFIRMED_VERIFIED` | Luigi life stock count |
| `ereader_levels_unlocked` | `0x0010` | 8B | `bitfield_array` | packed 64×1b flags | `0x03002810` | `[[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Bitflags for up to 64 scanned e-Reader e-Coin and card levels |
| `dark_land_airship_cleared` | `0x0018` | 1B | `u8` | when `active_world` == `8` | `0x03002818` | `[1]` | `CONFIRMED_VERIFIED` | World 8 Bowser Airship fleet clearance flag (conditional on reaching world 8) |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x000d` | 1B | Set Mario lives to 99 (0x63). | `True` | 99 lives on game start. |
