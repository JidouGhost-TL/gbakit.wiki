> **[← Back to Koukou Juken Advance Series Eigo Koubun Hen - 26 Units Shuuroku](Koukou-Juken-Advance-Series-Eigo-Koubun-Hen-26-Units-Shuuroku)** · **[Save Data Index](Save-Data)** · Release Key: `A54J-r0-1748dfd31d20fd1b` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/koukou-juken-advance-series-eigo-koubun-hen-26-units-shuuroku/koukou-juken-advance-series-eigo-koubun-hen-26-units-shuuroku.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/koukou-juken-advance-series-eigo-koubun-hen-26-units-shuuroku/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — Koukou Juken Advance Series Eigo Koubun Hen - 26 Units Shuuroku (Japan)

Release key: `A54J-r0-1748dfd31d20fd1b`; Game code `A54J`; Header family `A54`; Community `comm-011`; ROM SHA-256 `1748dfd31d20fd1b2ee80f53355b890caa8e545f8b0760f9c3b9fae84a7fe86d`.

All findings below are derived only from `saves/*.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c`, `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, and standard GBA hardware addresses supplied in `PACKET.md`. No third-party game-specific source was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM** (physical layout and integrity model: high; payload field semantics: LOW).

Verified by both code and `.sav` bytes:

- Physical medium is SRAM at `0x0E000000`, total image size 32,768 bytes (SRAM 256K = 256 Kbit), SDK tag `SRAM_V112`, fill/erased byte `0xFF`.
- Exactly one contiguous save record is written: SRAM offset `0x0000`, length `0x6D8` = 1,752 bytes. The writer `FUN_0800036c` calls `func_0x08015174(RAM_struct, 0x0E000000, 0x6D8)` and the reader `FUN_08000418` calls `func_0x08015110(0x0E000000, RAM_struct, 0x6D8)`.
- Offset `0x00` holds a 4-byte little-endian magic `C6 66 F0 89` (`u32_le 0x89F066C6`). The writer stores it unconditionally (`*puVar1 = _DAT_08000414` in `FUN_0800036c`, `ghidra/decompiled.c:25`) before writing; the reader branches on `*piVar1 != _DAT_080004a0` (`FUN_08000418`, `ghidra/decompiled.c:56`). Both unresolved `_DAT_` literals are inferred to be the same constant because the observed `.sav` bytes at `0x00..0x03` are exactly `c6 66 f0 89` in the only non-blank sample.
- There is **no arithmetic checksum** (no sum/XOR/CRC) in the writer, reader, or either low-level driver in the decompilation. Integrity on write is a byte-for-byte verify-after-write: `FUN_0800036c` calls `func_0x080151e4(RAM_struct, 0x0E000000, 0x6D8)` after `FUN_08015174` and forwards its result `uVar3` to the unrecovered jumptable continuation (`ghidra/decompiled.c:31-36`). Integrity on load is the magic comparison only, within the evidence available.
- `cap-00-future-0.sav` is entirely `0xFF` (blank/erased). `cap-01-future-1.sav` differs in exactly the 1,752 bytes `0x0000..0x06D7`; inside that record only the 4 magic bytes are non-zero and all other 1,748 bytes are `0x00`. Bytes `0x06D8..0x7FFF` remain `0xFF`. This is a freshly initialised/blank-progress record, not a progressed game save.

Static-only facts:

- The RAM struct tail fields at struct offset `0x6D0` (`u32`, index `0x1B4` as a `u32*`) and probably `0x6D4` (`u8`, low byte of index `0x1B5`) are copied between globals and the struct by both writer and reader.
- The exact RAM base address of the struct is **not recoverable** from this packet: Ghidra left it as unresolved literals `_DAT_080003ec` (writer) and `_DAT_0800049c` (reader). No `0x02xxxxxx`/`0x03xxxxxx` address is asserted anywhere in this report or JSON.

Hypotheses / unknowns (LOW confidence):

- Semantic subdivision of payload bytes `0x04..0x6CF` (1,740 bytes). Every payload byte is `0x00` in the sole non-blank sample, and no other decompiled function reads or writes the SRAM struct, so no unit/progress/score field can be named honestly.
- Whether the `0x6D0` dword or `0x6D4` byte is a generation counter, settings word, or other global. They are `0` in the fresh record and only their copy direction is proven.

What remains open: progressed-save samples (needed to map payload), resolved `_DAT_` literal pool values (needed for RAM addresses and exact global identities), and recovery of the unrecovered jumptable dispatchers that invoke `FUN_0800036c`/`FUN_08000418`.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM (`sram`) | `SRAM_V112` SDK tag in `PACKET.md`; direct byte accesses to `0x0E000000` in `FUN_0800036c`/`FUN_08000418` |
| Total size | 32,768 bytes (`0x8000`) | Both `.sav` files are 32,768 bytes; `SRAM 256K` = 256 Kbit |
| SDK tag | `SRAM_V112` (ROM offset 2639652 per packet) | `PACKET.md` §1 |
| Fill / erased byte | `0xFF` | `cap-00-future-0.sav` is 32,768 × `0xFF`; unused tail of `cap-01` is `0xFF` |
| Active span | `0x0000..0x06D7` inclusive (1,752 bytes, end-exclusive `0x6D8`) | Length literal `0x6D8` in all three driver calls; diff range in `saves/hexdump_and_diffs.txt` |
| Unused span | `0x06D8..0x7FFF` (31,016 bytes, all `0xFF`) | Python check: `cap-01[0x6D8:] == 0xFF * 31016` |
| Slots / copies | 1 (`slot_0` only) | Only offset `0x0` is ever passed with `0x0E000000`; no second base offset (`0x4000`, `0x6D8`, bank switch) appears in `decompiled.c` (search: `0xe000000` occurs 3 times, all with length `0x6D8`) |
| Mirroring / backup | None found | No duplicate write, no A/B copy, no bank/page select in any save function |
| Generation / sequence counter | None proven | Candidate tail dword at `0x6D0` is copied from/to a global but is `0` in the fresh record; no increment (`+1`) is applied to it by writer or reader |
| Selection rule | Single record at SRAM `0x0000`; accepted iff `u32_le[0x00] == 0x89F066C6`, otherwise reader takes its initialisation branch (`FUN_08000418:56-61`). There is no fallback copy to select. | Reader code + magic bytes in `cap-01` |
| Cold-reload behaviour | Save preserved on load, no visual delta (fresh record) | Cold-Reload Probe in `PACKET.md` §1: `save_preserved_on_load: true`, `reverted_to_blank_boot: false` |

Flash and EEPROM alternatives were excluded by exhaustive search of `ghidra/decompiled.c`: the byte strings `0x5555`, `0x2aaa` (Flash command addresses), `0x40000d4` (DMA3 registers, EEPROM path), and `0x4000204` (WAITCNT as an explicit literal) occur **0 times**. All save traffic is the SRAM byte-copy at `0x0E000000`. (WAITCNT is still presumably touched through the unresolved `_DAT_` pointer at the head of each `FUN_080151xx` driver, `*_DAT & mask | 3`, which matches setting SRAM wait-state bits; the literal address itself is unresolved, so this is `CONFIRMED_STATIC` reasoning, not a literal citation.)

Save-profile cross-check from `PACKET.md`: `active_ranges [["0x0","0x6D7"]]`, `mutated_byte_count 1752`, `dominant_fill_byte 0xFF`, `distinct_hashes 2` — all reproduced independently by the Python analysis in §4.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 How callers were mapped (method)

Three independent routes were used and cross-checked:

1. **Textual `func_0x........()` references inside `ghidra/decompiled.c`** — the only reliable edges for the save seeds, because `ghidra/callgraph.json` lists `0x0800036c` and `0x08000418` with empty `callers`/`callees` arrays. The callgraph appears to record only `FUN_`→`FUN_` edges; calls written as `func_0x08015174(...)` etc. are absent from it. This discrepancy is reported, not papered over.
2. **`ghidra/callgraph.json` edges** for the rest of the 57 functions (17 edges total; enumerated in §3.5) to determine whether any non-seed function can reach a save driver. None can: no listed edge targets `0x0800036c`, `0x08000418`, `0x08015110`, `0x08015174`, or `0x080151e4`.
3. **Constant search** over `decompiled.c` for `0xE000000`, `0x6D8`, Flash/EEPROM constants (see §2). Only the two seed functions and the three `FUN_080151xx` drivers mention SRAM at all.

Both seed functions end in `UNRECOVERED_JUMPTABLE` indirect jumps (Ghidra could not recover the jump tables at `0x080003ea`/`0x08000498`), and both have **zero callers** in the callgraph. They are therefore state-machine continuations / dispatch targets whose invoking context is not present in this packet; their trigger context is honestly recorded as unknown rather than invented.

### 3.2 Low-level hardware I/O drivers

| Addr | Role | Signature (as decompiled) | Behaviour |
|---|---|---|---|
| `0x08015174` | SRAM write (byte copy RAM→SRAM) | `FUN_08015174(undefined1 *src, undefined1 *dst, int len)` — `ghidra/decompiled.c:1700` | Sets `*_DAT_080151ac = *_DAT & (ushort)_DAT_080151b0 \| 3` (inferred WAITCNT `0x04000204` SRAM-wait setup), then `while (len-- != -1) *dst++ = *src++;` — a plain byte loop, no DMA, no Flash command sequence. |
| `0x08015110` | SRAM read (SRAM→RAM) | `FUN_08015110(undefined4 src, undefined4 dst, undefined4 len)` — `ghidra/decompiled.c:1670` | Same WAITCNT-style preamble, copies a code fragment to the stack (`uStack_90`), then tail-calls `func_0x0801528c(src, dst, len, stack_ptr)` (unrecovered). Consistent with the `SRAM_V112` library pattern of executing the transfer from RAM; the byte semantics are a copy of `len` bytes from SRAM to RAM, confirmed by argument order at the call site `(0x0E000000, RAM, 0x6D8)`. |
| `0x080151e4` | SRAM verify (compare RAM vs SRAM) | `FUN_080151e4(undefined4 ram, undefined4 sram, undefined4 len)` returning `undefined4` — `ghidra/decompiled.c:1722` | Structurally identical preamble to `FUN_08015110`; returns the result of `func_0x0801528c(ram, sram, len, stack_ptr)`. Called in the writer as `uVar3 = func_0x080151e4(puVar1, 0xE000000, 0x6D8)` and `uVar3` is passed onward as the continuation argument — the classic verify-after-write result (0/match vs mismatch pointer convention of SRAM libraries cannot be distinguished further from this packet; recorded as verify, result forwarded). |

None of the three drivers computes any sum, XOR, or CRC over the data; `FUN_08015174` is a verbatim copy loop and the other two delegate to the unrecovered `FUN_0801528c` trampoline.

### 3.3 Serializer / writer: `FUN_0800036c` (`ghidra/decompiled.c:6`)

Step-by-step (line numbers in `ghidra/decompiled.c`):

1. `func_0x08014338()` (line 14) — guard/lock entry. `FUN_08014338` (`:1264`) checks `*piVar2 + _DAT < 2`, adds `+10` to the same global word, zeroes two halfwords, and calls `func_0x080150e0` (BIOS SWI wrapper, `FUN_080150e0:1648` is `software_interrupt(0xB)`). Its mirror `FUN_08014384` (`:1294`) subtracts `10` and writes `0xB600` halfwords. These two bracket the SRAM write as a matched lock/unlock pair (most plausibly sound/interrupt suppression while SRAM timing is altered); neither touches save payload bytes.
2. Header field updates in the RAM struct `puVar1 = _DAT_080003ec` (line 15):
   - `puVar1[0x1B4] = *_DAT_080003f0` (line 16) — copies a global `u32` into struct offset `0x1B4*4 = 0x6D0`.
   - `*(undefined1*)((int)puVar1 + _DAT_080003f8) = *_DAT_080003f4` (line 17) — copies a global byte into a struct byte offset held in an unresolved literal; the matching reader offset is `0x6D4` (see §3.4), so `0x6D4` is the probable offset (`HYPOTHESIS` for the writer side, `CONFIRMED_STATIC` for the reader side).
   - `*puVar1 = _DAT_08000414` (line 25) — stores the magic constant at offset `0x00`, unconditionally, immediately before flushing. This proves the magic is a constant, not a computed checksum: no accumulation over the struct occurs anywhere in the function.
3. The intervening `puVar2` writes (lines 18–24, 27–30) repeatedly write three words through `_DAT_080003fc` and spin while a word's sign bit is set. Through unresolved literals this cannot be resolved definitively; the three-word src/dst/control pattern with a busy-wait is consistent with DMA3 (`0x040000D4/D8/DC`) register pokes used elsewhere by this SDK, but because the literal is unresolved this is recorded as an unresolved DMA-like setup, **not** as the save transfer itself — the actual save transfer is unambiguously the byte loop in `FUN_08015174`.
4. `func_0x08015174(_DAT_080003ec, 0xE000000, 0x6D8)` (line 31) — flush RAM struct → SRAM `0x0E000000`, 1,752 bytes.
5. `uVar3 = func_0x080151e4(puVar1, 0xE000000, 0x6D8)` (line 32) — verify-after-write.
6. `func_0x08014384()` (line 33) — lock release; then the unrecovered jumptable is called with `uVar3` (lines 36), i.e. the verify result selects the next state.

**Callers of `FUN_0800036c`: none in `callgraph.json`, none textual in `decompiled.c`.** It is reached only through the unrecovered dispatch mechanism. No other function in the corpus mutates the RAM save struct before a flush; the only pre-flush mutations that exist anywhere are the three header stores in steps 2 above, performed by the writer itself.

### 3.4 Deserializer / reader: `FUN_08000418` (`ghidra/decompiled.c:45`)

1. `func_0x08015110(0xE000000, _DAT_0800049c, 0x6D8)` (line 54) — read SRAM `0x0E000000` → RAM struct `piVar1`, 1,752 bytes.
2. Magic gate (lines 56–61): `if (*piVar1 != _DAT_080004a0)` — if `u32_le[0x00] != magic`, it seeds `auStack_c[0] = 0` and writes three pointer words through `_DAT_080004a4` (same unresolved three-word DMA-like pattern as the writer). No re-write to SRAM occurs in this branch within the visible code, and no payload field is individually cleared in visible code; the branch is recorded as the invalid/blank-save initialisation path whose full effect is inside the unresolved pointer writes.
3. Tail exports (lines 62–63), executed regardless of the magic branch:
   - `*_DAT_080004ac = piVar1[0x1B4]` — struct `u32` at offset `0x6D0` → global.
   - `*_DAT_080004b0 = (char)piVar1[0x1B5]` — low byte of the `u32` slot at offset `0x1B5*4 = 0x6D4` → global byte. (Ghidra models the struct as `int*`, so the saved field is the byte at `0x6D4`; bytes `0x6D5..0x6D7` are never separately accessed.)
4. Further unresolved three-word pointer writes (lines 64–74), sign-bit busy-wait, then unrecovered jumptable called with `0` (line 77).

**Callers of `FUN_08000418`: none in `callgraph.json`, none textual.** Symmetrically to the writer, only the magic word and the two tail fields are ever extracted from the loaded struct by any code in this corpus. No function in `decompiled.c` reads payload bytes `0x04..0x6CF` from the struct — that is the central limitation of this packet and the reason payload semantics are `UNKNOWN`.

### 3.5 All other caller chains (complete callgraph audit)

Every edge in `ghidra/callgraph.json` (17 edges) plus textual `func_` edges relevant to saves:

| Entry caller | Chain | Relevance to save |
|---|---|---|
| `0x0800036c` (no caller; dispatch entry) | `0x0800036c → 0x08014338 → (SWI 0xB via 0x080150e0)`; `0x0800036c → 0x08015174`; `0x0800036c → 0x080151e4 → 0x0801528c (unrecovered)`; `0x0800036c → 0x08014384` | **The save writer chain** (§3.3). Textual `func_` edges; absent from callgraph.json. |
| `0x08000418` (no caller; dispatch entry) | `0x08000418 → 0x08015110 → 0x0801528c (unrecovered)` | **The save reader chain** (§3.4). |
| `0x08011a64` | `→ 0x0800fb98, 0x0800fc28` (+ textual `0x08011acc`) | Graphics/BG setup (writes `0x06000000` VRAM-derived addresses); not save-related. |
| `0x08012d4c` | `→ 0x08012d28` | PRNG step (`state = state*a + c & mask`, `FUN_08012d28:699`); not save-related. Its seed/state is never written to the save struct by any visible code. |
| `0x08013c7c` | `→ 0x08013134` | Fixed-point multiply helper; not save-related. |
| `0x08013f90` | `→ 0x08013534` | Object/sprite init; not save-related. |
| `0x08013d20` (textual) | `→ 0x080150e0, 0x080140e8, 0x08013f90, 0x0801424c, 0x080143c0` | Game init sequence; does not touch `0x0E000000`. Included because it is the largest textual caller hub; it does **not** call the writer/reader, confirming save flush/load is dispatched elsewhere (unrecovered jumptables). |
| `0x08014438` | `→ 0x0801399c → 0x0801398c`; `→ 0x0801424c → 0x080141a8` | Sprite/animation object management (0x50-byte stride objects); despite operating on RAM structs, none of its addresses is the save struct (no `0x0E000000`, no `0x6D8`). Not save-related. |
| `0x080144ec`, `0x0801452c` | `→ 0x0801399c` | Same object system; not save-related. |
| `0x080143c0` | `→ 0x080140d4 → 0x08015284 (unrecovered)` | Object allocation; not save-related. |

Conclusion of the audit: within the 57 decompiled functions, exactly 5 functions touch SRAM (`0x0800036c`, `0x08000418`, `0x08015110`, `0x08015174`, `0x080151e4`), exactly 2 touch the save record semantically (writer/reader), and **zero** additional callers mutate the in-RAM save struct before flushing. Any gameplay code that fills payload bytes `0x04..0x6CF` is outside this trace-guided corpus (not decompiled here), which bounds the achievable confidence.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

| Offset | Bytes (hex) | ASCII | `u32_le` | Verified in code | Verified in `.sav` |
|---|---|---|---|---|---|
| `0x00` | `c6 66 f0 89` | none (non-printable) | `0x89F066C6` | Yes — writer stores constant `*puVar1 = _DAT_08000414` (`decompiled.c:25`); reader compares `*piVar1 != _DAT_080004a0` (`decompiled.c:56`). The two `_DAT_` literals are unresolved, so code-side verification is structural (store/compare of a constant at offset 0), not a literal value match. | Yes — `cap-01-future-1.sav[0:4] == c666f089`; blank `cap-00` has `ffffffff` there instead. |

No ASCII magic exists (`ascii_magic_strings: []` in the packet profile, confirmed: the only non-zero bytes in the active record are the 4 magic bytes).

### 4.2 Checksum: none — proof and Python verification

Claim: **there is no arithmetic checksum field anywhere in the 1,752-byte record.** Three independent proofs:

1. **Code proof (writer):** `FUN_0800036c` performs exactly three payload-affecting stores before flushing — magic constant at `0x00`, global `u32` at `0x6D0`, global byte at (probably) `0x6D4` — and no loop over the struct. A checksum cannot be computed by code that never reads the payload.
2. **Code proof (drivers):** `FUN_08015174` is a pure copy loop; `FUN_08015110`/`FUN_080151e4` delegate to the unrecovered `FUN_0801528c` trampoline with only (src, dst, len, stack) arguments and no accumulator visible. The reader's only post-load test is the magic equality at `FUN_08000418:56`.
3. **Byte proof:** in `cap-01`, every byte after the magic is `0x00`. Any stored checksum of that payload would have to sit in a zero byte/word, while the computed candidates below are (mostly) non-zero or would force the field to equal a value it does not hold; and the sole non-zero field (offset 0) is provably the constant magic (§3.3 step 2), not data-derived — on a zeroed payload a data-derived field changing would still have to be produced by a loop that does not exist.

Integrity actually used: **magic equality on load + verify-after-write byte comparison on save** (`FUN_080151e4`, result forwarded to the state dispatcher). This detects a blank/corrupt header and a failed SRAM write; it does **not** detect in-place payload corruption after a successful write. Fuzzing (§6) exploits exactly this.

Python verification (run in this workspace against the real binaries):

```text
$ python3 verify.py   # logic reproduced inline during analysis
cap-00-future-0.sav 32768 sha256=2d864c0b789a43214eee8524d3182075125e5ca2cd527f3582ec87ffd94076bc  all bytes == 0xFF: True
cap-01-future-1.sav 32768 sha256=f120c297b572811fc4f635cc09c7e38a44c1a69148fbd419b5ff635c70a08674
cap-01[0x6D8:] all 0xFF: True
non-zero bytes in cap-01[0:0x6D8]: 4  -> [(0x0,0xc6),(0x1,0x66),(0x2,0xf0),(0x3,0x89)]
stored u32_le @0x00 = 0x89f066c6
sum8   [0x04:0x6D8]        = 0x00        vs stored byte @0x00 0xc6  match=False
sum16  [0x04:0x6D8]        = 0x0000      vs stored u16_le @0x00 0x66c6 match=False
xor8   [0x04:0x6D8]        = 0x00        match=False
crc32  [0x04:0x6D8]        = 0xc1639373  vs stored u32_le @0x00 0x89f066c6 match=False
crc32  [0x00 zeroed + rest]= 0x05281c85  match=False
crc16-modbus [0x04:0x6D8]  = 0x0b85      match=False (no stored candidate field is non-zero)
sum of u32 words [0x04:]   = 0x00000000  (all payload words are zero; no non-zero stored slot exists for it)
```

Interpretation: the `match=False` rows are the expected, correct outcome — they falsify the checksum hypothesis for every standard algorithm over every plausible covered range, while the magic hypothesis is confirmed by the writer's unconditional constant store. In `save-format.json` this is recorded as a single `checksums[]` entry with `algorithm: "unknown"`, `name: "none_found_verify_after_write_only"`, and the falsified candidates documented in `formula_detail`; no checksum repair is required by any fuzzing target.

## 5. Complete Field Map Table

RAM Mirror Addr is `null` for every field: the struct base is the unresolved literal `_DAT_080003ec`/`_DAT_0800049c` in this decompilation and no concrete `0x02xxxxxx`/`0x03xxxxxx` value can be honestly stated. Writers/Readers use function addresses. Observed values are from `cap-01-future-1.sav` (`cap-00` is all `0xFF`, including at these offsets).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x000` | 4 | `u32_le` magic | null (unresolved `_DAT_080003ec`) | `0x0800036c` (no callers) | `0x08000418` (magic compare) | `c6 66 f0 89` = `0x89F066C6` | CONFIRMED_VERIFIED | Writer stores constant `*puVar1 = _DAT_08000414` (`decompiled.c:25`) before `FUN_08015174` flush; reader gates on `*piVar1 != _DAT_080004a0` (`decompiled.c:56`); bytes verified in `cap-01`. |
| `0x004` | 1740 (`0x6CC`) | `bytes` (payload, internal layout unknown) | null | None in corpus (writer `0x0800036c` only flushes it) | None in corpus (reader `0x08000418` only loads it) | All `0x00` (1,740 bytes) | UNKNOWN | Copied verbatim RAM↔SRAM by `0x08015174`/`0x08015110` with length `0x6D8`; no decompiled function accesses any sub-offset, and the sole sample is zero-filled, so no sub-field is asserted. |
| `0x6D0` | 4 | `u32_le` | null | `0x0800036c` | `0x08000418` | `00 00 00 00` | CONFIRMED_STATIC | Writer: `puVar1[0x1B4] = *_DAT_080003f0` (global→struct, `decompiled.c:16`); reader: `*_DAT_080004ac = piVar1[0x1B4]` (struct→global, `decompiled.c:62`); `0x1B4*4 = 0x6D0`. Semantics (counter vs settings) unknown; never incremented in visible code. |
| `0x6D4` | 1 | `u8` | null | `0x0800036c` (probable) | `0x08000418` | `00` | CONFIRMED_STATIC | Reader: `*_DAT_080004b0 = (char)piVar1[0x1B5]` (`decompiled.c:63`), `0x1B5*4 = 0x6D4`, cast to char = byte at `0x6D4`. Writer byte store at line 17 uses an unresolved offset literal (`_DAT_080003f8`); identity with `0x6D4` is inferred from the mirrored reader side. |
| `0x6D5` | 3 | `bytes` (tail padding / unused high bytes of the `0x6D4` word slot) | null | None (flushed as part of record) | None | `00 00 00` | HYPOTHESIS | Never separately accessed; Ghidra's `int*` view touches `0x6D4` only as a full word whose low byte is used. Treated as reserved/padding pending a progressed sample. |
| `0x6D8` | 31016 (`0x7928`) | `bytes` (unused SRAM space) | null | None | None | All `0xFF` | CONFIRMED_VERIFIED | Outside the `0x6D8`-length transfer in all three driver calls; verified `0xFF` in `cap-01` and constituting the whole of blank `cap-00`. No second slot/copy exists here. |

