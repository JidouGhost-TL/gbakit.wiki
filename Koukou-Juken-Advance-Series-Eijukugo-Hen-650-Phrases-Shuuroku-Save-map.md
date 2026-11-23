> **[← Back to Koukou Juken Advance Series Eijukugo Hen - 650 Phrases Shuuroku](Koukou-Juken-Advance-Series-Eijukugo-Hen-650-Phrases-Shuuroku)** · **[Save Data Index](Save-Data)** · Release Key: `A53J-r0-dc4910c1b755827b` · Confidence: `LOW`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/koukou-juken-advance-series-eijukugo-hen-650-phrases-shuuroku/koukou-juken-advance-series-eijukugo-hen-650-phrases-shuuroku.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/koukou-juken-advance-series-eijukugo-hen-650-phrases-shuuroku/save-format.json) (`gbakit-save-research/1`).

# Save Format Report — Koukou Juken Advance Series Eijukugo Hen - 650 Phrases Shuuroku (Japan) (A53J)

Clean-room derivation from `saves/*.sav`, `ghidra/decompiled.c` (58 functions), `ghidra/save_related_functions.c`, and `ghidra/callgraph.json` only, plus standard GBA hardware addresses. No third-party game-specific sources were used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: LOW** (with HIGH confidence on the narrow physical/media facts below).

Proven by both code and `.sav` bytes (verified): the game uses 32 KiB SRAM at `0x0E000000`; a dedicated writer (`0x08000488`) flushes a RAM struct to SRAM with a byte-copy driver (`0x08016eb4`) and a read-back/verify helper, and a reader (`0x08000588`) loads SRAM into RAM and gates on the first 32-bit word. In the corpus, `cap-00-future-0.sav` is a fully erased (`0xFF`) image and `cap-01-future-1.sav` is a freshly initialised save: one populated span at `0x0000–0x1767` whose only non-zero bytes are the 4-byte header `63 C8 D0 1A` (`0x1AD0C863` LE), plus an isolated 12 zero bytes at `0x180C–0x1817`.

Not proven (open): the exact value of the expected header constant in code, the RAM mirror base address and every literal-pool field offset (all appear as unresolved `_DAT_0800xxxx` in the trace-guided decompilation), the exact write length(s), any checksum beyond the first-word compare (standard sum/XOR/CRC hypotheses were tested in Python and **rejected**), the subdivision of the 5,988-byte all-zero payload, slot redundancy, and the callers/triggers of the save functions (the callgraph records no callers for them). Any report claiming phrase-by-phrase fields, a CRC, or dual slots from this corpus would be fabricating: the only populated save contains no progressed game state at all.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media | SRAM 256 Kbit = 32,768 B (`sram`) | PACKET `SRAM 256K`, SDK tag `SRAM_V112@2491540`; both `.sav` files are exactly 32,768 B (Python) |
| Bus address | `0x0E000000` | Literal argument in `FUN_08000488` → `func_0x08016eb4(...,0xe000000,...)` / `func_0x08016f24(...,0xe000000,...)` and `FUN_08000588` → `func_0x08016e50(0xe000000,...)` |
| Fill / erased byte | `0xFF` | `cap-00-future-0.sav` is 32,768 × `0xFF` |
| Populated spans (cap-01) | `0x0000–0x1767` (5,992 B) and `0x180C–0x1817` (12 B) | Python active-range scan (below) |
| Gap / tail | `0x1768–0x180B` (164 B, `0xFF`), `0x1818–0x7FFF` (26,600 B, `0xFF`) | Python scan |
| Slots / copies | **1 observed copy; redundancy UNKNOWN** | No second copy, mirror, or A/B slot appears in bytes or code |
| Generation / sequence counter | **None observed** | Only non-zero bytes in the file are the header word; no counter field can be identified in an all-zero payload |
| Selection rule | **Unknown** | No slot-selection code was recovered; the reader validates the single image's first word (Section 3) |

The 12-byte span at `0x180C` after a 164-byte `0xFF` gap must not be called a "backup slot": it is all zero, has no header of its own, and no code constant `0x180C`/`0x1818` was recovered. It may be a second small struct, sparse tail fields of one struct, or the remainder of a longer flush — all hypotheses.

Geometry arithmetic: main span `0x1768 = 5,992` B = 4 B header + 5,988 B payload. 5,988 does not divide cleanly by 650 phrases (5,988 / 650 ≈ 9.21), so even a per-phrase record size cannot be inferred.

## 3. Save Writer, Reader & Caller-Chain Architecture

Only 2 of the 58 decompiled functions touch save media; both are the MMIO seeds in `ghidra/save_related_functions.c`. All other functions operate on VRAM (`0x06000000`), palette/OAM-style records, audio/division helpers (`0x08016ffc` is a software divide), or BIOS SWIs (`0x08016e20` = SWI 0x0B, `0x08016e24` = SWI 0x05) and are not save code. There is **no** Flash command sequence (`0x5555/0x2AAA` unlock, erase/program) and **no** EEPROM-over-DMA3 (`0x040000D4`) anywhere in the decompilation — consistent with SRAM media.

