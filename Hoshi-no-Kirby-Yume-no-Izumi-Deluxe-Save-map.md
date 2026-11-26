> **[← Back to Hoshi no Kirby - Yume no Izumi Deluxe](Hoshi-no-Kirby-Yume-no-Izumi-Deluxe)** · **[Save Data Index](Save-Data)** · Release Key: `A7KJ-r0-4d306911d2d7bad5` · Confidence: `LOW`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/hoshi-no-kirby-yume-no-izumi-deluxe/hoshi-no-kirby-yume-no-izumi-deluxe.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hoshi-no-kirby-yume-no-izumi-deluxe/save-format.json) (`gbakit-save-research/1`).

# Save Format Report — Hoshi no Kirby: Yume no Izumi Deluxe (Japan)

Release key: `A7KJ-r0-4d306911d2d7bad5` | Game code: `A7KJ` | Header family: `A7K`
ROM SHA-256: `4d306911d2d7bad548aaffe13b1d30670a3fd97f9f9d760c247cd2ae3c431c36`

## 1. Executive Summary & Overall Confidence

**Overall confidence: LOW.**

What is proven (from the raw `.sav` bytes only, in `saves/cap-00-future-0.sav`):

- The 32,768-byte save image contains exactly six 116-byte "active" (non-`0xFF`) byte ranges, each starting on a 256-byte (`0x100`) stride: `0x0200`, `0x0300`, `0x0400`, `0x0500`, `0x0600`, `0x0700`.
- All six active ranges are **byte-for-byte identical**, including a common 4-byte trailer `65 B9 86 CA`.
- Everything else in the 32 KB image is the uniform fill byte `0xFF` (erase/blank state).

What is **not** proven, and remains open:

- `ghidra/save_related_functions.c` reports **0 MMIO save-bus seed functions** found anywhere in the 98 trace-guided decompiled functions (`ghidra/decompiled.c`), and a full-text search of that file for SRAM/Flash/EEPROM/DMA3/checksum/CRC-related keywords and string literals ("save", "Save", "SAVE") returns **zero matches**. The Ghidra trace that produced this packet simply never executed or captured any save-writer/reader code path for this title.
- As a direct consequence, **no function address, caller chain, checksum routine, or RAM-mirror address in this report can be backed by decompiled code.** Every structural claim below is derived exclusively from static inspection of the one available `.sav` binary, which is why overall confidence is LOW rather than MEDIUM/HIGH.
- Because only a single `.sav` snapshot exists (`total_sav_files: 6` in the packet metadata refers to the corpus-wide capture count, but only **one** binary, `cap-00-future-0.sav`, is actually present in `saves/`), no byte ever changed across samples (`mutated_byte_count: 0`), so there is no empirical way to distinguish "this byte is written by gameplay" from "this byte is a fixed compile-time constant" from a single static image.

## 2. Physical Media, Slot Geometry & Redundancy

- **Declared media:** `SRAM 256K` (per packet metadata; no SDK save tags were detected in the ROM to corroborate this, and the Ghidra trace contains no SRAM-region (`0x0E000000`) accesses to confirm it directly).
- **Total save image size:** 32,768 bytes (`0x8000`), consistent with a 256 Kbit (32 KB) SRAM/battery-backed-RAM part.
- **Observed slot/copy layout:** Six candidate "slots" or "records," each occupying a 256-byte (`0x100`) region, with only the first 116 bytes (`0x00`–`0x73` relative) of each region populated and the remaining 140 bytes left at the blank fill value `0xFF`:

  | Slot | Region (absolute) | Active span | Content |
  |---|---|---|---|
  | 0 | `0x0200`–`0x02FF` | `0x0200`–`0x0273` (116 B) | identical to slots 1–5 |
  | 1 | `0x0300`–`0x03FF` | `0x0300`–`0x0373` (116 B) | identical to slots 0,2–5 |
  | 2 | `0x0400`–`0x04FF` | `0x0400`–`0x0473` (116 B) | identical |
  | 3 | `0x0500`–`0x05FF` | `0x0500`–`0x0573` (116 B) | identical |
  | 4 | `0x0600`–`0x06FF` | `0x0600`–`0x0673` (116 B) | identical |
  | 5 | `0x0700`–`0x07FF` | `0x0700`–`0x0773` (116 B) | identical |

