> **[← Back to Zoids - Legacy](Zoids-Legacy)** · **[Save Data Index](Save-Data)** · Release Key: `AZ2E-r0-0379d0e57d77783e` · Confidence: `HIGH`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/zoids-legacy/zoids-legacy.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/zoids-legacy/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Zoids - Legacy (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Zoids - Legacy (USA)
- **Release Key:** `AZ2E-r0-0379d0e57d77783e`
- **Game Code / Header Family:** `AZ2E` / `AZ2`
- **ROM SHA-256:** `0379d0e57d77783ed1d18f28c78b9dd1a964e842aac023e6803377f2e86ddc7d`
- **Overall Confidence:** `HIGH`

This report presents clean-room reverse-engineering analysis of the battery save system for `Zoids - Legacy (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_F_V103@7997852`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `global_header` | `0x0000` | 4 (`0x4`) | `global_config` | Validated by 4-byte ASCII magic 'ZOID' at offset 0x00. |
| `slot_0` | `0x0004` | 6540 (`0x198c`) | `primary` | Slot 0 save partition (r1=0 in FUN_08094124). |
| `slot_1` | `0x1990` | 6540 (`0x198c`) | `primary` | Slot 1 save partition (r1=1 in FUN_08094138). |
| `slot_2` | `0x331c` | 6540 (`0x198c`) | `primary` | Slot 2 save partition (r1=2 in FUN_0809414c). |
| `slot_3` | `0x4ca8` | 6540 (`0x198c`) | `primary` | Slot 3 save partition (r1=3 in FUN_08094160). |
| `slot_4` | `0x6634` | 6540 (`0x198c`) | `primary` | Slot 4 save partition (r1=4 in FUN_08094174). |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08093ec8` | `serialize` | `0x08094124`, `0x08094138`, `0x0809414c`, `0x08094160`, `0x08094174` | SRAM partition transfer coordinator: calculates slot offset as 4 + sum(slot_sizes + 12), writes magic 'ZOID' and invokes byte copy 0x080ecce4. |
| `0x080ecce4` | `write` | `0x08093ee8` | Low-level SRAM raw memory transfer primitive. |
| `0x08094124` | `serialize` | `0x0809c1d4` | Slot 0 read/write entry point. |
| `0x08094138` | `serialize` | `0x0809c1d4` | Slot 1 read/write entry point. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x0809c1d4` | `0x0809c1d4` -> `0x08094124` -> `0x08093ec8` -> `0x080ecce4` | Base camp / hangar save option. | Zoid inventory, weapon loadouts, pilot stats, storyline flags | Traced callgraph from 0x0809c1d4 down through slot callers. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `5a4f4944` | `ZOID` | `0x08093ee2` | `True` | `False` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_header_checksum` | `sum16_le` | `0x0008` | `[0x10, 0x198c)` | 16-bit sum across slot payload stored in 12-byte slot header. | `CONFIRMED_STATIC` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `global_magic` | `0x0000` | 4B | `ascii` | `none` | `0x08093ee8` | `0x08093ee2` | `{"sample": "ZOID"}` | `CONFIRMED_STATIC` | ROM literal at 0x087a0a4c read by FUN_08093ec8. |
| `slot_0_payload` | `0x0004` | 6540B | `bytes` | `none` | `0x08093ec8` | `0x08093ec8` | `{"sample": "Zoid roster and hangar parts"}` | `CONFIRMED_STATIC` | Slot 0 bounds in SRAM. |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0000` | 4B | Corrupt 'ZOID' to 'XXXX'. | `False` | 0x08093ee2 magic check fails; SRAM uninitialized message displayed. |