### Low-level hardware I/O drivers

- **`0x08016eb4` — SRAM write (byte copy).** Sets a WAITCNT-style register (`*_DAT_08016eec & mask | 3`, the standard SRAM wait-state setup) then `while (len-- != -1) *dst++ = *src++;`. This is the classic Nintendo SRAM byte-wise write (SRAM is 8-bit only, hence no 16/32-bit copies). Role: `write`. Caller: `0x08000488` only (by call site; the callgraph does not record these helper edges because the helpers are `func_`-prefixed library stubs).
- **`0x08016e50` — SRAM read wrapper.** Builds a stack guard/canary, then calls `func_0x08016fcc(SRAM_addr, RAM_addr, len, guard)` — the Nintendo-style `ReadSram`/`VerifySram` core. Caller: `0x08000588`.
- **`0x08016f24` — SRAM verify/read-back wrapper.** Identical shape to `0x08016e50`; called by the writer immediately after `0x08016eb4`, i.e. write-then-verify. Caller: `0x08000488`.
- **`0x08016fcc` — transfer core (unrecovered).** Present only as an `UNRECOVERED_JUMPTABLE` stub, so its exact copy/compare semantics are `CONFIRMED_STATIC` for existence and `HYPOTHESIS` for behaviour. This stub is also the largest single hole in the analysis (it could in principle hide a checksum pass — see Section 4).

### Writer: `0x08000488`

Sequence: `FUN_08016078()` (guard/critical-section helper that also appears before the SRAM-timing change in `FUN_08015f8c`) → a series of stores into the RAM save struct (base `_DAT_08000538`, a literal-pool pointer whose numeric value is **not resolved** in this decompilation): fields at `+_DAT_0800053c`, `+_DAT_08000544`, repeated 3-word records through a second pointer `puVar2`, and fields at struct-relative `+0x3C` and `+0x10C` → busy-wait on a DMA/status sign bit → `func_0x08016eb4(RAM_base, 0x0E000000, _DAT_08000584)` (length is again an unresolved literal) → `func_0x08016f24(RAM_base, 0x0E000000, len)` verify → `FUN_080160c4()` (restores the `0xB600` timing registers undone by `FUN_08016078`) → indirect jump-table exit.

How its callers were mapped and how it mutates the struct: it has **no callers** in `ghidra/callgraph.json` (`"0x08000488": {"callers": [], "callees": []}`) and none in the C (it ends in an unrecovered jump table, i.e. it is itself a state-machine fragment reached by indirect dispatch). Therefore no caller chain into gameplay code can be honestly traced from this workspace, and the pre-flush stores above are the only struct mutations attributable to it — with their byte offsets unrecoverable because every offset is a literal-pool `_DAT_` value. Naming specific RAM addresses (`0x02xxxxxx`/`0x03xxxxxx`) or field offsets would be invention.

### Reader / validator: `0x08000588`

Sequence: `func_0x08016e50(0x0E000000, RAM_base, len)` loads SRAM into the same kind of RAM struct → **validity gate:** `if (*RAM_base != _DAT_08000664)` the save is treated as invalid and sanitised by OR-ing a mask (`_DAT_08000670`) over `0x29` halfwords (loop `iVar6 = 0x28; do { ... } while (-1 < iVar6)`, i.e. 41 entries) at two struct offsets (`+_DAT_08000674`, `+_DAT_08000678`) → further field restores at `+_DAT_08000680` / `-4` → jump-table exit.

This first-dword compare is the **only** integrity/validity check in the entire decompilation. Its expected value is an unresolved literal, so we cannot prove from code alone that the expected value equals the observed `0x1AD0C863` — that equality is a hypothesis (Section 4), albeit the natural one: the word sits at offset 0, is the only non-zero data in a freshly written save, and is exactly what a first-word magic is for.

### Caller chains (complete, as far as the workspace allows)

| Entry | Chain | Callers in callgraph | Trigger / RAM fields updated |
|---|---|---|---|
| `0x08000488` (write+verify) | `0x08000488 → 0x08016eb4`, `→ 0x08016f24 → 0x08016fcc`; bracketed by `0x08016078`/`0x080160c4` | none | Unknown trigger; pre-flush struct stores listed above (offsets unresolved) |
| `0x08000588` (read+validate) | `0x08000588 → 0x08016e50 → 0x08016fcc` | none | Inferred boot/load; on bad header, OR-mask sanitisation of 41 halfwords × 2 arrays |