- **Region `0x0000`–`0x01FF` (512 bytes):** entirely `0xFF` in the one available sample — either unused, or a header/global-config area that has never been written in this capture.
- **Region `0x0800`–`0x7FFF` (the remaining ~31 KB):** entirely `0xFF` — unused in this capture.
- **Redundancy / selection rule:** **UNKNOWN.** Two competing hypotheses fit the evidence equally well and cannot be distinguished from a single static, all-identical sample:
  1. The six 116-byte blocks are **six independent save/record slots** (e.g., per-sub-game high-score or file records) that happen to all hold the same freshly-initialized default state.
  2. The six blocks are **one logical record replicated six times** for wear-leveling/corruption redundancy, with a "pick the valid copy" selection rule that cannot be observed because no copy currently differs and no reader code was traced.
  There is no decompiled selection/voting routine to confirm either hypothesis, and no byte-level evidence (e.g., a sequence/generation counter that increments between copies) favors one over the other. This is recorded as `HYPOTHESIS` in the field map.
- **Generation/sequence counters:** None observed. The 4-byte field at relative offset `0x08`–`0x0B` inside each block is `00 00 00 00` in every one of the six identical copies — consistent with either an unused reserved field or a counter still at its initial value of zero; cannot be distinguished with one sample.

## 3. Save Writer, Reader & Caller-Chain Architecture

**No save writer, reader, serialization, checksum, or hardware-I/O function could be identified.**

- `ghidra/save_related_functions.c` explicitly states: "0 MMIO seeds, 0 total with 2-hop callers + 1-hop callees." This file is the pre-filtered seed list the trace-guided decompilation pipeline uses to find functions that touch SRAM (`0x0E000000`), Flash command sequences (`0x5555`/`0x2AAA`), or EEPROM DMA3 bitstream (`0x040000D4`)/WAITCNT (`0x04000204`) MMIO. An empty seed list means the runtime trace that drove this decompilation never executed any instruction touching those address ranges.
- A manual sweep of all 98 functions in `ghidra/decompiled.c` (3,833 lines) for the literal address ranges `0x0E0000xx`/`0x0D0000xx`, the strings `SRAM`/`sram`/`EEPROM`/`eeprom`/`FLASH`/`flash`/`checksum`/`crc`, and the magic/trailer byte pattern `99999999`/`ca86b965`/`65b986ca` found **zero occurrences**. `0x74` appears once (`ghidra/decompiled.c:3053`, `*(undefined4 *)(iVar3 + 0x74) = _DAT_080ce0c0;`) but this is a struct-field store inside an unrelated function with no connection (by callgraph or by value) to the save region's active-byte length of `0x74`; it is almost certainly coincidental and is **not** claimed as save-related.
- `ghidra/callgraph.json` contains 98 function nodes with caller/callee edges, but since none of the 98 functions are save-I/O candidates (per the seed list above), tracing this graph cannot surface a save caller chain — there is nothing in it to trace *to*.
- **Conclusion:** This report cannot name a single `0x08xxxxxx` save writer, reader, or checksum function with any confidence, static or verified. All function-level fields in `save-format.json` (`io_driver_functions`, `caller_chains`) are left empty, and all RAM-mirror addresses (`0x02xxxxxx`/`0x03xxxxxx`) in the field map are marked `UNKNOWN`.
- **Why this matters for future work:** this packet's trace capture needs to be re-run with a playthrough that actually triggers an in-game save (e.g., via the pause/save menu) before any code-level save architecture claims can be made for this title. The current decompilation evidently only covers boot/menu/gameplay code paths that never reach the save routine.

## 4. Magic Signatures & Checksum / Integrity Algorithm

- The packet's own automated byte-profiler already flagged this absence: `"ascii_magic_strings": []` and `"candidate_checksum_or_counter_spans_hex": []` in the Save Profile Summary — i.e., the profiling tool itself found no ASCII magic string and no byte span statistically resembling a checksum/counter.
- Independent verification performed here (Python, against `saves/cap-00-future-0.sav`) confirms this. Each 116-byte active block has the structure:

  | Relative offset | Length | Bytes | Candidate role |
  |---|---|---|---|
  | `0x00`–`0x07` | 8 | `99 99 99 99 99 99 99 99` | fixed filler/sentinel (not `0xFF`) |
  | `0x08`–`0x0B` | 4 | `00 00 00 00` | zeroed field (counter/flag? unproven) |
  | `0x0C`–`0x6F` | 100 | `99` repeated | fixed filler/sentinel |
  | `0x70`–`0x73` | 4 | `65 B9 86 CA` | candidate magic/checksum trailer (unresolved) |

