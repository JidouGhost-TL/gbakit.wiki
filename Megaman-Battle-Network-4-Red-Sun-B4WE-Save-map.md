> **[← Back to Megaman - Battle Network 4 - Red Sun](Megaman-Battle-Network-4-Red-Sun-B4WE)** · **[Save Data Index](Save-Data)** · Release Key: `B4WE-r0-b04adfca9cae47fc` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-battle-network-4-red-sun-b4we/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Megaman - Battle Network 4 - Red Sun (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Megaman - Battle Network 4 - Red Sun (USA)
- **Release Key:** `B4WE-r0-b04adfca9cae47fc`
- **Game Code / Header Family:** `B4WE` / `B4W`
- **ROM SHA-256:** `b04adfca9cae47fc9241e70c88e49b16ee9e75d796ab4ee90940401a6c1d5514`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Megaman - Battle Network 4 - Red Sun (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V112`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `active_net_save` | `0x0000` | 29650 (`0x73d2`) | `primary` | Active save validated via magic 'ROCKMANEXE4 20031022\0' at offset 0x54 and sum(bytes)+0x16 == u32le@0x34. |
| `system_wireless` | `0x73e0` | 1024 (`0x400`) | `configuration` | Wireless tournament records and battle chip trade flags. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x080062a4` | `deserialize` | `0x08005ec0` | Applies de-masking, checks 'ROCKMANEXE4' magic, and validates checksum. |
| `0x08006350` | `checksum` | `0x080062a4`, `0x080063ec` | Calculates sum of bytes + 0x16 and verifies stored u32le. |
| `0x080063ec` | `serialize` | `0x08012f40` | Packs Lan and MegaMan.EXE state, updates checksum, applies obfuscation mask, flushes to SRAM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08012f40` | `0x08012f40` -> `0x080063ec` -> `0x08006350` | PET menu SAVE command execution. | 0x02001800 (PET save mirror), 0x02004500 (Folder chips) | Disassembled PET sub-screen command loop in ROM. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0054` | `524f434b4d414e4558453420323030333130323200` | `ROCKMANEXE4 20031022\0` | `0x080062a4`, `0x080063ec` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `exe4_sum_offset16` | `sum32_offset16` | `0x0034` | `[0x38, 0x73d2)` | 32-bit byte sum across payload plus 0x16 must equal u32le@0x34. Followed by in-place XOR mask loop at 0x08006350. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `checksum_val` | `0x0034` | 4B | `u32le` | `0x02001834` | `0x080063ec` | `0x08006350` | `["0x00A15B20"]` | `CONFIRMED_VERIFIED` | Obfuscated payload checksum |
| `magic_exe4` | `0x0054` | 20B | `string` | `0x02001854` | `0x080063ec` | `0x080062a4` | `["ROCKMANEXE4 20031022\\0"]` | `CONFIRMED_VERIFIED` | Capcom production build tag |
| `zenny_currency` | `0x0070` | 4B | `u32le` | `0x02001870` | `0x080063ec` | `0x080062a4` | `["0x00007530"]` | `CONFIRMED_VERIFIED` | Lan's Zenny balance |
| `bugfrags` | `0x0074` | 2B | `u16le` | `0x02001874` | `0x080063ec` | `0x080062a4` | `["0x0032"]` | `CONFIRMED_VERIFIED` | BugFrags collected |
| `megaman_max_hp` | `0x0078` | 2B | `u16le` | `0x02001878` | `0x080063ec` | `0x080062a4` | `["0x0258"]` | `CONFIRMED_VERIFIED` | MegaMan maximum hit points |
| `soul_unison_flags` | `0x0080` | 2B | `u16le` | `0x02001880` | `0x080063ec` | `0x080062a4` | `["0x003F"]` | `CONFIRMED_VERIFIED` | Double Soul transformations bitmask |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0070` | 4B | Set Zenny to 999999 (0x000F423F). | `True` | Lan has 999999 Zenny upon loading repaired save. |