The remaining callgraph edges (`0x080137a8 → 0x080118f4/0x08011984`, `0x08014b48 → 0x08014b24`, `0x080159bc → 0x08014e74`, `0x08015cd0 → 0x08015274`, `0x08016100 → 0x08015e14`, `0x08016178/0x0801622c/0x0801626c → 0x080156dc`, `0x08015f8c → 0x08015ee8`) involve VRAM/tile, text-rendering, RNG (`0x08014b24`: `state = state * a + b & mask`), and sound-channel structs — none reference `0x0E000000`, SRAM helpers, or the save struct, and none are claimed as save callers.

**How callers were mapped (method):** (1) took the 2 MMIO seeds from `save_related_functions.c`; (2) searched all 58 functions in `decompiled.c` for `0x0E000000`, the three helper addresses, and Flash/EEPROM signatures (none); (3) cross-checked every edge in `callgraph.json` (58 nodes; the save seeds are isolated nodes); (4) accepted only literal call sites in C as edges where the JSON is silent. The negative result (no gameplay callers recoverable) is a property of the trace-guided, jump-table-fragmented decompilation, not evidence that the game never calls these functions.

## 4. Magic Signatures & Checksum / Integrity Algorithm

**Magic candidate:** offset `0x0000`, 4 bytes `63 C8 D0 1A` (`0x1AD0C863` little-endian; u16 halves `0xC863`, `0x1AD0`). Verified in `.sav`: yes (Python, below). Verified in code: **no** — `FUN_08000588` compares the first word against `_DAT_08000664`, whose value the decompilation does not resolve. Confidence: `HYPOTHESIS`. There are no ASCII magic strings (PACKET profile: `ascii_magic_strings: []`, confirmed by the byte census: the file contains only `0x00`, `0xFF`, and the 4 header bytes).

**Checksum: none found, and the obvious ones are disproven.** No sum/XOR/CRC loop exists in the 58 functions. Because the payload after offset 4 is entirely `0x00`, any plain sum or XOR over it is `0x00`, while CRCs are fixed functions of the zero-run length; none equals the header word or either half:

```
$ python3 (verification against saves/cap-01-future-1.sav)
blank cap-00: all 32768 bytes == 0xFF
cap-01 header: 63c8d01a  u32le=0x1ad0c863  u16 halves (0xc863, 0x1ad0)
cap-01 active ranges: [(0x0, 0x1768, 5992), (0x180c, 0x1818, 12)]  gap 0x1768-0x180b = 164B
cap-01 nonzero bytes: only offset 0..3; Counter[0:0x1768] = {0x00: 5988, 0x63:1, 0xc8:1, 0xd0:1, 0x1a:1}
sum32[4:0x1768]=0x00000000  sum16=0x0000  xor8=0x00  crc32=0xa14a6883  crc16-modbus=0x3a00  adler32=0x17640001
sum32[0:0x1768]=0x00000215  crc32[0:0x1768]=0x674947c9   (includes header; still != stored)
crc32[0x180c:0x1818]=0x7bd5c66f  sum/xor over secondary span = 0x00
diff cap-00 -> cap-01: 6004 bytes changed (5992 + 12), all 0xFF -> 0x00 except header
```

Conclusion: the stored word does **not** function as a standard checksum of the observed payload (stored `0x1AD0C863` vs every computed value above: no match, on either sample; `cap-00` is blank). It is best explained as a magic/ID word checked by `0x08000588`. A custom checksum inside the unrecovered `0x08016fcc` stub cannot be excluded — that is an explicit open question, and the fuzzing plan (Section 6) tests it. In `save-format.json` this is recorded as one checksum entry with `algorithm: "unknown"`, `match: false` on both samples, confidence `UNKNOWN` — not dressed up as verified.

Decompiled proof of the only integrity gate (`ghidra/decompiled.c`, `FUN_08000588`):

```c
func_0x08016e50(0xe000000, _DAT_0800065c, _DAT_08000660);   // ReadSram -> RAM
if (*piVar1 != _DAT_08000664) {                             // first-word validity compare
  /* sanitise: OR mask over 0x29 halfwords at two struct offsets */
}
```

and of the write path (`FUN_08000488`): `func_0x08016eb4(_DAT_08000538, 0xe000000, _DAT_08000584); uVar4 = func_0x08016f24(puVar1, 0xe000000, uVar4);` with `FUN_08016eb4` being the byte loop `while (param_3 = param_3 + -1, param_3 != -1) { *param_2 = *param_1; ... }`.

## 5. Complete Field Map Table

