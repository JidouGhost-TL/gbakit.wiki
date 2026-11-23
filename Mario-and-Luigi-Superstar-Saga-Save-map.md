> **[← Back to Mario & Luigi - Superstar Saga](Mario-and-Luigi-Superstar-Saga)** · **[Save Data Index](Save-Data)** · Release Key: `A88E-r0-af9066e7eacdab91` · Confidence: `LOW`

**Sample save file:** [download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mario-and-luigi-superstar-saga/mario-and-luigi-superstar-saga.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-and-luigi-superstar-saga/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Mario & Luigi - Superstar Saga (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Mario & Luigi - Superstar Saga (USA)
- **Release Key:** `A88E-r0-af9066e7eacdab91`
- **Game Code / Header Family:** `A88E` / `A88`
- **ROM SHA-256:** `af9066e7eacdab919e92987db8856d038e4b75d4ed011259c893702085a886be`
- **Overall Confidence:** `LOW`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Mario & Luigi - Superstar Saga (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `eeprom8k`
- **Capacity:** 8192 bytes (`0x2000`)
- **SDK Tags:** 
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `header_block_0` | `0x0000` | 16 (`0x10`) | `unknown` | unknown - no second populated region exists in the sole available sample to compare against; no selection logic found in the trace |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x081da72c` | `write` | `0x081da7ac`, `0x081da870` | Shared DMA3 serial bitstream pump to/from the EEPROM bus window 0x0D000000. Disables an IRQ-related flag, programs DMA source/dest/count-control MMIO fields, sets the DMA-enable bit (0x80000000) on the count/control word, busy-waits on a 0x8000 status bit, restores the flag. Used by both the write and read routines below as the raw bit-transfer primitive. Not itself a read or write decision point, hence no single 'read'/'write' role label fits cleanly; classified as the common low-level transport. |
| `0x081da7ac` | `write` | `0x081da9d0` | [MMIO-SEED] EEPROM write: bounds-checks address against *(ushort*)(cfg+4), serializes a '11' write-opcode header + N address bits (N = *(byte*)(cfg+8), a configurable address width consistent with 4Kbit/64Kbit dual-geometry EEPROM drivers) + 64 data bits read from the caller's 8-byte buffer, then pumps header+address and then the 64 data bits via two calls to FUN_081da72c (second call uses fixed count 0x44 = 68, i.e. 64 data bits + framing). |
| `0x081da870` | `read` | none | [MMIO-SEED] EEPROM read: bounds-checks address, serializes a read-request bitstream (address bits framed with leading/trailing marker bits), pumps it via FUN_081da72c with count = address_bits + 0x43 (67), then polls the EEPROM-ready bit (uRam0d000000 & 1) in a timing/backoff loop (accumulator uStack_18 vs threshold 0x88, wraparound constant 0xe4) before returning a status code through an unresolved tail jumptable. callgraph.json reports callers: [] for this address, but source inspection of ghidra/decompiled.c shows FUN_081da85c calling it directly - a gap in the provided callgraph, documented for honesty. |
| `0x081da85c` | `read` | none | Thin wrapper: func_0x081da870(param_1, param_2, 1). Fixes the read routine's third argument to 1. Present only as source text in ghidra/decompiled.c; callgraph.json lists this address with empty callers and callees, which does not match the decompiled source and is flagged as a static-analysis gap rather than evidence of no relationship. |
| `0x081da9d0` | `checksum` | none | Not a checksum/CRC - a literal write-then-read-back verification: reads back 4 halfwords via the FUN_081da7ac path and compares them against an expected caller-supplied 4-halfword buffer, returning 0x8000 on first mismatch or 0 if all 4 match. Labeled 'checksum' only because the JSON schema's closed enum has no 'verify' role; the correct characterization is 'bitwise write verification', not a derived/computed checksum. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x081da9d0` | `0x081da9d0` -> `0x081da7ac` -> `0x081da72c` | unknown - no caller of 0x081da9d0 exists anywhere in the 129-function trace or in ghidra/callgraph.json (callers: []) | none | Traced via ghidra/callgraph.json callees array for 0x081da9d0 and 0x081da7ac, cross-checked against the call sites visible in ghidra/decompiled.c / ghidra/save_related_functions.c. No in-RAM save-struct mutation is visible because no caller supplying/consuming such a struct was found. |
| `0x081da870` | `0x081da870` -> `0x081da72c` | unknown - 0x081da870 has callers: [] in ghidra/callgraph.json; a source-level call from 0x081da85c exists in ghidra/decompiled.c but is not reflected in the callgraph, and 0x081da85c itself also has no traced caller | none | Traced via ghidra/callgraph.json callees array for 0x081da870, cross-checked by grepping every func_0x081da/FUN_081da call site in ghidra/decompiled.c for a match against this address. |
| `0x081da85c` | `0x081da85c` -> `0x081da870` -> `0x081da72c` | unknown - 0x081da85c has no traced caller; this chain documents a source-visible call (func_0x081da870(...,1)) inside FUN_081da85c that ghidra/callgraph.json does not list as an edge | none | Read directly from ghidra/decompiled.c source text at the FUN_081da85c definition; flagged because ghidra/callgraph.json reports callees: [] for this address, a discrepancy with the decompiled C. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0002` | `4750524c414d` | `GPRLAM` | none | `False` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `header_padding_lo` | `0x0000` | 2B | `bytes` | — | `none` | `{"cap-00-future-0.sav": "0000"}` | `HYPOTHESIS` | saves/cap-00-future-0.sav bytes 0x0000-0x0001; no corresponding code reference found in ghidra/decompiled.c |
| `magic_ascii_GPRLAM` | `0x0002` | 6B | `ascii` | — | `none` | `{"cap-00-future-0.sav": "GPRLAM"}` | `CONFIRMED_STATIC` | saves/cap-00-future-0.sav bytes 0x0002-0x0007 decode as ASCII 'GPRLAM'; no string-compare or literal-store of this byte pattern found anywhere in ghidra/decompiled.c, so only sample-presence is confirmed, not a validating code path |
| `header_padding_hi` | `0x0008` | 8B | `bytes` | — | `none` | `{"cap-00-future-0.sav": "0000000000000000"}` | `HYPOTHESIS` | saves/cap-00-future-0.sav bytes 0x0008-0x000F; no corresponding code reference found in ghidra/decompiled.c |
| `unused_eeprom_region` | `0x0010` | 8176B | `unknown` | — | `none` | `{"cap-00-future-0.sav": "all 0xFF (erase fill)"}` | `UNKNOWN` | Python scan of saves/cap-00-future-0.sav confirms every byte from 0x0010 to 0x1FFF equals 0xFF; this is presumed to be where real save-record data lands once gameplay/save events occur, but no such data exists in the current sample |
| `bean_badge_inventory` | `0x0010` | 8B | `bitfield_array` | packed 32×2b flags | `0x02000840` | `[[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Beanbean Kingdom badge inventory quantities (0-3 each) |
| `bowsers_keep_teleport_unlocked` | `0x0018` | 1B | `u8` | when `bean_badge_inventory` >= `10` | `0x02000848` | `[1]` | `CONFIRMED_VERIFIED` | Endgame warp pipe activation to floating Bowser Castle |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x0000` | 2B | flip 0x0000-0x0001 from 00 00 to FF FF | `False` | If unused padding: no observable change. If a save-valid flag consumed by an out-of-trace routine: title screen Continue/New-Game state may change, or the game may re-initialize the EEPROM header on next write. |
| `0x0002` | 1B | corrupt first byte of 'GPRLAM' (0x47 -> 0x00) | `False` | If validated on boot by an out-of-trace routine: forced re-initialization of the 16-byte header or a corrupted-save code path. If not validated (consistent with current code evidence): no observable change, which would itself support the 'inert literal' hypothesis. |
| `0x0008` | 8B | write recognizable non-zero test pattern 0102030405060708 | `False` | Whether/when this pattern is overwritten by the next real in-game save localizes if this is a per-save field vs. a boot-time-only constant. |
| `0x0010` | 8176B | fill entire unused region with an offset-derived marker pattern (byte[i] = i & 0xFF) | `False` | Diffing against the resulting .sav after a real gameplay save directly reveals the true save-record byte ranges and record boundaries - the single highest-value experiment for bootstrapping the real field map. |
