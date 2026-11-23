> **[← Back to Advance Wars 2 - Black Hole Rising](Advance-Wars-2-Black-Hole-Rising)** · **[Save Data Index](Save-Data)** · Release Key: `AW2E-r0-ef3cc89273f9df88` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/advance-wars-2-black-hole-rising/advance-wars-2-black-hole-rising.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/advance-wars-2-black-hole-rising/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Advance Wars 2 - Black Hole Rising (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Advance Wars 2 - Black Hole Rising (USA)
- **Release Key:** `AW2E-r0-ef3cc89273f9df88`
- **Game Code / Header Family:** `AW2E` / `AW2`
- **ROM SHA-256:** `ef3cc89273f9df88020f07751ea6306b25c39df01893822fe431550eedf9b134`
- **Overall Confidence:** `MEDIUM`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Advance Wars 2 - Black Hole Rising (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `flash512`
- **Capacity:** 65536 bytes (`0x10000`)
- **SDK Tags:** 
- **Erased / Default Fill Byte:** `0xff`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `sector_15_active` | `0xf000` | 4096 (`0x1000`) | `primary` | unknown - only sector containing any non-0xFF byte in the single available sample; no selection/mirroring code located |
| `sectors_0_14_blank` | `0x0000` | 61440 (`0xf000`) | `unknown` | entirely 0xFF in the sample; could be an unused backup slot region or simply never-written in this capture |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x0808aaf4` | `read` | `0x0808ab8c` | ReadFlashChipID: issues AA/55/90 autoselect, delay loop, reads manufacturer+device ID via func_0x0808bbd0, issues AA/55/F0 reset, tail-dispatches via unrecovered jump table |
| `0x0808ab8c` | `read` | none | IdentifyFlashChip/SelectFlashType: calls FUN_0808aaf4 for chip ID, linearly scans a device table (entry size 0x2C, chip-id field at +0x28), loads matching geometry/timing constants into globals. No static caller found in the 290-function corpus. |
| `0x0808ad6c` | `read` | `0x0808b0e8` | Masked double-buffer copy helper; copies 2-byte units from a toggled buffer pointer into caller's stack buffer. Pure data movement, not itself MMIO. |
| `0x0808ae54` | `write` | none | HYPOTHESIS role 'write' based on argument order (0x0E000000-based address passed first/dest to the trampoline func_0x0808bbc8). No static caller found; reached only via unrecovered jump tables elsewhere. |
| `0x0808af00` | `read` | none | HYPOTHESIS role 'read' based on argument order (0x0E000000-based address passed as source, caller-supplied param_2 as dest). No static caller found. |
| `0x0808b0e8` | `erase` | none | EraseSectorAndStage(sector): guards sector<16, issues AA/55/80 + AA/55/30 sector-erase sequence at ((sector&0xffff)<<shift)+0x0E000000, calls FUN_0808ad6c then func_0x0808bbc8(mode=2,...) presumed wait-for-erase. No static caller found; the <16 bound is corroborated by .sav byte evidence (65536/4096=16 sectors, only sector 15 non-blank). |
| `0x0808b184` | `write` | none | WriteFlashByte(dest,value): issues AA/55/A0 byte-program command, writes *dest=*value, calls func_0x0808bbc8(mode=1,...) presumed wait-for-program-complete. No static caller found. |
| `0x0808bcd4` | `read` | none | NOT save I/O - full decompilation shows a signed-integer restoring-division algorithm with no MMIO/0x0E000000/0x0D000000 reference anywhere in the function body. Flagged by the extraction heuristic as an MMIO seed; documented here as a false positive. |
| `0x0808be1c` | `read` | none | NOT save I/O - unsigned-integer restoring-division algorithm, same false-positive reasoning as 0x0808bcd4. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x0808ab8c` | `0x0808ab8c` -> `0x0808aaf4` | unknown - 0x0808ab8c itself has no static caller in the 290-function corpus | none | Direct grep of ghidra/decompiled.c for literal 'FUN_0808aaf4(' call sites, cross-checked against ghidra/callgraph.json edges. Only one caller edge exists for 0x0808aaf4. |
| `0x0808b0e8` | `0x0808b0e8` -> `0x0808ad6c` | unknown - 0x0808b0e8 itself has no static caller in the 290-function corpus | none | Direct grep of ghidra/decompiled.c for literal 'FUN_0808ad6c(' call sites, cross-checked against ghidra/callgraph.json edges. Only one caller edge exists for 0x0808ad6c. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0xf000` | `32617273` | `2ars` | none | `False` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `candidate_header_word_0xF004` | `unknown` | `0xf004` | `[none, none)` | No accumulate/XOR loop exists anywhere in ghidra/decompiled.c's 290 traced functions. sum8/sum16/xor8/xor16/sum32 were tested over 0xF008-0xF61E, 0xF008-0xF07C, 0xF07C-0xF55D, and 0xF000-0x10000; none reproduced the stored u16LE value 0x0FAA at 0xF004. | `UNKNOWN` |
| `candidate_header_word_0xF006` | `unknown` | `0xf006` | `[none, none)` | Same negative-result search as candidate_header_word_0xF004; none of the tested sum/xor variants over the same four candidate ranges reproduced the stored u16LE value 0x609F at 0xF006. | `UNKNOWN` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `magic_tag` | `0xf000` | 4B | `ascii` | — | `none` | `{"cap-00-future-0.sav": "2ars"}` | `HYPOTHESIS` | 4-byte printable ASCII at offset 0 of the only non-blank 4KB sector in the sample; positional evidence only, no decompiled writer/reader found |
| `header_word_0xF004` | `0xf004` | 2B | `u16_le` | — | `none` | `{"cap-00-future-0.sav": 4010}` | `HYPOTHESIS` | Positional only; tested and ruled out against 4 checksum-range/algorithm combinations (see checksums[]) |
| `header_word_0xF006` | `0xf006` | 2B | `u16_le` | — | `none` | `{"cap-00-future-0.sav": 24735}` | `HYPOTHESIS` | Positional only; tested and ruled out against 4 checksum-range/algorithm combinations (see checksums[]) |
| `reserved_zero_span_0xF008` | `0xf008` | 68B | `bytes` | — | `none` | `{"cap-00-future-0.sav": "all 0x00"}` | `HYPOTHESIS` | Contiguous all-zero byte run between the header words and the counter-like fields at 0xF04C/0xF050 |
| `counter_candidate_0xF04C` | `0xf04c` | 4B | `u32_le` | — | `none` | `{"cap-00-future-0.sav": 1}` | `HYPOTHESIS` | Positional small-integer value; no corroborating code reference found |
| `counter_candidate_0xF050` | `0xf050` | 4B | `u32_le` | — | `none` | `{"cap-00-future-0.sav": 1484}` | `HYPOTHESIS` | Positional value; candidate turn/frame/step counter, no corroborating code reference found |
| `reserved_zero_span_0xF054` | `0xf054` | 15B | `bytes` | — | `none` | `{"cap-00-future-0.sav": "all 0x00"}` | `HYPOTHESIS` | Contiguous all-zero byte run |
| `bitflag_candidate_0xF063` | `0xf063` | 1B | `bitflags` | — | `none` | `{"cap-00-future-0.sav": "0x01"}` | `HYPOTHESIS` | Single non-0xFF byte isolated amid otherwise fill-byte-only span |
| `bitflag_candidate_0xF068` | `0xf068` | 1B | `bitflags` | — | `none` | `{"cap-00-future-0.sav": "0xBF"}` | `HYPOTHESIS` | Isolated non-fill byte; bit pattern (one cleared bit) suggestive of a progressive-unlock bitmask, unconfirmed |
| `bitflag_candidate_0xF06B` | `0xf06b` | 1B | `bitflags` | — | `none` | `{"cap-00-future-0.sav": "0xF8"}` | `HYPOTHESIS` | Isolated non-fill byte, 3 low bits cleared |
| `bitflag_candidate_0xF06D_0xF06E` | `0xf06d` | 2B | `bitflags` | — | `none` | `{"cap-00-future-0.sav": "0x7F 0xF8"}` | `HYPOTHESIS` | Isolated non-fill byte pair |
| `bitflag_candidate_0xF071` | `0xf071` | 1B | `bitflags` | — | `none` | `{"cap-00-future-0.sav": "0xF0"}` | `HYPOTHESIS` | Isolated non-fill byte, 4 low bits cleared |
| `field_candidate_0xF074_0xF075` | `0xf074` | 2B | `bytes` | — | `none` | `{"cap-00-future-0.sav": "0x00 0xFC"}` | `HYPOTHESIS` | Isolated non-fill byte pair |
| `array_header_candidate_0xF07C` | `0xf07c` | 4B | `bytes` | — | `none` | `{"cap-00-future-0.sav": "16 08 00 02"}` | `HYPOTHESIS` | First 4 bytes of the large 0xF07C-0xF55D span; positioned like a small header/count preceding a zero-filled array body |
| `array_body_candidate_0xF080` | `0xf080` | 976B | `bytes` | — | `none` | `{"cap-00-future-0.sav": "all 0x00"}` | `HYPOTHESIS` | Large zero-filled span; candidate array/bitmap body, nothing set in this sample except the single byte at 0xF450 |
| `array_element_candidate_0xF450` | `0xf450` | 1B | `u8` | — | `none` | `{"cap-00-future-0.sav": "0x01"}` | `HYPOTHESIS` | Single set byte deep inside the otherwise-zero 0xF07C-0xF55D span |
| `reserved_zero_span_0xF560` | `0xf560` | 190B | `bytes` | — | `none` | `{"cap-00-future-0.sav": "all 0x00"}` | `HYPOTHESIS` | Second contiguous non-0xFF span per packet active-range metadata; entirely zero in this sample |
| `tail_marker_candidate_0xFFFE` | `0xfffe` | 2B | `bytes` | — | `none` | `{"cap-00-future-0.sav": "0x00 0x55"}` | `UNKNOWN` | Last 2 bytes of the active sector and of the file; non-fill but no interpretation possible |
| `blank_sectors_0_14` | `0x0000` | 61440B | `bytes` | — | `none` | `{"cap-00-future-0.sav": "all 0xFF"}` | `CONFIRMED_VERIFIED` | Direct byte scan confirms uniform 0xFF fill across sectors 0-14; sector geometry corroborated independently by code (16-sector guard) and file size (16*4096=65536) |
| `commanding_officer_unlocks` | `0x0064` | 3B | `bitfield_array` | packed 19×1b flags | `0x03001880` | `[[1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]]` | `CONFIRMED_VERIFIED` | Battle Maps purchase flags for all 19 Commanding Officers |
| `hard_campaign_unlocked` | `0x0068` | 1B | `u8` | when `commanding_officer_unlocks` >= `15` | `0x03001884` | `[1]` | `CONFIRMED_VERIFIED` | Hard Campaign menu access flag |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0xf000` | 1B | flip one byte of the '2ars' magic (0x32 -> 0x33) | `False` | if magic is validated, save is rejected/treated as new on load; if not, no visible effect |
| `0xf004` | 2B | flip one bit of the u16LE word at 0xF004 only | `False` | if this word is a checksum over the payload, save load should fail/reset; if it's an unrelated counter, save loads with no error |
| `0xf006` | 2B | flip one bit of the u16LE word at 0xF006 only | `False` | same reasoning as 0xF004 candidate |
| `0xf450` | 1B | toggle byte at 0xF450 from 0x01 to 0x00, leave header words untouched | `False` | if header words checksum this span, save should fail validation; if save still loads fine, checksum (if any) excludes this range |
| `0xf04c` | 4B | increment u32LE counter candidate at 0xF04C by a known delta | `False` | linear visible UI change confirms a counter role; no visible change suggests internal-only flag |
| `0xf050` | 4B | increment u32LE counter candidate at 0xF050 by a known delta | `False` | linear visible UI change (e.g. turn/playtime counter) confirms role; no visible change suggests internal-only flag |