Field-count honesty note: this table maps **every** byte of the 32,768-byte image (4 + 1740 + 4 + 1 + 3 + 31016 = 32,768). The dominant entry is necessarily the unmapped payload: inventing unit/score sub-fields for an all-zero, freshly initialised record with no accessing code would violate the clean-room rules.

## 6. Save Fuzzing & Counterfactual Verification Plan

Prerequisites: use copies of `cap-01-future-1.sav`; **no checksum repair is needed for any target** (no checksum exists — §4). There are no paired `.ss` save states in this packet (`states/` is empty), so each test is: patch the `.sav`, cold-boot the ROM with that SRAM image, and observe (a) whether the magic gate accepts the record, (b) the RAM struct after `FUN_08000418` runs, and (c) visible UI/gameplay change. A progressed save (any payload byte non-zero) should be captured first if obtainable, because on the current all-zero payload most payload mutations are only detectable in RAM, not on screen.

| # | Offset | Size | Mutation | Checksum repair | Predicted effect |
|---|---|---|---|---|---|
| F1 | `0x000` | 4 | Flip one bit (`c6`→`c7`) | None | Reader magic compare (`FUN_08000418:56`) fails → initialisation branch taken; game boots as blank/new save. Proves magic is the sole load gate. Control: unpatched `cap-01` must be accepted. |
| F2 | `0x000` | 4 | Set to `FF FF FF FF` (blank value) | None | Same rejection as F1, distinguishing "erased" from "corrupt" only if the initialisation branch behaves differently than in F1; any difference localises blank-vs-corrupt handling in the unresolved pointer writes at `FUN_08000418:58-60`. |
| F3 | `0x004` | 1 | Set first payload byte to `0x01`, magic left intact | None (none exists) | Record still loads (no checksum to reject it) and RAM struct byte `+0x04` becomes `0x01` after `FUN_08015110`. If any UI/progress element changes, this byte is live; if nothing changes across a sweep, payload mapping requires a progressed baseline. Sweep `0x04..0x6CF` in a second pass, one byte at a time, diffing RAM. |
| F4 | `0x6D0` | 4 | Set to `01 00 00 00` | None | Loaded value is exported to the global at `*_DAT_080004ac` (`FUN_08000418:62`). Watch that global/RAM after load: if gameplay state (e.g. a counter/settings value) follows it, `0x6D0` semantics are identified; on re-save via `FUN_0800036c`, struct `0x6D0` is overwritten from the global (line 16), so a hand-patched value survives only if the global itself is what the patch effectively set at load. |
| F5 | `0x6D4` | 1 | Set to `0x01` (and separately `0xFF`) | None | Exported as a byte to `*_DAT_080004b0` (`FUN_08000418:63`). Observe the consuming global; candidate flag/settings byte. On re-save the writer's byte store (line 17) restores it from its source global. |
| F6 | `0x6D5` | 3 | Set `0x6D5..0x6D7` to `AA BB CC` | None | Predicted **no effect** (never read) and, critically, predicted to be preserved verbatim on re-save only if the RAM struct's high bytes are untouched by the writer's byte store; if a re-save zeroes/changes them, the writer writes the full word at `0x6D4`. Falsifies or confirms the padding hypothesis. |
| F7 | `0x6D8` | 16 | Write non-`FF` bytes at `0x6D8..0x6E7` | None | Predicted no effect on load (outside transfer length) and no overwrite on save. Any change implies a second data region outside the `0x6D8` record — would falsify the single-record geometry. |
| F8 | whole record | 1752 | Swap in `cap-00` (all `FF`) after a progressed session, then trigger a save | None | Writer must re-emit magic + current globals at `0x00/0x6D0/0x6D4` and flush; post-save file diff vs `cap-01` at payload offsets then maps exactly which payload bytes gameplay had set in RAM — the cheapest route to a real payload field map. |
| F9 | `0x000` | 4 | Keep magic, zero the entire payload (reproduce `cap-01` synthetically from a progressed save) | None | If the game still treats the save as valid-but-empty progress, payload carries all progress semantics and the header carries none beyond magic+tail globals; if it errors, some payload byte is a validity flag — binary-search by halves. |

