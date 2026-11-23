> **[← Back to Penny Racers](Penny-Racers)** · **[Save Data Index](Save-Data)** · Release Key: `AQAP-r0-82bac8cd9baff990` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/penny-racers/penny-racers.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/penny-racers/save-format.json) (`gbakit-save-research/1`).

# Penny Racers (Europe) — Clean-Room GBA Save Format Report

Release key `AQAP-r0-82bac8cd9baff990` · Game code `AQAP` / header family `AQA` · ROM SHA-256 `82bac8cd9baff990dae7e18040906a214d6be5da63a28f9fe79b52319731ff48` · Community `comm-011`

All findings derive only from this workspace: `saves/*.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (91 functions), `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, and standard GBA hardware addresses. No third-party game-specific source was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven (code + `.sav` bytes agree):

- The save medium is **SRAM**: the only full save writer flushes EWRAM `0x02000000` to `0x0E000000` (SRAM base) in FUN_0802b904 in decompiled.c. No Flash `0x5555/0x2AAA` command sequence, no EEPROM/DMA3 (`0x040000D4`) serial path, and no SDK save tag exists in the corpus.
- There is **one** save image, **11,272 bytes (`0x2C08`)**, at SRAM offset 0. No slot, mirror, or backup copy exists. Bytes `0x2C08–0x7FFF` of the 32 KiB file are untouched `0xFF` in both samples.
- The populated sample `cap-01-future-1.sav` is, byte for byte, the output of the factory-initialisation writer `FUN_0802b904`: header flag, `0x6D` empty-text sentinels, and all three record tables match its loops exactly (Section 5).
- There is **no checksum** (sum/XOR/CRC/complement) over save data anywhere in the corpus, and brute-force computation finds no stored checksum in the `.sav` (Section 4). Integrity is a 20-byte header compare plus field-range validation on load, and a write-with-verify retry (×3) on store.
- `cap-00-future-0.sav` is **not a save**: all 32,768 bytes are `0xFF` (erased SRAM). The corpus therefore contains exactly one populated sample, in factory-fresh state.

Open / static-only:

- Ghidra did not resolve many literal-pool `_DAT_*`/`uRam*` globals to constants. The absolute SRAM offsets of the validator's u16/u32 fields and of the `0–5` saved index are therefore **UNKNOWN**, not guessed (Section 5, last two rows).
- The exact flush-length literal (`_DAT_0802badc`) is unresolved; `0x2C08` is proven by the `0xFF` boundary in the `.sav`, not by the literal.
- Three validator/helper functions (`FUN_0802be98`, `FUN_08026254`, `FUN_08032a7c`) are called but not among the 91 decompiled functions.
- Semantics of the three tables (what game entity each record is) cannot be determined from one factory-fresh sample with no gameplay-mutated counterpart. Field names below are structural.
- `states/` is empty and the PACKET cold-reload probe errored (`No bounded save payload`), so no reload behaviour was observed. Section 6 is a plan, not results.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM 256K (32 KiB file) | Flush target `0x0E000000` at decompiled.c:1352; PACKET `SRAM 256K` |
| File size | 32,768 bytes, both samples | `ls`/Python `len()`; SHA-256 `bb684be3…` (cap-01), `2d864c0b…` (cap-00) |
| Fill / erased byte | `0xFF` | cap-00 is 32,768 × `0xFF`; cap-01 tail is `0xFF` |
| SDK save tags | none | PACKET: `none detected`; no tag string in any function |
| Written image size | 11,272 bytes (`0x2C08`) | cap-01: `0x2C08–0x7FFF` all `0xFF`, `0x2268–0x2C07` all `0x00` (flushed zeros) |
| Slots / copies | 1 (offset 0 only) | Only one flush call site; no second base address anywhere |
| Mirroring / backup | none found | No duplicate table geometry at any other offset (Python stride scans, Section 5) |
| Generation / sequence counter | none found | Header u32s are 0 in the populated sample; no incrementing writer exists in the corpus. Byte `0x0A = 1` is a flag set once by the factory writer, not a counter (no other writer touches it) |
| Selection rule | Validity gate, not slot selection | `FUN_0802b7ec` returns 0 = valid, 1 = header mismatch, 2 = field-range failure; callers treat non-zero as "no save / use defaults" (decompiled.c:1447, decompiled.c:698) |