- **Checksum verification attempted and FAILED to find a match.** The following algorithms were computed in Python over the 112-byte payload preceding the trailer (`block[0x00:0x70]`), and independently over narrower sub-ranges (`[0x08:0x70]`, `[0x0C:0x70]`, `[0x00:0x6C]`, `[0x00:0x68]`, `[0x00:0x60]`), against both little-endian (`0xCA86B965`) and big-endian (`0x65B986CA`) interpretations of the trailer, and against each individual trailer byte (`0x65`, `0xB9`, `0x86`, `0xCA`):

  ```
  sum8(payload)        = 0x8c      (no match)
  sum16 running-add     = 0x206646 (no match)
  sum32(payload)        = 0x408c   (no match)
  xor32 (word-wise)     = 0x99999999 (no match — just reflects the filler bytes)
  crc32 (zlib, std poly) = 0x70531f85 (no match)
  crc16-ccitt (0x1021)   = (no match)
  one's-complement sum32 = 0xffffbf73 (no match)
  two's-complement sum32 = 0xffffbf74 (no match)
  ```
  None of sum8/sum16/sum32, word-XOR, CRC-16-CCITT, or CRC-32 over any tested byte range reproduce `65 B9 86 CA` in either endianness. Full Python session output is reproduced above; the script is not retained as a separate file but is fully specified by the ranges/algorithms listed so it can be re-run verbatim against `saves/cap-00-future-0.sav`.
- **Conclusion:** `65 B9 86 CA` is recorded as an **unverified candidate magic/checksum trailer**, confidence `HYPOTHESIS`. Two explanations remain open and are indistinguishable from one static sample:
  1. It is a **fixed hard-coded magic constant** written identically into every freshly-initialized record (most consistent with it being bit-for-bit identical across all six slots, and with no simple checksum formula reproducing it).
  2. It is a **computed checksum/CRC using an algorithm not tested here** (e.g., a non-standard/table-driven CRC, a checksum seeded with a non-zero initial value, or one covering a different byte range than guessed) that, coincidentally, produces the same result on all six slots because the covered payload is itself identical in all six slots.
- No code-level proof is possible per Section 3 (zero save-related functions traced), so this cannot be elevated past `HYPOTHESIS` without a re-trace that captures the actual save-write instruction stream, or without a second `.sav` sample in which the payload differs so the trailer can be observed changing in response.

## 5. Complete Field Map Table