Negative control for the whole plan: every mutation above keeps the record length at 1,752 bytes within a 32,768-byte image; truncating or extending the `.sav` file tests the emulator, not the game, and is excluded.

## Open Questions

1. What are the resolved values of `_DAT_080003ec`, `_DAT_0800049c`, `_DAT_08000414`, `_DAT_080004a0`, `_DAT_080003f0`, `_DAT_080003f4`, `_DAT_080003f8` (RAM struct base, magic literal confirmation, tail-field globals and writer byte offset)?
2. What gameplay code (outside the 57-function corpus) fills payload bytes `0x04..0x6CF` in RAM before `FUN_0800036c` flushes them? A progressed (non-zero payload) `.sav` sample is required to map any sub-field.
3. Is the `u32` at `0x6D0` a generation counter, play-time, settings word, or identifier? It is copied, never incremented, in visible code.
4. What is the byte at `0x6D4` (flag/settings?) and are `0x6D5..0x6D7` truly unused?
5. Which state-machine states invoke `FUN_0800036c`/`FUN_08000418` through the unrecovered jumptables at `0x080003ea`/`0x08000498`, and what does the verify result `uVar3` from `FUN_080151e4` select on failure?
6. What do the unresolved three-word pointer writes (DMA-like setup) in both seed functions configure, and does the reader's magic-failure branch erase or merely ignore the SRAM record?