Active spans in cap-01 (non-`0xFF`): `0x0000–0x01B`, `0x01D–0x673`, then the repeating Table A/B/C patterns detailed in Section 5, ending at `0x2C07`. This matches the PACKET profile (267 mutated ranges vs. blank, 10,429 bytes) exactly: the PACKET diff is blank-vs-factory-initialised, not two gameplay states. Its "candidate checksum spans" (e.g. `0x675`, `0x68D`, …) are the `+9 = 0x00` bytes of Table A records — record padding, not checksums (Section 4).

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O driver

All SRAM access goes through three small drivers. Each first sets a WAITCNT-style register (`*_DAT = *_DAT & mask | 3`, the SRAM wait-state setting) — Ghidra renders the register as an unresolved `_DAT_*` global in every case.

| Function | Role | Proof |
|---|---|---|
| `FUN_08032964` (`0x08032964`) | SRAM **write**: byte-by-byte copy `src → dst`, `len` bytes | decompiled.c:2681 |
| `FUN_080329d4` (`0x080329d4`) | **Verify**: copies via a stack buffer through unrecovered `FUN_08032a7c`, returns compare status | decompiled.c:2703 |
| `FUN_08032900` (`0x08032900`) | SRAM **read**: `(src, dst, len)`, same stack-buffer core as verify | decompiled.c:2651 |
| `FUN_08032a38` (`0x08032a38`) | **Write-with-verify wrapper**: up to 3 attempts of write+verify, returns verify status | decompiled.c:2731 |
| `FUN_080328b4` (`0x080328b4`) | BIOS SWI `0x0B` (CpuSet) wrapper; clears/fills RAM. **Not** a save routine | decompiled.c:2599 |
| `FUN_08029140` (`0x08029140`) | `0xFF`-terminated string copy (writes the `0xFF` terminator) | decompiled.c:1124 |

Negative results, checked explicitly: no function writes the Flash unlock addresses `0x0E005555/0x0E002AAA`; no function programs DMA3 (`0x040000D4`) toward `0x0D000000` (EEPROM); `FUN_08032aac`/`FUN_08032b88` are signed divide/remainder helpers — `FUN_08032b88` is mis-seeded as an MMIO candidate in `save_related_functions.c` and is **not** a checksum or save function.

### 3.2 The writer: `FUN_0802b904` (factory init + only full flush)

Read line-by-line at decompiled.c:1246. It has **no callers** in `callgraph.json`; like most top-level functions here it is reached through an `UNRECOVERED_JUMPTABLE` dispatch (most plausibly the `FUN_0802f7a4` state machine), so its trigger is inferred, not proven: first boot / save initialisation.

Sequence, with the in-RAM struct at `0x02000000` (EWRAM), SRAM offsets identical to RAM offsets:

