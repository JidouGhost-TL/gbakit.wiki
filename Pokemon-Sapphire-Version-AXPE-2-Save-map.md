> **[← Back to Pokemon - Sapphire Version](Pokemon-Sapphire-Version-AXPE-2)** · **[Save Data Index](Save-Data)** · Release Key: `AXPE-r0-c36c1b899503e882` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pokemon-sapphire-version-axpe-2/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Pokemon - Sapphire Version (USA, Europe)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Pokemon - Sapphire Version (USA, Europe)
- **Release Key:** `AXPE-r0-c36c1b899503e882`
- **Game Code / Header Family:** `AXPE` / `AXP`
- **ROM SHA-256:** `c36c1b899503e8823ee7eb607eea583adcef7ea92ff804838b193c227f2c6657`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Pokemon - Sapphire Version (USA, Europe)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `flash1m`
- **Capacity:** 131072 bytes (`0x20000`)
- **SDK Tags:** `FLASH1M_V102`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `slot_primary` | `0x0000` | 57344 (`0xe000`) | `primary` | 14 sectors (4KB each). Active bank determined by higher save counter (u32le@0xFFC). |
| `slot_backup` | `0xe000` | 57344 (`0xe000`) | `backup` | 14 sectors (4KB each). Alternately updated on successive saves. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x080ba8fc` | `checksum` | `0x080ba834` | Computes 16-bit folded sum over sector payload. |
| `0x080ba620` | `deserialize` | `0x0803fb20` | Scans sectors, checks magic 0x08012025, validates checksums, picks slot with highest counter. |
| `0x080ba834` | `serialize` | `0x0803fc80` | Writes 14 sectors with updated counter and checksums, programs via Flash 1M driver. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x0803fc80` | `0x0803fc80` -> `0x080ba834` -> `0x080ba8fc` | Start menu SAVE command execution. | 0x03004ac0 (gSaveBlock2), 0x02024ea4 (gSaveBlock1) | Disassembled save state machine in ROM. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0ff8` | `25200108` | ` %..` | `0x080ba620`, `0x080ba834` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `gen3_sum32_fold16` | `sum32_fold16` | `0x0ff6` | `[0x0, 0xff4)` | Sum 32-bit words across sector payload, then fold: ((sum >> 16) + (sum & 0xFFFF)) & 0xFFFF. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `player_name` | `0x0000` | 7B | `string` | `0x03004ac0` | `0x080ba834` | `0x080ba620` | `["SAPPH  "]` | `CONFIRMED_VERIFIED` | Trainer name string |
| `sector_magic` | `0x0ff8` | 4B | `u32le` | `0x02030004` | `0x080ba834` | `0x080ba620` | `["0x08012025"]` | `CONFIRMED_VERIFIED` | Canonical Gen 3 magic 0x08012025 |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0ff8` | 4B | Corrupt magic 0x08012025. | `False` | Sector rejected; falls back to backup bank. |
