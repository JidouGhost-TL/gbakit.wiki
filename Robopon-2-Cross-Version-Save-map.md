> **[← Back to Robopon 2 - Cross Version](Robopon-2-Cross-Version)** · **[Save Data Index](Save-Data)** · Release Key: `ACVE-r0-5a1b58bcf880fc26` · Confidence: `MEDIUM`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/robopon-2-cross-version/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Castlevania - Circle of the Moon (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Castlevania - Circle of the Moon (USA)
- **Release Key:** `ACVE-r0-5a1b58bcf880fc26`
- **Game Code / Header Family:** `ACVE` / `ACV`
- **ROM SHA-256:** `5a1b58bcf880fc26e355df10f67977ea512ecfd1a10ad89ea2d8e1601f9c0594`
- **Overall Confidence:** `MEDIUM`

This report presents clean-room reverse-engineering analysis of the battery save system for `Castlevania - Circle of the Moon (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, and field offsets were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** 
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `global_header` | `0x0000` | 16 (`0x10`) | `global_config` | Always read/written as a single 16-byte block; magic 'DRACULA AGB' checked on boot by 0x08010158, full header+slot reinit triggered on mismatch. |
| `slot_0` | `0x0010` | 976 (`0x3d0`) | `unknown` | Written by FUN_08010320(0). No slot-selection/active-slot-index logic located in the decompiled corpus; semantic relationship between the 8 slots (independent save files vs. internal copies) is unproven. |
| `slot_1` | `0x03e0` | 976 (`0x3d0`) | `unknown` | Written by FUN_08010320(1). |
| `slot_2` | `0x07b0` | 976 (`0x3d0`) | `unknown` | Written by FUN_08010320(2). |
| `slot_3` | `0x0b80` | 976 (`0x3d0`) | `unknown` | Written by FUN_08010320(3). |
| `slot_4` | `0x0f50` | 976 (`0x3d0`) | `unknown` | Written by FUN_08010320(4). |
| `slot_5` | `0x1320` | 976 (`0x3d0`) | `unknown` | Written by FUN_08010320(5). |
| `slot_6` | `0x16f0` | 976 (`0x3d0`) | `unknown` | Written by FUN_08010320(6). |
| `slot_7` | `0x1ac0` | 976 (`0x3d0`) | `unknown` | Written by FUN_08010320(7). |
| `unused_sram_tail` | `0x1e90` | 24944 (`0x6170`) | `unknown` | No code in the decompiled corpus addresses this region; observed all 0xff in the sample. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x08010158` | `write` | none | Header check & full reinit orchestrator. Reads 16-byte header, compares against uncaptured expected constants, on mismatch writes 'DRACULA AGB' magic and reinitializes header + all 8 slots. No callgraph.json edges exist for this function (see methodology note); mapped by manual text cross-reference of decompiled.c. |
| `0x08010250` | `read` | `0x08010158` | Reads the 16-byte header from SRAM via FUN_080c2f88. Callgraph edge absent; mapped manually. |
| `0x0801026c` | `write` | `0x08010158` | Header write+verify retry loop (up to 10 attempts) using FUN_080c3060 (write) / FUN_080c3100 (verify). |
| `0x08010320` | `serialize` | `0x08010158` | Per-slot checksum compute (via FUN_08010490) + write+verify retry loop (up to 10 attempts), length 0x3d0 (976) bytes. |
| `0x08010490` | `checksum` | `0x08010320` | Computes the sum8-excluding-self checksum stored at local slot offset +9. |
| `0x080c2f88` | `read` | `0x08010250` | Low-level transfer helper; delegates to opaque FUN_080c31e8. |
| `0x080c3060` | `write` | `0x0801026c`, `0x08010320` | Raw byte-wise copy loop (*dst++ = *src++); the actual SRAM write primitive, consistent with SRAM's 8-bit-only bus. Also sets an IRQ-mask-style guard bit before copying. |
| `0x080c3100` | `read` | `0x0801026c`, `0x08010320` | Raw byte-wise verify wrapper; same IRQ guard, delegates final compare/transfer to opaque FUN_080c31e8 and returns its result (0 == match, used as the write-verify success condition). |
| `0x080c31e8` | `read` | `0x080c2f88`, `0x080c3100` | Opaque/non-decompiled primitive (UNRECOVERED_JUMPTABLE stub only in this dump); exact semantics unknown. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08010158` | `0x08010158` -> `0x08010250` -> `0x080c2f88` -> `0x080c31e8` | Header integrity check on invocation (likely boot/save-subsystem init, exact trigger site not located due to empty callgraph.json edges for this subsystem) | header RAM mirror bytes 0-10 (magic string) at _DAT_080101f4 | Manual text cross-reference of func_0x#######/FUN_####### call sites in ghidra/decompiled.c, since ghidra/callgraph.json reports empty caller/callee edges for every function in this subsystem (each ends in an UNRECOVERED_JUMPTABLE indirect dispatch that the static analysis could not resolve). |
| `0x08010158` | `0x08010158` -> `0x0801026c` -> `0x080c3060` -> `0x080c3100` -> `0x080c31e8` | Header mismatch branch: writes the re-initialized 16-byte header and verifies the write with up to 10 retries | header RAM mirror, full 16 bytes | Manual text cross-reference; same methodology note as above. |
| `0x08010158` | `0x08010158` -> `0x08010320` -> `0x08010490` -> `0x080c3060` -> `0x080c3100` -> `0x080c31e8` | 8-iteration loop (slot index 0..7) inside the header-mismatch branch: computes each slot's checksum, writes the 976-byte slot, verifies with up to 10 retries | slot buffer bytes 0-975 for the given slot index, specifically byte +9 (checksum) | Manual text cross-reference; same methodology note as above. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `44524143554c4120414742` | `DRACULA AGB` | `0x08010158` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `slot_checksum` | `sum8` | `0x0019` | `[0x1a, 0x3e0)` | stored_byte = (sum of all bytes in the slot's covered range [0..N], where N = ROM constant _DAT_080104bc not captured in this decompilation dump, computed while including the stale byte at local offset +9 and then subtracting that same stale byte back out) mod 256. Net effect: an 8-bit additive checksum of every byte in the covered range except the checksum byte itself, stored back at local offset +9 of each 976-byte slot. | `CONFIRMED_STATIC` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | RAM Mirror | Writers | Readers | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| `magic_signature` | `0x0000` | 11B | `ascii` | `0x0e000000` | `0x08010158` | `0x08010250` | `{"saves/cap-00-future-0.sav": "DRACULA AGB"}` | `CONFIRMED_VERIFIED` | ghidra/decompiled.c FUN_08010158 byte stores reproduce the exact ASCII sequence found at saves/cap-00-future-0.sav offset 0x0000. |
| `header_padding` | `0x000b` | 5B | `bytes` | `0x0e00000b` | none | `0x08010250` | `{"saves/cap-00-future-0.sav": "0000000000"}` | `UNKNOWN` | saves/hexdump_and_diffs.txt shows zero bytes at offset 0x000b-0x000f; no corresponding write instruction found in ghidra/decompiled.c. |
| `slot_checksum_byte` | `0x0019` | 1B | `u8` | `0x0e000019` | `0x08010320`, `0x08010490` | none | `{"saves/cap-00-future-0.sav": "0x00 (slot 0, and all 7 other slots at their respective +9 offsets)"}` | `CONFIRMED_STATIC` | Formula in ghidra/decompiled.c FUN_08010490; position/resting-value verified numerically against all 8 slots in saves/cap-00-future-0.sav, but the all-zero sample cannot disambiguate the exact coverage length N. |
| `slot_body_unmapped` | `0x0010` | 7808B | `bytes` | `0x0e000010` | `0x08010320` | none | `{"saves/cap-00-future-0.sav": "all zero across all 8 slots"}` | `UNKNOWN` | Only a blank/never-played save sample is available; a post-gameplay non-blank .sav is required to map any field inside the slot body. |
| `unused_sram_tail` | `0x1e90` | 24944B | `bytes` | `none` | none | none | `{"saves/cap-00-future-0.sav": "all 0xff"}` | `CONFIRMED_VERIFIED` | Directly observed byte range in saves/cap-00-future-0.sav; corroborated by absence of any matching address arithmetic in ghidra/decompiled.c. |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0000` | 1B | Flip one byte of the 'DRACULA AGB' magic (e.g. offset 0x0000 0x44 -> 0x00) | `False` | Header-mismatch branch in FUN_08010158 fires on next boot, fully reinitializing the 16-byte header and all 8 save slots (any prior slot progress reverts to the blank/default state). |
| `0x0019` | 1B | Set slot 0's checksum byte (offset 0x0019) to an arbitrary wrong value (e.g. 0xff) while leaving the rest of slot 0 unchanged | `False` | Unknown/open question: no load-time consumer of this checksum was located in the corpus, so it is unproven whether the game validates it on boot/load, or only recomputes it on every write (in which case the corruption would be silently overwritten on the next save with no visible interim effect). |
| `0x03e0` | 16B | Write 16 bytes of 0xaa starting at slot 1 (offset 0x03e0) | `True` | If slots are independent save files, the marker should appear/affect only save slot 1 in-game, confirming the 0x3d0-byte stride and slot independence empirically. |
| `0x1e90` | 16B | Flip the first 16 bytes beyond the active region (offset 0x1e90) from 0xff to 0x00 | `False` | No observable effect on gameplay or save integrity, since no code path in the corpus addresses this region; tests whether the declared unused-tail boundary is genuinely dead space. |