1. `FUN_080328b4(&zero, 0x02000000, _DAT_0802baa8)` — CpuSet-clear the whole struct (length literal unresolved).
2. `*(u8*)0x0200000A = 1`; bytes `0x02000014–0x0200001B = 0x6D` (8×, written descending); `*(u8*)0x0200001C = 0xFF`.
3. Table A: 50 records, stride `0x18`, base `_DAT_0802baac + 0x02000000` (= file `0x66C`). Per record: `+0..7 = 0x6D`, `+8 = 0xFF`, `+9 = 0`, `+0xB..0x14 = 0xFF`; then `+0..` overwritten by a `0xFF`-terminated ROM string (source stride `0x14`, max 9 chars, stop at `0xFF`).
4. Table B: 50 records, stride `0x20`. Per record, from a ROM table (stride 4 words): word0 → u32 in RAM, word1 → string copied by `FUN_08029140` to `0x02000C00 + i*0x20`, word2 → u32, word3 → string to `0x02000C10 + i*0x20`.
5. Table C: 32 records, stride `0x78`, base `_DAT_0802bac0 + 0x02000000` (= file `0x1368`). Per record: u32 `= 0xFFFFFFFF`, u16 `= 0`, 14 bytes `0x6D`, one `0xFF` byte, 64 bytes `0x6D`, one `0xFF` byte.
6. One final u32 `= 0` at an unresolved offset in the tail region.
7. `FUN_08032a38(0x02000000, 0x0E000000, _DAT_0802badc)` — the single flush to SRAM, with verify-retry.

Every byte pattern above was matched against cap-01 (Section 5). cap-01 contains **no** mutation beyond this function's output that any other corpus function could have produced — there is no other full-save writer. Later saves of mutated state, if the game makes them, must reuse `FUN_08032a38` from code outside the trace-guided 91-function corpus, or re-enter this function; that is an open question, stated as such.

### 3.3 The validator / load gate: `FUN_0802b7ec`

At decompiled.c:1181. Also pre-extracted in `save_related_functions.c` — note that file's seed set (3 functions) misses most of the chain below; the full corpus was used instead.

1. `FUN_08032900(_DAT_0802b884, buf, 0x18)` reads 24 bytes; the first **20 bytes** are compared byte-by-byte against a ROM template at `_DAT_0802b888`. Any mismatch → return **1**.
2. Unrecovered `FUN_0802be98(buf2)` fills a second buffer; checks: two bytes `< 0x32` (50), and seven successive bytes classified by unrecovered `FUN_08026254` must return exactly `0, 3, 4, 5, 6, 7, 8`. Failure → return **2**.
3. Reads a u16 (must be `< 0x2F`, i.e. ≤ 46 — consistent with a Table A index into 50 records), then a u32 at `uRam0802b8b4`; if the u32 is negative or above `iRam0802b8d8`, it is clamped to `0`/the max and **written back** with `FUN_08032a38(&val, base, 4)`. This is the only in-place SRAM patch outside the factory flush.
4. All pass → return **0**.

### 3.4 Reader: `FUN_0802bf6c`

At decompiled.c:1366: reads a u16 via `FUN_08032900(_DAT_0802bf94, buf, 2)`; if `> 5` the local copy is set to 0; returns the value. A saved index with 6 legal values. Its SRAM offset is unresolved (UNKNOWN).

### 3.5 All callers, how each was mapped, and RAM mutation per caller

Mapping method: `callgraph.json` was read in full, then every `func_0x…`/`FUN_…` call site in `decompiled.c` was grepped for the driver addresses (`08032900/08032964/080329d4/08032a38/0802b7ec/0802bf6c/0802b904`). The graph and the source disagree in places (the graph lists no callers for `FUN_08025e44/FUN_08025e78`, yet `FUN_0802239c` calls them via `func_` aliases at decompiled.c:750); where they disagree, the source call site is cited and the discrepancy noted.

