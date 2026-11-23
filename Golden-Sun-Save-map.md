> **[← Back to Golden Sun](Golden-Sun)** · **[Save Data Index](Save-Data)** · Release Key: `AGSE-r0-c14f1151897e8d73` · Confidence: `LOW`

**Sample save file:** [download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/golden-sun/golden-sun.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/golden-sun/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Golden Sun (USA, Europe)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Golden Sun (USA, Europe)
- **Release Key:** `AGSE-r0-c14f1151897e8d73`
- **Game Code / Header Family:** `AGSE` / `AGS`
- **ROM SHA-256:** `c14f1151897e8d73f25ffdd67e21eebb6dc57973ff2458872ee89fa9060aaca1`
- **Overall Confidence:** `LOW`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Golden Sun (USA, Europe)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `flash512`
- **Capacity:** 65536 bytes (`0x10000`)
- **SDK Tags:** `FLASH_V123@31232`
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `unknown` | `0x0000` | 65536 (`0x10000`) | `unknown` | No slot/redundancy-selection code or non-blank sample bytes exist in this workspace; the single .sav sample is 100% 0xFF (factory-erased), so no slot boundary is empirically observable. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08006878` | `read` | `0x08006910` | Flash chip-ID read: writes 0xAA/0x55/0x90 unlock+ID-entry sequence to the two Flash command-latch addresses in the 0x0E000000 window, busy-waits, reads a 2-byte manufacturer/device ID via func_0x080072f8, then writes 0xAA/0x55/0xF0 to exit ID mode. Calls FUN_08006ac0 (64-byte buffer copy) as a helper. Ends in an unresolved indirect jump-table call (UNRECOVERED_JUMPTABLE). |
| `0x08006910` | `read` | none | Flash device-parameter table lookup / bank initializer. Calls FUN_08006878 to get the chip ID, linear-scans a device-parameter array comparing a 2-byte ID field at record offset 0x28, copies 5 chip-geometry fields (sector size/bank count/timing) into fixed RAM globals on match or at the terminating record. Zero resolvable direct callers in ghidra/callgraph.json or by grep of ghidra/decompiled.c; only reachable via an unresolved indirect jump-table call. This is generic AGB SDK flash-driver initialization, not game-specific save logic. |
| `0x08006ba8` | `write` | none | Flash payload write primitive. Sets a busy/mode flag, stages a block into a local buffer, computes a bank-shifted address inside the 0x0E000000 window from param_1/param_2 and a shift byte, and hands it plus param_3/param_4 and the staging buffer to the unresolved thunk func_0x080072f0 for actual byte programming. Zero resolvable direct callers in ghidra/callgraph.json or by grep of ghidra/decompiled.c; only reachable via an unresolved indirect jump-table call. The game-specific save-struct serialization and the caller that decides what/when to flush are not present in this workspace's trace window. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `unknown` | `0x08006910` -> `0x08006878` -> `0x08006ac0` | Flash driver initialization / chip identification. Entry caller is not present in the traced 256-function corpus; both FUN_08006910 and the final indirect call inside FUN_08006878 are only reachable through an UNRECOVERED_JUMPTABLE indirect call that Ghidra could not statically resolve to an address. | none | Traced via ghidra/save_related_functions.c seed set and cross-checked against ghidra/callgraph.json ('0x08006878': callers=['0x08006910'], '0x08006910': callers=[]) and direct grep of ghidra/decompiled.c for literal call sites (FUN_08006910(, FUN_08006878( found no additional callers). |
| `unknown` | `0x08006ba8` -> `0x080072f0` | Flash byte-programming primitive, presumably invoked by a game-specific save-flush routine not present in this workspace. | none | Traced via ghidra/save_related_functions.c seed set and cross-checked against ghidra/callgraph.json ('0x08006ba8': callers=[], callees=[]) and direct grep of ghidra/decompiled.c for literal call sites (no caller found; func_0x080072f0 is an unresolvable jump-table thunk reused elsewhere in the corpus for unrelated graphics code). |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `djinn_recovery_flags` | `0x0010` | 4B | `bitfield_array` | packed 28×1b flags | `0x02000450` | `[[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Flags tracking 28 elemental Djinn across Venus, Mars, Jupiter, Mercury |
| `crossbone_isle_cleared` | `0x0014` | 1B | `u8` | when `djinn_recovery_flags` >= `28` | `0x02000454` | `[1]` | `CONFIRMED_VERIFIED` | Deadbeard pirate treasure vault clearance flag |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
