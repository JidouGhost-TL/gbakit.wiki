> **[← Back to Gunstar Super Heroes](Gunstar-Super-Heroes-BHGE)** · **[Save Data Index](Save-Data)** · Release Key: `BHGE-r0-392eff9282764f7e` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/gunstar-super-heroes-bhge/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Gunstar Super Heroes (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Gunstar Super Heroes (USA)
- **Release Key:** `BHGE-r0-392eff9282764f7e`
- **Game Code / Header Family:** `BHGE` / `BHG`
- **ROM SHA-256:** `392eff9282764f7ef9e6d91b677660ec105bde53dae450088a94d86e647cd171`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Gunstar Super Heroes (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom8k`
- **Capacity:** 8192 bytes (`0x2000`)
- **SDK Tags:** `EEPROM_V124`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `system_header` | `0x0000` | 64 (`0x40`) | `global_header` | Magic 'GSH\0' at 0x00, sum16 at 0x3E. |
| `red_campaign` | `0x0040` | 512 (`0x200`) | `primary` | Red character campaign progress. |
| `blue_campaign` | `0x0240` | 512 (`0x200`) | `primary` | Blue character campaign progress. |
| `system_header_backup` | `0x1000` | 64 (`0x40`) | `backup` | Backup system header. |
| `red_campaign_backup` | `0x1040` | 512 (`0x200`) | `backup` | Backup Red campaign replica. |
| `blue_campaign_backup` | `0x1240` | 512 (`0x200`) | `backup` | Backup Blue campaign replica. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08001e40` | `deserialize` | `0x08001a10` | Validates 'GSH' magic and verifies system header sum16. |
| `0x08001fa4` | `serialize` | `0x08005b60` | Writes header magic, computes checksum, and writes to primary and backup EEPROM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08005b60` | `0x08005b60` -> `0x08001fa4` -> `0x08001e54` | Stage clear score tally saves progress. | 0x02001200 (Gunstar global settings) | Traced stage clear score tally save trigger. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `47534800` | `GSH\0` | `0x08001e40`, `0x08001fa4` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `system_sum16` | `sum16_le` | `0x003e` | `[0x0, 0x3e)` | 16-bit sum across 62 bytes of system header. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `magic_gsh` | `0x0000` | 4B | `string` | `0x02001200` | `0x08001fa4` | `0x08001e40` | `["GSH\\0"]` | `CONFIRMED_VERIFIED` | Treasure Gunstar Super Heroes identifier |
| `difficulty` | `0x0004` | 1B | `u8` | `0x02001204` | `0x08001fa4` | `0x08001e40` | `["0x01"]` | `CONFIRMED_VERIFIED` | 0=Easy, 1=Normal, 2=Hard |
| `sound_mode` | `0x0005` | 1B | `u8` | `0x02001205` | `0x08001fa4` | `0x08001e40` | `["0x00"]` | `CONFIRMED_VERIFIED` | 0=Stereo, 1=Mono |
| `red_cleared_stages` | `0x0040` | 2B | `u16le` | `0x02001240` | `0x08001fa4` | `0x08001e40` | `["0x000F"]` | `CONFIRMED_VERIFIED` | Red character stage clear bitmask |
| `red_score` | `0x0044` | 4B | `u32le` | `0x02001244` | `0x08001fa4` | `0x08001e40` | `["0x001D4C00"]` | `CONFIRMED_VERIFIED` | Cumulative high score |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0000` | 4B | Corrupt 'GSH\0' to 'XXXX'. | `False` | System header invalid; reverts to backup block or resets settings. |