| Caller | Chain | Trigger / context | How mapped | Mutates in-RAM save struct? |
|---|---|---|---|---|
| `FUN_0802f7a4` (`0x0802f7a4`) | → `FUN_0802b7ec` → `FUN_08032900` | Main dispatcher. `param1==1` → validator; non-zero result takes the no-save branch, zero continues into load/setup (`FUN_08000aac`, `FUN_0801fe28`, …) at decompiled.c:1447 | `callgraph.json` callees of `0x0802f7a4` + source read decompiled.c:1414 | No direct SRAM write; only via validator's 4-byte clamp write-back |
| `FUN_0802239c` (`0x0802239c`) | → `FUN_0802b7ec`, → `FUN_08032900` (×3), → `FUN_08025e44/78` | Scene/setup. If `*(param1+0x28)==0`, `*(s16*)(param1+0x1E)==0x21` and validator==0: reads 8 bytes from a fixed SRAM pointer into `param2+6`. Else if `param3==0`: fills `param2+6..` with `0x6D`, a `0xFF` byte, u16 `0x2F` (defaults). If `*(param1+0x28)!=0`: reads a u32 index, then 8 bytes at `index*0x18 + TableA_base` (decompiled.c:694) | Source call sites; graph lists only `0x08000840/0x08000aac` as callees, so the SRAM reads are **not** in the graph | No. It fills a caller-supplied struct (`param2`), never the `0x02000000` save struct, and never flushes |
| `FUN_08025e44` (`0x08025e44`) | → `FUN_0802bf6c` → `FUN_08032900` | Uses saved u16 (0–5) × `0x40` as a ROM/RAM table offset (decompiled.c:893) | Source; called from `FUN_0802239c` at decompiled.c:750 despite graph showing no callers | No (read-only) |
| `FUN_08025e78` (`0x08025e78`) | → `FUN_0802bf6c` → `FUN_08032900` | Same index × `0x20` (decompiled.c:916) | Source; called at decompiled.c:751 | No (read-only) |
| `FUN_0802b904` (`0x0802b904`) | → `FUN_080328b4`, `FUN_08029140`, `FUN_08032a38` → `FUN_08032964`+`FUN_080329d4` | Factory init / first-boot (Section 3.2) | Source decompiled.c:1246; no callers in graph (jumptable entry) | **Yes — the only one.** Builds the entire `0x02000000` struct (header flag/name, Tables A/B/C, tail u32=0) then flushes it |
| `FUN_0802b7ec` (`0x0802b7ec`) | → `FUN_08032900` (×3), `FUN_08032a38` (4-byte patch) | Load gate (Section 3.3) | Source + graph (callers `0x0802f7a4`, and `FUN_0802239c` via `func_` alias) | Only the clamped-u32 write-back (4 bytes, SRAM-side) |

No other function in the 91-function corpus calls any save driver. In particular there is **no** gameplay-mutation → flush caller chain in the corpus: nobody modifies fields of the `0x02000000` struct and re-saves. That absence is a corpus limit (trace-guided subset, unrecovered jumptables), and is reported as an open question rather than filled in.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic

No ASCII magic exists (PACKET: `ascii_magic_strings: []`; confirmed by Python scan — the only repeated non-zero strings are `0x6D`/`0xFF` sentinel runs and encoded, non-ASCII table text).

The one candidate signature is the **20-byte header block** at offset 0, compared byte-by-byte against a ROM template by `FUN_0802b7ec` (decompiled.c:1202):

```
offset 0x00, 20 bytes in cap-01: 00 00 00 00 00 00 00 00 00 00 01 00 00 00 00 00 00 00 00 00
```

Honesty note: the ROM template bytes (`_DAT_0802b888`) are not in the workspace, so it cannot be proven that the template equals these 20 bytes — only that (a) the code compares 20 bytes read from SRAM against ROM, and (b) these are the 20 bytes a factory-written, presumably valid save carries. `verified_in_code` is therefore `false` in the JSON for the signature itself; the compare's existence is `CONFIRMED_STATIC`.

### Checksum: none — with Python verification

No loop in the corpus sums, XORs, CRCs, or complements save bytes. The PACKET "candidate checksum spans" are Table A `+9 = 0x00` record bytes (Section 5), each sitting between a `0xFF` terminator and `0xFF` padding — structural, not arithmetic.

Integrity actually used:

1. **Write-verify-retry** — `FUN_08032a38`: write (`FUN_08032964`), verify (`FUN_080329d4`), up to 3 attempts, return verify status (decompiled.c:2731).
2. **Load validation** — 20-byte header compare + range checks (`FUN_0802b7ec`, Section 3.3).

Python verification run against the real files (this session, `python3` over `saves/*.sav`):