Addresses in `RAM Mirror Addr` are `UNKNOWN` throughout because no save-related RAM struct was traced (Section 3).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000`–`0x01FF` | 512 B | bytes | UNKNOWN | none traced | none traced | all `0xFF` | UNKNOWN | Byte-scan of `saves/cap-00-future-0.sav`; never deviates from blank fill in the one available sample. |
| `0x0200`–`0x0207` (and `+0x100*n` for n=0..5) | 8 B | bytes | UNKNOWN | none traced | none traced | `99 99 99 99 99 99 99 99` in all 6 slots | CONFIRMED_STATIC | Direct hexdump of `saves/cap-00-future-0.sav`; identical across all 6 slot copies. Fixed sentinel/filler value distinct from the surrounding `0xFF` erase state — meaning suggests "initialized-but-empty" marker, not proven. |
| `0x0208`–`0x020B` (`+0x100*n`) | 4 B | u32 (endianness unproven) | UNKNOWN | none traced | none traced | `00 00 00 00` in all 6 slots | HYPOTHESIS | Direct hexdump; zero in every slot. Candidate role: counter, flag, or reserved padding — cannot be distinguished with a single static sample and no writer code. |
| `0x020C`–`0x026F` (`+0x100*n`) | 100 B | bytes | UNKNOWN | none traced | none traced | `99` repeated in all 6 slots | CONFIRMED_STATIC | Direct hexdump; identical across all 6 slots. Same filler/sentinel byte as `0x0200`–`0x0207`; likely one contiguous "blank record body" region. |
| `0x0270`–`0x0273` (`+0x100*n`) | 4 B | bytes (candidate magic/checksum) | UNKNOWN | none traced | none traced | `65 B9 86 CA` in all 6 slots | HYPOTHESIS | Direct hexdump, cross-checked with Python against sum8/16/32, XOR32, CRC16-CCITT, CRC32 over multiple candidate payload ranges — no algorithm reproduced this value (Section 4). Identical across all 6 slots because the preceding payload is also identical in all 6 slots; this alone does not prove it is a *computed* field rather than a *fixed* magic constant. |
| `0x0274`–`0x02FF` (`+0x100*n`, tail of each 256 B slot) | 140 B | bytes | UNKNOWN | none traced | none traced | all `0xFF` | CONFIRMED_STATIC | Direct hexdump; unused tail of each 256-byte slot region, left at blank fill in this sample. |
| `0x0800`–`0x7FFF` | ~31 KB | bytes | UNKNOWN | none traced | none traced | all `0xFF` | CONFIRMED_STATIC | Byte-scan; no active data outside the six 116-byte blocks anywhere in the 32 KB image. |

No field in this table reaches `CONFIRMED_VERIFIED` because that tier requires agreement between decompiled code and `.sav` bytes (per the packet's clean-room rules), and Section 3 established that **zero** save-related code was traced for this release.

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states are present in this packet (`states/` is empty — "0 states" per the packet metadata), so none of the mutations below can currently be tested by reloading a live emulator state; they are recorded as the concrete next-step plan for when paired states become available.

| # | Target offset(s) | Mutation | Checksum repair needed? | Predicted observable effect |
|---|---|---|---|---|
| 1 | `0x0208`–`0x020B` (slot 0) | Change `00 00 00 00` → `01 00 00 00` (and try `00 00 00 01` for the opposite endianness), leave all other slots untouched | Unknown — depends on whether `0x0270`-`0x0273` is a checksum of this field; repair not possible without a verified algorithm, so first attempt with no repair | If this is a per-slot flag/counter read by the game, expect either a visibly different slot-select menu entry, a title-screen "continue" state change, or (if it's checksum-protected and the game validates it) the slot being flagged corrupt/reset to default on load. If nothing changes, the field is more likely reserved/unused. |
| 2 | `0x0270`–`0x0273` (slot 0 only) | Flip trailer to `00 00 00 00`, keeping payload bytes `0x0200`-`0x026F` unchanged | N/A — this *is* the candidate checksum/magic field itself | If the game validates this field on load, expect slot 0 to be treated as corrupt/reset to default while slots 1–5 (untouched) remain normal — this would be the cleanest single test to prove or disprove "it's a validated magic/checksum" versus "it's ignored." |
| 3 | `0x0200`–`0x0207` and `0x020C`–`0x026F` (slot 0), one byte at a time, `99` → `00` | Unknown, test both with and without recomputing a guessed checksum | If the body is read and rendered (e.g., as a name, score, or progress value), expect a visible in-game change proportional to which byte was flipped, which would let the field finally be sub-divided into real sub-fields instead of being treated as one opaque 100-byte blob. | — |
| 4 | All 6 slots simultaneously, mutate only slot 2's trailer (`0x0470`–`0x0473`) | Make slot 2 differ from the other five while leaving slots 0,1,3,4,5 byte-identical | N/A | Tests the redundancy hypothesis from Section 2: if slots are independent records, only slot 2's in-game state changes; if slots are redundant mirrors of one logical record with a majority-vote or first-valid-copy selection rule, the game may instead silently "repair" slot 2 from one of the other five on next save, or ignore the difference entirely. |
| 5 | Fresh boot vs. restore-from-state control | Capture a **second** `.sav` after actually performing an in-game save action (menu save, not just emulator save-state), ideally via a trace that reaches the real save-writer code this time | N/A | This is the highest-priority follow-up: a second genuinely-different `.sav` sample is required before any byte in Section 5's field map can be upgraded past `HYPOTHESIS`, and a trace that actually executes the save routine is required before Section 3 can name a single real function address. |

**Overall next step recommendation:** re-run the trace-guided Ghidra capture with a playthrough that explicitly triggers the in-game save menu/action, so that `ghidra/save_related_functions.c` stops reporting 0 MMIO seeds; and capture a second `.sav` snapshot with non-default player progress so the six currently-identical 116-byte blocks and their trailers can finally be observed changing.