RAM mirror addresses are `—` throughout: the struct base is the unresolved literal `_DAT_08000538`/`_DAT_0800065c`, and inventing a `0x02xxxxxx` address is not permitted by the evidence. Writers/readers list the flush/validate functions; the whole struct is written and read en bloc, so per-field writers inside the payload cannot be distinguished in an all-zero sample.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| 0x0000 | 4 | u32_le (candidate magic) | — (struct+0) | 0x08000488 via 0x08016eb4 | 0x08000588 (compare vs _DAT_08000664) | cap-00: 0xFFFFFFFF; cap-01: 0x1AD0C863 | HYPOTHESIS | Only non-zero bytes in file (Python census); first word of SRAM struct compared on load; equality to code constant unproven (literal unresolved); standard-checksum roles rejected in §4 |
| 0x0004 | 5988 | bytes (unsubdivided payload) | — | 0x08000488 via 0x08016eb4 | 0x08000588 via 0x08016e50 | cap-01: all 0x00; cap-00: all 0xFF | CONFIRMED_VERIFIED (as a span); UNKNOWN (internal fields) | Active-range + counter scan; zero-initialised struct flushed en bloc. No phrase/score/setting field can be located until a progressed save exists — subdivision would be fabrication |
| 0x1768 | 164 | bytes (gap) | — | none observed | none observed | cap-01: all 0xFF | CONFIRMED_VERIFIED | Never written; bounds main flush length to ≤0x1768 or marks inter-struct gap |
| 0x180C | 12 | bytes | — | 0x08000488 (attribution hypothesised) | none identified | cap-01: all 0x00 | HYPOTHESIS | Isolated zero span after gap; second struct vs sparse tail fields unresolved; no 0x180C constant in code |
| 0x1818 | 26600 | bytes (unused tail) | — | none | none | cap-01: all 0xFF | CONFIRMED_VERIFIED | Unwritten SRAM to end of 32 KiB image |

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save-states ship in this workspace (`states/` is empty), so predictions are stated for reload in an emulator from a modified `.sav` (cold boot), which is the available equivalent. No checksum repair is required by any step unless a step reveals a hidden checksum — that discovery is itself a target.

1. **Header validity (offset 0x0000, 4 B).** Flip `0x63→0x62`. Prediction if it is the `0x08000588` magic: save rejected/sanitised (the 41-halfword OR-mask path), game boots as new game and re-writes an initialised save. If the save loads normally, the first-word compare is not the (sole) gate or `_DAT_08000664` is not this word.
2. **Payload sweep (offset 0x0004, 1 B at a time across 0x0004–0x1767).** Set one byte to `0x01` per boot. No checksum repair (none proven). Prediction: exactly one phrase state / score / setting changes per relevant offset, subdividing the payload; wholesale rejection at some offset reveals a hidden checksum covering it (then re-examine `0x08016fcc`).
3. **Mid-payload corruption (offset 0x0800 = 0xFF).** Prediction: silent acceptance if integrity is header-only; rejection localises a payload checksum and bounds its covered range by binary search.
4. **Secondary span (0x180C–0x1817, 12 B).** (a) Restore to `0xFF`; (b) write incrementing pattern `00 01 02 …`. Prediction: loss/change of one specific setting or progress element implicates this span as a real struct; no observable change in either direction marks it padding/unused.
5. **Gap fill (0x1768–0x180B, 164 B → 0x00).** Prediction: no gameplay change if the reader consumes ≤0x1768 or a sparse struct; any change proves the read length exceeds the normally written span.
6. **Blank-image control (all 0xFF, = cap-00).** Prediction: boot treats it as no save (first word `0xFFFFFFFF` fails the compare), initialises RAM, and the next flush reproduces the cap-01 pattern — confirming cap-01 is the game's own initialised image rather than player progress.
7. **Progressed-save capture (not a mutation).** Play one phrase to completion, dump `.sav`, diff against cap-01. Prediction: a small, localised non-zero cluster inside 0x0004–0x1767 — the first real field. This single capture would raise the whole report's confidence more than any static re-reading.

## Appendix: Method & Limitations

Files inspected in full: `PACKET.md`, `ghidra/save_related_functions.c` (2 seeds), `ghidra/callgraph.json` (58 nodes), `ghidra/decompiled.c` (58 functions, 1,888 lines), `saves/hexdump_and_diffs.txt`, and both `.sav` binaries via Python (`hashlib`, byte/range census, sum/XOR/CRC16/CRC32/Adler tests quoted in §4). SHA-256: cap-00 `2d864c0b789a4321…`, cap-01 `839139b74049f509…` (full values in the analysis transcript; prefixes match `hexdump_and_diffs.txt`). PACKET metadata mentions 6 corpus files / "total_sav_files: 6", but only 2 `.sav` files exist on disk; conclusions are drawn from those 2. Dominant limitations: unresolved literal-pool `_DAT_` values (RAM base, lengths, expected header, field offsets), the unrecovered `0x08016fcc` core and jump-table dispatch (no gameplay callers), and the absence of any progressed save. Confidence would move to MEDIUM/HIGH with: literal-pool resolution or a ROM-side re-dump, one progressed `.sav`, and the fuzzing results above.