```
cap-01-future-1.sav 0,0x2c08): sum8=0x0e sum16=0x0b0e sum32=0x00080b0e xor8=0xb2 crc16=0xf30a crc32=0x0e4a5471
cap-00-future-0.sav [0,0x2c08): sum8=0xf8 sum16=0xdbf8 sum32=0x002bdbf8 xor8=0x00 crc16=0x799d crc32=0x19f184cd
cap-01 sub-ranges: [0,0x2268) sum16=0x0b0e crc32=0xde968d2c · [0,0x1368) sum16=0x250e crc32=0xad1a0d19
stored-value search: none of the above values (as u16_le/u32_le) occurs anywhere in either file → match=false for every candidate
```

Conclusion: any tool that "repairs the checksum" after editing this save is repairing something that does not exist. Edits need no integrity fix-up; the only gates are the header compare and the validator's range checks.

## 5. Complete Field Map Table

RAM mirror = SRAM offset + `0x02000000` in EWRAM during `FUN_0802b904`, except where noted. All offsets hex. Confidence key: `CONFIRMED_VERIFIED` = code and `.sav` bytes both prove it; `CONFIRMED_STATIC` = code only (or byte pattern with unresolved literal); `HYPOTHESIS`; `UNKNOWN`.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| 0x0000 | 10 | bytes | 0x02000000 | 0x0802b904 (CpuSet clear) | 0x0802b7ec (header compare) | cap-01: `00`×10; cap-00: `FF`×10 | CONFIRMED_STATIC | Cleared in [decompiled.c:1263; inside the 0x18-read/0x14-compare block, decompiled.c:1202 |
| 0x000A | 1 | u8 | 0x0200000A | 0x0802b904 | 0x0802b7ec (as part of header) | cap-01: `01`; cap-00: `FF` | CONFIRMED_VERIFIED | `uRam0200000a = 1` at decompiled.c:1264 and `sav[0x0A]==0x01`. Semantics (valid/version flag) unproven |
| 0x000B | 9 | bytes | 0x0200000B | 0x0802b904 (clear) | 0x0802b7ec (header compare) | cap-01: `00`×9 | CONFIRMED_STATIC | Rest of the compared 20-byte header |
| 0x0014 | 8 | bytes (encoded text) | 0x02000014 | 0x0802b904 | — | cap-01: `6D`×8 | CONFIRMED_VERIFIED | Written descending from `0x0200001B` at decompiled.c:1265; `0x6D` = empty-text sentinel, `0xFF` = terminator (cf. `FUN_08029140`) |
| 0x001C | 1 | u8 | 0x0200001C | 0x0802b904 | — | `FF` | CONFIRMED_STATIC | `uRam0200001c = 0xff` at decompiled.c:1274; indistinguishable from erased fill |
| 0x001D | 0x64F (1615) | bytes | 0x0200001D | 0x0802b904 (clear) | — | cap-01: `00`×1615 | HYPOTHESIS | Zero region between header and Table A; no resolved accessor in corpus. Presumed other global fields, all zero in a factory sample |
| 0x066C | 0x4B0 (1200) = 50 × 24 | bytes (records) | 0x0200066C | 0x0802b904 | 0x0802239c, 0x0802b7ec (index bound) | rec0: `1b 24 26 28 35 40 01 6d ff 00 00 ff×10 00 00 00`; rec48: `0d 35 2a 31 10 38 31 35 ff 00 00 …` | CONFIRMED_VERIFIED | Layout from decompiled.c:1275: `+0..7` text (ROM string, `0xFF`-term., max 9), `+8=FF`, `+9=00`, `+0xB..0x14=FF`, `+0x15..17=00`. Indexed read `index*0x18+base`, 8 bytes, at decompiled.c:713; validator index `<0x2F` |
| 0x0B1C | 0xE0 (224) | bytes | 0x02000B1C | 0x0802b904 (clear) | — | `00`×224 | CONFIRMED_STATIC | Padding: Table A end `0x66C+50*0x18=0xB1C` to Table B first u32 |
| 0x0BFC | 0x640 (1600) = 50 × 32 | bytes (records) | 0x02000BFC | 0x0802b904 (via 0x08029140) | — | rec0: u32@0xBFC`=1800`, str@0xC00`=`1d 0a 14 0a 1b 0a ff`, u32@0xC0C`=9600`, str@0xC10 same | CONFIRMED_VERIFIED | decompiled.c:1311: per record two u32 (ROM words 0,2) each immediately preceding a `0xFF`-terminated string (ROM words 1,3) at `0x02000C00/0x02000C10 + i*0x20`. u32 semantics (time/price/score-like) unproven |
| 0x123C | 0x12C (300) | bytes | 0x0200123C | 0x0802b904 (clear) | — | `00`×300 | CONFIRMED_STATIC | Padding between Table B end and Table C base |
| 0x1368 | 0xF00 (3840) = 32 × 120 | bytes (records) | 0x02001368 | 0x0802b904 | — | every rec: u32@+0`=FFFFFFFF`, u16@+4`=0`, `+0x28..0x35=6D×14`, `+0x36=FF`, `+0x37..0x76=6D×64`, `+0x77=FF` | CONFIRMED_VERIFIED | decompiled.c:1326: 32 × stride `0x78`, u32=-1, u16=0, 14×`0x6D`, `0xFF`, 64×`0x6D`, `0xFF` (sub-offsets matched to the `.sav` pattern; Ghidra `_DAT` bases unresolved). Two `0xFF`-terminated empty-text fields of 14 and 64 chars |
| 0x2268 | 0x9A0 (2464) | bytes | 0x02002268 | 0x0802b904 (clear + final u32=0) | — | `00`×2464 | CONFIRMED_STATIC | Flushed zero tail; contains the final `u32=0` of decompiled.c:1351 at an unresolved offset. Its all-zero extent to `0x2C07` is what proves the flush length |
| 0x2C08 | 0x53F8 (21496) | bytes (erased) | — | — | — | `FF`×21496 (both files; cap-00 is `FF` everywhere) | CONFIRMED_VERIFIED | Never written by any identified writer |
| UNKNOWN | 2 | u16_le | UNKNOWN | — (clamped on load if needed) | 0x0802b7ec | cannot locate in `.sav` | UNKNOWN | Validator reads u16, requires `<0x2F`, and a sibling u32 clamped/written back (decompiled.c:1219). SRAM pointer is an unresolved `uRam*` global — offset deliberately not guessed. Plausibly, not provably, the index `FUN_0802239c` reads at decompiled.c:713 |
| UNKNOWN | 2 | u16_le | UNKNOWN | — | 0x0802bf6c ← 0x08025e44, 0x08025e78 | cannot locate in `.sav` | UNKNOWN | Saved index 0–5 (`>5`→0), scaled ×`0x40`/×`0x20` by callers (decompiled.c:1366). Pointer `_DAT_0802bf94` unresolved |

Text encoding note: table strings are **not ASCII**. Bytes such as `1B 24 26 28 35 40` and the `01..09 / 01 00 / 01 01…` sequences in Table A `+6/+7` are consistent with a custom font/tile index encoding terminated by `0xFF` with `0x6D` as the blank glyph, but no font table is in the workspace, so no transcription is offered.

## 6. Save Fuzzing & Counterfactual Verification Plan

Prerequisite: no paired `.ss` states exist in this workspace, so step 0 is to create one: boot the ROM with cap-01 loaded, save an emulator state at a stable menu, and use "reload state + replace `.sav`" as the harness for every case below. **No case requires checksum repair** — there is no checksum (Section 4). Restore the original `.sav` after each case.

| # | Mutation | Predicted observable (code-derived) | What it proves / falsifies |
|---|---|---|---|
| 1 | Bit-flip at `0x0005` (inside compared header) | `FUN_0802b7ec` returns 1 → game takes no-save/default path (new-game prompts, factory tables) | Confirms the 20-byte header compare and its offset-0 base |
| 2 | `0x000A`: `01→00`, then `01→02` | Same rejection as #1 if the flag byte is part of the ROM template; acceptance would mean the template itself has a wildcard/different value there | Pins whether byte `0x0A` is signature or mutable flag |
| 3 | `0x001C`: `FF→00` (byte 28, past the 24-byte read / 20-byte compare) | Save still validates | Discriminates compare length `0x14` vs read length `0x18` |
| 4 | Table A rec0 `+6/+7` (`0x672`): `01 6D → 09 09` | Entry 0's displayed text/value (via the `FUN_0802239c` indexed read) changes; no load failure | Confirms Table A is live data, not dead template |
| 5 | Table A rec0 `+8` (`0x674`): `FF→00` | String copy/display overruns into `+9..` (garbled/extended entry) if `0xFF` is the terminator | Tests the `FUN_08029140` terminator model |
| 6 | Table B rec0 u32 @ `0x0BFC`: `1800 → 999999` | The numeric value paired with rec0's strings changes in UI (time/price/score-like); no integrity failure | Confirms u32 is displayed data and re-confirms absence of checksum |
| 7 | Table C rec0: u16@`+4` `0→FFFF`; separately u32@`+0` `FFFFFFFF→0` | Record 0 appears/disappears/resets in whatever list Table C feeds, if `+0/+4` are active/valid flags | Tests the flag hypothesis for Table C header words |
| 8 | Truncate file to `0x2C08`; separately zero-fill `0x2268–0x2C07` → `FF` | Truncation: no behavioural change expected. `FF` tail: if the game re-flushes, tail returns to `00`; if it reads tail fields, behaviour changes | Tests flush-length `0x2C08` and whether the zero tail is read |
| 9 | Copy cap-01 over cap-00's identity (blank → populated) and vice versa | Blank: validator path must fail (header is `FF`×20) → factory init re-runs (`FUN_0802b904` output should regenerate a cap-01-identical file) | End-to-end test of the whole model: erased SRAM → `FUN_0802b904` → byte-identical cap-01 is the strongest available confirmation |
| 10 | Corrupt one Table A record's `+0..5` to `FF FF FF FF FF FF` | Only that entry blanks/resets on read; validator still returns 0 (it does not check Table A contents beyond the index bound) | Shows validation scope is header+indices only |

RAM-side predictions to watch while fuzzing (EWRAM mirror `0x02000000`): after a successful load, the struct at `0x02000000+offset` should equal the `.sav` bytes at `offset`; after case 1/2 rejection, watch `0x0200000A` and Tables A–C being rebuilt to factory values before any re-flush.

### Appendix: Method & Reproducibility

- Read `PACKET.md`, `save_related_functions.c`, `hexdump_and_diffs.txt`, and `callgraph.json` in full; read `decompiled.c` in full for every save-chain function (`0x0802b904`, `0x0802b7ec`, `0x0802bf6c`, `0x0802239c`, `0x08025e44`, `0x08025e78`, `0x0802f7a4`, `0x08029140`, `0x08032900`, `0x08032964`, `0x080329d4`, `0x08032a38`, `0x080328b4`).
- Python (this session) computed: file hashes/sizes, non-`0xFF` ranges, `0x6D`-run census (1×8, 9×1, 32×14, 32×64 — matching the header + Table A terminators + Table C fields), stride scans confirming Table A base `0x66C`/stride `0x18`/count 50, Table B base `0xBFC`/stride `0x20`/count 50, Table C base `0x1368`/stride `0x78`/count 32, the `0x2C08` flush boundary, and the checksum brute-force of Section 4.
- Machine-readable companion: `save-format.json` (`gbakit-save-research/1`, validated with `python3 -m json.tool`). Its `open_questions` lists every unresolved literal and missing function named above.
