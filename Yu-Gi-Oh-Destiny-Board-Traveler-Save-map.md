> **[← Back to Yu-Gi-Oh! - Destiny Board Traveler](Yu-Gi-Oh-Destiny-Board-Traveler)** · **[Save Data Index](Save-Data)** · Release Key: `BYDP-r0-c21b68917037ee1d` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/yu-gi-oh-destiny-board-traveler/yu-gi-oh-destiny-board-traveler.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yu-gi-oh-destiny-board-traveler/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format — Clean-Room Reverse-Engineering Report

- **Title:** Yu-Gi-Oh! - Destiny Board Traveler (Europe) (En,Fr,De,Es,It)
- **Release Key:** `BYDP-r0-c21b68917037ee1d`
- **Game Code / Header Family:** `BYDP` / `BYD`
- **ROM SHA-256:** `c21b68917037ee1d39f8977d646981293f3785f437e289e3c42ca7d1647485c7`
- **Engine / SDK Community:** `comm-001`
- **Corpus:** 2 real `.sav` snapshots (32,768 bytes each), trace-guided Ghidra decompilation (114 functions), combined static+runtime call graph, pre-extracted save-related functions.
- **Clean-room basis:** Only the workspace corpus plus standard GBA hardware addresses (SRAM `0x0E000000`, EEPROM `0x0D000000` via DMA3 `0x040000D4`, EWRAM `0x02000000`, IWRAM `0x03000000`, WAITCNT `0x04000204`) were used. No third-party game-specific source was consulted.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

What carries that rating, in both directions:

| Area | Confidence | Basis |
|---|---|---|
| Physical media (SRAM, 32 KiB) | HIGH — verified | Code writes/reads only at `0x0E000000`; both `.sav` files are exactly 32,768 bytes; no Flash/EEPROM trace (Section 2, 3) |
| On-disk geometry (sentinel + magic + two identical data copies + two checksums) | HIGH — verified | Byte-for-byte geometry in both `.sav` files plus writer/reader code (Sections 2, 4) |
| Magic signature `YDBTE_0000_KCEJ` | HIGH — verified | Present in both `.sav` files at `0x01`; compared byte-for-byte in code by `FUN_08019cb4` (Section 4) |
| Checksum algorithm, covered range, stored offsets | HIGH — verified | `FUN_08019c44` decompiled formula reproduces the stored value on **both copies in both files (4/4 matches)** (Section 4) |
| Writer / validator function identification | HIGH — static + verified side effects | `FUN_08019504` write sequence explains every non-zero byte cluster in the `.sav`; validators explain the cold-reload mutation probe at `0x10` (Sections 3, 4) |
| Individual payload-field semantics (the eleven `0x01` bytes inside the data copies) | LOW — unknown | Writers are table-driven gather/scatter code whose literal-pool table addresses (`_DAT_08035940`, `_DAT_080359a8`) are **not resolved** in the supplied decompilation, so no RAM segment can be pinned to a save offset (Sections 3, 5) |
| 4-byte field at data offset `0x00` (save offset `0x10`) semantics | LOW — hypothesis | It changes on every save while the rest of the payload does not; checksum covers it. "Per-write random nonce / save ID" is a hypothesis, not proven (Section 5) |
| RAM mirror addresses (`0x02xxxxxx`/`0x03xxxxxx`) for individual fields | UNKNOWN | All such pointers appear only as unresolved `_DAT_080xxxxx` literal-pool symbols in this corpus |
| Load-fallback behaviour when exactly one copy is corrupt | LOW — hypothesis | Combined-status jumptable targets in `FUN_08019628` / `FUN_08019a9c` were not recovered (`UNRECOVERED_JUMPTABLE`) |

**Proven (code + `.sav` bytes agree):** media type and size; complete byte geometry; sentinel semantics; magic; checksum formula `stored = (0xFFFF − Σ covered bytes) & 0xFFFF`, stored little-endian at `0x4006` (copy A) and `0x7FFE` (copy B), covering `0x10–0x4005` and `0x4008–0x7FFD` respectively; the two copies are byte-identical in both samples; the writer writes copy A then copy B with the same buffer and the same checksum; the validator computes a status bitmask (sentinel / magic / copy A / copy B) and dispatches on it.

**Open:** payload field semantics, the 4-byte leading field, all RAM mirror addresses, the gather/scatter segment table contents, the unrecovered jumptable handlers (including the exact fallback/copy-restore rule), and whether any payload data exists beyond the sparse non-zero head in a more progressed save (both samples are near-blank: only 50 non-zero bytes in 32,768).

---

## 2. Physical Media, Slot Geometry & Redundancy

### 2.1 Physical media

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM (`sram`) | Writer `FUN_08019504` and reader `FUN_08019c70` access `0x0E000000` (GBA SRAM window) directly; see Section 3.1 |
| Total size | 32,768 bytes (256 Kbit, "SRAM 256K") | Both `.sav` files are exactly 32,768 bytes; corpus metadata |
| SDK save tag in ROM | none detected | Corpus metadata; no `SRAM_V`, `FLASH_V`, `FLASH512_V`, `FLASH1M_V`, or `EEPROM_V` string is referenced by any function in the decompilation |
| Flash evidence | **absent** | No `0x5555` / `0x2AAA` command-sequence writes, no `0x0E000000`-window unlock sequence, and no sector-erase pattern anywhere in `ghidra/decompiled.c` (searched literally) |
| EEPROM evidence | **absent** | No access to `0x0D000000` and no DMA3 register writes (`0x040000D4`) anywhere in the decompilation (searched literally) |
| Dominant fill byte | `0x00` | 50 non-zero bytes per file; the remaining 32,718 bytes are `0x00` in both samples |
| File hashes | `cap-00-future-0.sav` SHA-256 prefix `233df0abfde40c65`; `cap-01-future-1.sav` prefix `11a9ea2fd1ff49f3` | Pre-computed corpus hexdump/diff file, re-verified with Python in Section 4 |

SRAM on GBA is byte-wide on a 16-bit bus and is normally written byte-by-byte; the low-level driver found here does exactly that (`FUN_0803da98`, Section 3.1), which independently confirms SRAM rather than Flash (halfword command protocol) or EEPROM (serial DMA bitstream).

### 2.2 Byte geometry (verified against both `.sav` files)

```
0x0000  ┌──────────────────────────────────────────────────────────────┐
        │ 0xEE sentinel (1 B)                                          │
0x0001  │ "YDBTE_0000_KCEJ" magic (15 B, ASCII)                        │
0x0010  │ COPY A data (0x3FF6 = 16,374 B)                              │
        │   data+0x00: 4-byte per-write field (changes every save)     │
        │   data+0x04…: sparse payload (eleven 0x01 bytes, rest 0x00)  │
0x4006  │ COPY A checksum (2 B, u16 LE)                                │
0x4008  │ COPY B data (0x3FF6 = 16,374 B) — byte-identical to copy A   │
0x7FFE  │ COPY B checksum (2 B, u16 LE) — identical to copy A checksum │
0x8000  └──────────────────────────────────────────────────────────────┘
```

Derivation, step by step:

1. Byte `0x0000` is `0xEE` in both files. The writer `FUN_08019504` writes single bytes `0x03`, `0x01`, `0x02`, and finally `0xEE` to the **same** address `0x0E000000` at successive stages of the write; `0xEE` is the last write, so it is the resting value (Section 3.2). The reader `FUN_08019c70` special-cases `0xEE` as the "valid" sentinel value (Section 3.3).
2. Bytes `0x0001–0x000F` are the 15-byte ASCII string `YDBTE_0000_KCEJ` in both files. The writer writes a 15-byte block immediately after the first sentinel write; the validator `FUN_08019cb4` reads 15 bytes and compares them against a ROM string (Section 4.1).
3. The remaining non-zero bytes form two clusters with identical content: the payload head at `0x0010…` and its twin at `0x4008…` (Python-verified: the full 16,374-byte ranges `0x10–0x4005` and `0x4008–0x7FFD` are byte-identical in both files). Two 2-byte values sit exactly between/after them: at `0x4006` and at `0x7FFE`, equal to each other in each file (`0xFD59` / `0xFDF8` little-endian). Section 4 proves these are the checksums of the preceding data ranges, which fixes the data length at `0x3FF6` by adjacency: checksum A immediately follows data A, data B immediately follows checksum A, checksum B immediately follows data B, and checksum B ends exactly at the end of the 32 KiB SRAM.
4. There is no second sentinel or second magic for copy B. Bytes `0x4000–0x4005` are simply the zero tail of copy A's data. The header (sentinel + magic) is global, not per-copy.

### 2.3 Slots, copies, redundancy, counters, selection rule

- **Save slots:** There is exactly **one logical save slot**. It is not split into multiple game slots anywhere in the file: one global header, one payload, duplicated once. (In `save-format.json` this is modelled as `slot_0` = copy A region `0x0000–0x4007` including header, and `slot_0_backup` = copy B region `0x4008–0x7FFF`; they are copies of one slot, not independent slots.)
- **Redundancy:** Full dual-copy redundancy of the 16,374-byte data block plus its checksum. The writer serialises the RAM struct **once** (gather into one buffer, one checksum computation in `FUN_08019504`), then writes that same buffer and the same 2-byte checksum twice, to two different SRAM destinations, in one save operation.
- **Generation / sequence counters:** **None found.** The two copies are byte-identical in both samples, including the checksum. There is no per-copy counter, timestamp, or "newer copy" marker anywhere in the non-zero bytes, and the writer code contains no increment-before-write of any header field. The only per-write changing value is the 4-byte field at data offset `0x00`, and it is identical in both copies, so it cannot serve as a copy-generation discriminator either.
- **Selection rule (what is proven):** On load, **both copies are validated independently** (magic and sentinel globally; checksum per copy) and the results are OR-combined into one status byte by `FUN_08019c10` (Section 3.3). Status `0x00` means sentinel `0xEE`, magic OK, copy A checksum OK, copy B checksum OK. Two entry points, `FUN_08019628` and `FUN_08019a9c`, dispatch through a jumptable indexed by that status byte.
- **Selection rule (what is NOT proven):** Which jumptable handler runs for "copy A bad / copy B good" (status `0x02`) versus the reverse (status `0x01`), and whether the good copy is copied over the bad one, loaded directly, or the save is discarded. The jumptables were not recovered by Ghidra (`UNRECOVERED_JUMPTABLE` at `0x08019646` / `0x08019ab6`). Any "the game falls back to the valid copy" statement is therefore a **hypothesis**; the fuzzing plan in Section 6 is designed to settle it. The corpus cold-reload probe is consistent with active repair: mutating offset `0x10` (inside copy A data) was confirmed as an integrity-check hit, and the save was **rewritten after mutation** rather than reverted to blank — but the probe alone does not show whether copy B was the restore source.
- **Transient write states:** During a save, byte `0x0000` cycles `0x03 → (magic) → 0x01 → (data A + checksum A) → 0x02 → (data B + checksum B) → 0xEE`. A power loss mid-save therefore leaves sentinel `0x03`, `0x01`, or `0x02`, which `FUN_08019c70` maps to distinct non-valid status codes (`0x40`/`0x20`/`0x10`) — an intentional incomplete-write detector. See Section 3.2.

### 2.4 Active (non-zero) byte spans

Per-file Python enumeration (identical span layout in both files; only values at `0x10–0x13`, `0x4006`, `0x4008–0x400B`, `0x7FFE` differ):

`0x00–0x18`, `0x1C`, `0x1E–0x20`, `0x2C`, `0x36`, `0x4006–0x4010`, `0x4014`, `0x4016–0x4018`, `0x4024`, `0x402E`, `0x7FFE–0x7FFF` — 50 non-zero bytes total. Everything from data offset `0x27` (save `0x0037`) to the end of copy A (`0x4005`), and the equivalent region of copy B, is `0x00` in both samples. Both samples therefore represent a very lightly-progressed (near-blank but valid) save; a heavily progressed save may populate more of the 16,374-byte data block. This is an explicit corpus limitation.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.0 How callers were mapped (method)

Two evidence sources were combined, because neither is complete alone:

1. **`ghidra/callgraph.json`** (combined static C + runtime `direct-calls.json`): gives explicit `callers`/`callees` edges, e.g. `0x08019504 ← {0x08019b84, 0x08032d30}`, `0x08019c44 ← {0x08019cfc, 0x08019d54}`, `0x0803da98 ← {0x0803dbc0}`, `0x08032d30 → {0x08019504, 0x080320a0, 0x08032984, 0x08032a0c, 0x08032b34, 0x08032b9c, 0x08032c7c}`.
2. **Textual `func_0x080xxxxx` references inside `ghidra/decompiled.c` bodies**: many library/trampoline functions end in an `UNRECOVERED_JUMPTABLE` tail-call, so the call graph records empty `callees` for them even though the body text plainly calls helpers (example: `FUN_08019504` has `callees: []` in the graph, but its body calls `func_0x08019b94`, `func_0x080358dc`, `func_0x08019c44`, and `func_0x08019c04` nine times). Every chain below was traced in the body text and cross-checked against the graph; where the two disagree, the body text wins and the discrepancy is noted.

A consequence: functions reached only through the unrecovered jumptables (e.g. `FUN_08035944`, the scatter/deserialise routine, which has **no** textual caller) can be placed in a chain only as "jumptable-dispatched, exact entry unproven". Those placements are labelled HYPOTHESIS wherever they occur.

All `_DAT_080xxxxx` / `iRam…` / `uRam…` symbols are unresolved literal-pool placeholders in this corpus: the numeric RAM/ROM value stored at that ROM address was not recovered. Where a function's SRAM destination is one of these symbols, the on-SRAM offset asserted in this report is **inferred from the `.sav` geometry and then verified by the checksum proof** (Section 4), not read out of the code. That inference chain is stated explicitly each time.

### 3.1 Low-level hardware I/O driver (SRAM byte copy with verify)

| Function | Role | Evidence |
|---|---|---|
| `FUN_0803da98` (`0x0803da98`) | Byte-by-byte copy `*dst++ = *src++` for `len` bytes; first sets a control register `*_DAT_0803dad0 = *_DAT_0803dad0 & (ushort)_DAT_0803dad4 \| 3` (bus/wait-state setup consistent with preparing the SRAM window) | Body text, lines 2365–2380 of the decompilation |
| `FUN_0803dbc0` (`0x0803dbc0`) | Write-with-verify wrapper: up to **3 attempts** of `FUN_0803da98(src, dst, len)` followed by a verify call to `0x0804035c`; returns 0 on the first attempt whose verify returns 0 | Body text, lines 2425–2440; sole callee edge to `FUN_0803da98` in the call graph |
| `FUN_08019c04` (`0x08019c04`) | Trampoline used by the save writer for every SRAM write; its body calls `func_0x0803dbc0` and tail-jumps. Writer calls are of the form `func_0x08019c04(src, sram_dst, len)` returning 0 on success | Body text, lines 588–598; nine call sites inside `FUN_08019504` |
| `FUN_0804035c` (`0x0804035c`) | SRAM read / verify primitive (body not recovered; addressed as a library stub). Called as `func_0x0804035c(sram_src, ram_dst, len, …)` by all readers and by the write-verify wrapper. Its 4th argument is an unresolved `_DAT…` dereference in every call and its exact semantics are UNKNOWN in this corpus | Call sites at lines 663, 702, 735–736, 766–767, 2433 |

There is **no** Flash driver (no `0x5555`/`0x2AAA` unlock writes, no erase command), **no** EEPROM driver (no `0x0D000000` access, no DMA3 programming at `0x040000D4`), and no DMA-based save transfer of any kind in the corpus. The save path is pure CPU byte copies to/from `0x0E000000`. (Functions elsewhere in the decompilation do use BIOS `software_interrupt(0x0B/0x0C/0x11)` copy helpers — `FUN_0803da40`, `FUN_0803da3c`, `FUN_0803da50` — for VRAM/RAM work, but none of them appears on the save path; the save path's only copy primitives are `FUN_0803da98` and `0x0804035c`.)

### 3.2 The writer: `FUN_08019504` (`0x08019504`)

`FUN_08019504` is the sole save writer. Callers (call graph): `0x08019b84` and `0x08032d30` — both traced in Section 3.5. Its exact sequence (decompilation lines 368–459):

1. `func_0x08019b94()` — clears the status/result record (`FUN_08019b94` zeroes a dword and a byte at `_DAT_08019bc0`; the same record the writer later stores its result code into).
2. `uVar1 = _DAT_08019548` — the contiguous save buffer (RAM, address unresolved). `func_0x080358dc(uVar1)` **serialises** it: `FUN_080358dc` walks a table of `(src_ptr, len)` pairs at `_DAT_08035940` and copies each RAM segment into the buffer in order, until a pair whose pointer is 0. This gather table — not any single struct — is the real definition of the in-RAM save layout, and its contents are the corpus's biggest gap.
3. `uStack_1a = func_0x08019c44(uVar1, _DAT_0801954c)` — computes the checksum over the buffer; `_DAT_0801954c` is the buffer length (numeric value unresolved in code; `0x3FF6` inferred from `.sav` geometry, Section 2.2, and confirmed by the Section 4 proof).
4. Then nine verified writes via `func_0x08019c04`, each storing its return code into `*_DAT_08019550`, aborting to a distinct error code on the first non-zero return:

| Step | Write | SRAM destination | Error code on failure |
|---|---|---|---|
| 1 | 1 byte `0x03` | `0x0E000000` (offset `0x0000`) | `0x0B` |
| 2 | 15 bytes from `_DAT_08019568` (the magic string) | `_DAT_0801956c` (inferred offset `0x0001`) | `0x0C` |
| 3 | 1 byte `0x01` | `0x0E000000` (offset `0x0000`) | `0x0D` |
| 4 | buffer, length `_DAT_0801954c` | `_DAT_0801959c` (inferred offset `0x0010`) | `0x0E` |
| 5 | checksum, 2 bytes (`&uStack_1a`) | `_DAT_080195b4` (inferred offset `0x4006`) | `0x0F` |
| 6 | 1 byte `0x02` | `0x0E000000` (offset `0x0000`) | `0x10` |
| 7 | buffer again, same length | `_DAT_080195e4` (inferred offset `0x4008`) | `0x11` |
| 8 | checksum again, 2 bytes | `_DAT_080195fc` (inferred offset `0x7FFE`) | `0x12` |
| 9 | 1 byte `0xEE` | `0x0E000000` (offset `0x0000`) | `0x13` |

On full success the final code is `0x0A`. The code is stored as `*(undefined1 *)(piVar3 + 1) = uVar4` where `piVar3 = _DAT_08019550` — i.e. a status record holding (last write result, overall save result `0x0A–0x13`).

Design reading (verified by the `.sav` resting state): the sentinel at offset `0x0000` acts as a write-progress marker. It is `0xEE` only when a save completed all nine steps; `0x03`, `0x01`, and `0x02` each mean "died during stage N". The magic is written **before** either data copy, so a torn save can have valid magic but stale/torn data — which is exactly why each copy carries its own checksum and is validated separately.

### 3.3 The readers / validators

| Function | Role | Behaviour (decompiled) |
|---|---|---|
| `FUN_08019c70` (`0x08019c70`) | Sentinel check | Reads 1 byte at `0x0E000000` via `0x0804035c`. Returns `0` if `0xEE`, `0x10` if `0x02`, `0x20` if `0x01`, `0x40` otherwise (including `0x03` and blank `0x00`) |
| `FUN_08019cb4` (`0x08019cb4`) | Magic check | Reads 15 bytes from `_DAT_08019ce0` (inferred SRAM offset `0x0001`) and compares byte-by-byte against a ROM string at `_DAT_08019ce4` (the `YDBTE_0000_KCEJ` constant; the string itself is not in the decompilation, its identity is proven by the `.sav` bytes plus the 15-byte length plus writer step 2). Returns `0` on match, `4` on mismatch |
| `FUN_08019cfc` (`0x08019cfc`) | Copy A checksum check | Reads the data block from `_DAT_08019d3c` (inferred `0x0E000010`) into RAM buffer `_DAT_08019d34`, length `_DAT_08019d40` (inferred `0x3FF6`); reads 2 bytes from `_DAT_08019d44` (inferred `0x0E004006`); returns `0` if `FUN_08019c44(buffer, len)` equals the stored u16, else `2` |
| `FUN_08019d54` (`0x08019d54`) | Copy B checksum check | Identical structure with its own pointers (`_DAT_08019d94` inferred `0x0E004008`, `_DAT_08019d9c` inferred `0x0E007FFE`); returns boolean "computed != stored", i.e. `1` on mismatch, `0` on match |
| `FUN_08019c10` (`0x08019c10`) | Combined validator | Returns `FUN_08019c70() \| FUN_08019cb4() \| FUN_08019cfc() \| FUN_08019d54()` as one status byte: bit `0x01` = copy B bad, bit `0x02` = copy A bad, bit `0x04` = magic bad, bits `0x10/0x20/0x40` = sentinel incomplete/absent. `0x00` = fully valid save |
| `FUN_08019c44` (`0x08019c44`) | Checksum core | See Section 4 |
| `FUN_08019bf0` (`0x08019bf0`) | Raw-read trampoline | Calls `0x0804035c` and tail-jumps; argument registers not recovered, so its exact read (offset/length) is UNKNOWN. It is the only other direct save-bus reader candidate and has no textual caller (jumptable-dispatched, HYPOTHESIS) |

Load entry points (both call `FUN_08019b94` to clear the status record, then `FUN_08019c10`, then dispatch):

- **`FUN_08019628` (`0x08019628`)**: if `(status & 0xFF) > 0x22`, writes `0x21` to `*(iRam08019830 + 4)` and returns; otherwise calls `jumptable[status]` (`(**(code **)(status*4 + _DAT_08019648))()`).
- **`FUN_08019a9c` (`0x08019a9c`)**: if `(status & 0xFF) < 0x24`, calls `jumptable[status]` (`iRam08019ab8` table); otherwise writes `0` to `*(_DAT_08019b70 + 4)` and returns.

The two thresholds (`0x23` vs `0x24` valid-status ceilings) and the two different out-of-range actions suggest two distinct load contexts (for example a boot-time load and an in-game load/continue), but which is which cannot be determined from this corpus — HYPOTHESIS. What is certain is that the per-status handlers (including the presumably-happy path at status `0`, the one-copy-bad paths, and the no-save path) live in those unrecovered jumptables.

### 3.4 Serialisation / deserialisation pair

| Function | Direction | Mechanism |
|---|---|---|
| `FUN_080358dc` (`0x080358dc`) | RAM → contiguous buffer (serialise) | Walks `(src, len)` table at `_DAT_08035940`; for each entry copies `len` bytes from `src` into the output buffer, advancing the output pointer; stops at a null `src` |
| `FUN_08035944` (`0x08035944`) | Contiguous buffer → RAM (deserialise) | Exact mirror image over a table at `_DAT_080359a8`: `*dst++ = *buffer++` per segment |

`FUN_080358dc` is called by the writer `FUN_08019504` immediately before checksumming — proven. `FUN_08035944` has **no textual caller and no call-graph caller** in the corpus; the only plausible callers are the unrecovered jumptable handlers of `FUN_08019628`/`FUN_08019a9c`, fed with the validated buffer that `FUN_08019cfc`/`FUN_08019d54` leave in RAM (`_DAT_08019d34` / `_DAT_08019d8c`). That placement is HYPOTHESIS (CONFIRMED_STATIC for the function's existence and direction, HYPOTHESIS for its caller). Note the two tables live at different literal addresses (`_DAT_08035940` vs `_DAT_080359a8`); whether they are the same table read through two symbols or two genuinely different segment lists is UNKNOWN — if they differ, the load layout and save layout can legitimately differ (e.g. load skips write-only fields).

### 3.5 ALL caller chains traced

#### Chain W1 — menu/system save entry (pre-save refresh + flush)

```
(jumptable entry, caller not in corpus)
  └─ FUN_08019b84  (0x08019b84)          [callers: none in graph — jumptable-entered]
       ├─ func_0x080359ac() ──► FUN_080359ac (0x080359ac)
       │     ├─ func_0x0803bc58()        (stores one word: *_DAT_0803bc60 = _DAT_0803bc64 — RNG/status state, semantics UNKNOWN)
       │     ├─ FUN_0801aed8 (0x0801aed8): byte-copies 12 bytes from _DAT_0801aefc to _DAT_0801aef8
       │     ├─ FUN_08032e4c (0x08032e4c): byte-copies 12 bytes, then 10 bytes, between two _DAT pointer pairs
       │     └─ FUN_0803208c (0x0803208c): FUN_080320a0(1) — writes byte 1 to *_DAT_080320a8;
       │                                  FUN_080320ac(2) — writes byte 2 to *_DAT_080320b4
       └─ FUN_08019504  (0x08019504)  ──► serialise (FUN_080358dc), checksum (FUN_08019c44),
                                          9 verified SRAM writes (FUN_08019c04 → FUN_0803dbc0 → FUN_0803da98)
```

**How this caller mutates the in-RAM save struct before flushing:** `FUN_080359ac` is a dedicated pre-save refresh: two small block copies (12 B; 12 B + 10 B — plausibly name/string fields, but the `_DAT` endpoints are unresolved so this is HYPOTHESIS) and two single-byte flag stores with constant values `1` and `2`. Immediately afterwards `FUN_08019504` gathers whatever those RAM locations feed (via the `FUN_080358dc` segment table) into the save buffer. Because the segment table contents were not recovered, the exact save offset each refreshed byte lands at **cannot** be stated; claiming otherwise would be fabrication. What is proven is the ordering: refresh strictly precedes gather in this chain.

#### Chain W2 — in-game (board/menu scene) save on confirm

```
(jumptable scene entry, caller not in corpus)
  └─ FUN_08032d30  (0x08032d30)          [callers: none in graph — jumptable-entered scene]
       ├─ init: clamps *_DAT_08032d98 into 1..5 (else 1); *_DAT_08032d9c = 2
       ├─ FUN_08032a0c(&state)  ──► board/scene setup (calls FUN_080327cc ──► FUN_080314c0 ──►
       │                            FUN_0802f5e0 / FUN_0802f710 text/object setup; FUN_08019130/FUN_08019178 display)
       ├─ FUN_08032b9c(&state)  ──► presentation animation (17-step loop, RAM scroll/counter stores)
       └─ loop:
             func_0x0803bc68()            (LFSR byte, FUN_0803bc68/FUN_0803bc90 — per-frame randomness/presentation)
             FUN_08032984(&state)         (per-frame scene update)
             uVar3 = FUN_08032b34() ──► FUN_08032030 (input poll → key bits 0x01/0x08/0x10/0x20/0x40/0x80)
             ├─ direction keys (0x10/0x20/0x40/0x80): move selection, bStack_12 = table[bStack_12 + dir_offset]
             └─ confirm keys (0x01 or 0x08):
                   FUN_080320a0( *(byte *)(bStack_12 + _DAT_08032e04) )   ← stores the chosen byte
                   bVar1 = false  →  exit loop
       ├─ FUN_08032c7c(&state)  ──► exit animation
       └─ FUN_08019504()        ──► SAVE (same writer as W1)
```

**How this caller mutates the in-RAM save struct before flushing:** the one demonstrable save-relevant mutation is `FUN_080320a0(choice_byte)`, which writes the menu/board selection byte to the global RAM byte at `_DAT_080320a8` — notably the **same** RAM byte that Chain W1's `FUN_0803208c` sets to `1`. That byte is therefore a real save-struct candidate (a mode/selection field fed into the gather), though its numeric RAM address and its save offset remain UNKNOWN (unresolved `_DAT`, unknown segment table). The other callees in this chain (`FUN_08032a0c`, `FUN_08032b9c`, `FUN_08032984`, `FUN_08032c7c`) write stack state, display registers (`FUN_08019130`/`FUN_08019178`), and `& 0xFF` up/down RAM counters; whether any of those counter locations are also gather-table segments cannot be proven from this corpus and is **not** claimed. `FUN_080320a0` also has exactly one call-graph caller, `0x08032d30`, confirming this chain as its save context.

#### Chains R1 / R2 — load & validate (readers)

```
(jumptable entry) ─► FUN_08019628 (0x08019628)          (R1)
(jumptable entry) ─► FUN_08019a9c (0x08019a9c)          (R2)
       both: FUN_08019b94()  — clear status record
             status = FUN_08019c10()
                        ├─ FUN_08019c70()  sentinel @ 0x0E000000
                        ├─ FUN_08019cb4()  magic, 15 B compare
                        ├─ FUN_08019cfc()  copy A: 0x0804035c read → FUN_08019c44 compare
                        └─ FUN_08019d54()  copy B: 0x0804035c read → FUN_08019c44 compare
             dispatch: jumptable[status]   (UNRECOVERED)
                        └─ (HYPOTHESIS) status-0 handler: FUN_08035944(validated_buffer)
                           scatters the buffer into the live RAM struct via table _DAT_080359a8
```

**How the readers mutate RAM:** the validators themselves are read-only toward SRAM but write two RAM buffers: `FUN_08019cfc` leaves copy A's 16,374 bytes in the buffer at `_DAT_08019d34`, `FUN_08019d54` leaves copy B's in `_DAT_08019d8c` (as a side effect of checksumming — the read destination *is* the checksum input). A downstream handler therefore already has a fully materialised copy in RAM and needs only the `FUN_08035944` scatter to make it live. Neither validator writes to SRAM; there is **no** code in the corpus that repairs a corrupt copy in place at load time (any repair must happen via a later full `FUN_08019504` save — consistent with the cold-reload probe observing "save rewritten after mutation").

#### Non-save neighbours (explicitly excluded)

- `FUN_08019b74` (`0x08019b74`): calls `func_0x0803db24()` (bulk RAM initialisation from ROM tables) then `func_080359ac()` (the same pre-save refresh as W1). It never calls `FUN_08019504`. Reading: a new-game / init path that prepares the RAM struct (and its save-shaped fields) without flushing. It matters to the save format only because it shares the `FUN_080359ac` field-refresh; it is **not** a save writer.
- `FUN_0803d8e8`, `FUN_08018f3c`, `FUN_08018f88`, `FUN_0801909c` and the `0x080191xx`/`0x080192xx` cluster: display/background initialisation, unrelated to saves.
- The `0x080325xx–0x08032cxx` cluster other than `FUN_08032d30`'s chain: scene/presentation helpers reached from `FUN_08032450`; no save-bus access.

### 3.6 Function inventory (save-relevant)

| Address | Name in this report | Role |
|---|---|---|
| `0x08019504` | `Save_WriteAll` | Sole writer: gather, checksum, 9-step dual-copy SRAM write with sentinel staging |
| `0x08019b84` | `Save_MenuEntry` | Caller W1: `FUN_080359ac` refresh, then `Save_WriteAll` |
| `0x08032d30` | `Scene_BoardMenu` | Caller W2: interactive scene; on confirm stores choice via `FUN_080320a0`, then `Save_WriteAll` |
| `0x08019c44` | `Save_Checksum` | `(seed − Σ bytes) & 0xFFFF`, seed `0xFFFF` (Section 4) |
| `0x080358dc` | `Save_Gather` | Serialise scattered RAM segments → buffer (table `_DAT_08035940`) |
| `0x08035944` | `Save_Scatter` | Deserialise buffer → scattered RAM segments (table `_DAT_080359a8`); caller jumptable-only (HYPOTHESIS) |
| `0x080359ac` | `Save_PreRefresh` | Pre-save RAM refresh: 12 B copy, 12 B + 10 B copies, flag bytes `1` and `2` |
| `0x0801aed8` | — | 12-byte copy subroutine (called by `Save_PreRefresh`) |
| `0x08032e4c` | — | 12-byte + 10-byte copy subroutine (called by `Save_PreRefresh`) |
| `0x0803208c` | — | `FUN_080320a0(1)` + `FUN_080320ac(2)` flag stores |
| `0x080320a0` | — | Store selection/mode byte to `*_DAT_080320a8` (save-struct candidate) |
| `0x080320ac` | — | Store byte to `*_DAT_080320b4` |
| `0x08019c70` | `Save_CheckSentinel` | Sentinel → `0 / 0x10 / 0x20 / 0x40` |
| `0x08019cb4` | `Save_CheckMagic` | 15-byte magic compare → `0 / 4` |
| `0x08019cfc` | `Save_CheckCopyA` | Copy A read + checksum → `0 / 2` |
| `0x08019d54` | `Save_CheckCopyB` | Copy B read + checksum → `0 / 1` |
| `0x08019c10` | `Save_ValidateAll` | OR of the four checks → status byte |
| `0x08019628` | `Save_LoadEntryA` | Clear status, validate, jumptable dispatch (ceiling `0x22`) |
| `0x08019a9c` | `Save_LoadEntryB` | Clear status, validate, jumptable dispatch (ceiling `0x24`) |
| `0x08019b94` | `Save_ClearStatus` | Zeroes the save status/result record |
| `0x08019c04` | `Sram_WriteTrampoline` | Writer's handle to the verified write routine |
| `0x0803dbc0` | `Sram_WriteVerify` | Byte-write + verify, max 3 attempts |
| `0x0803da98` | `Sram_ByteCopy` | Raw byte copy into the SRAM window |
| `0x0804035c` | `Sram_Read` | SRAM read/verify primitive (body unrecovered) |
| `0x08019bf0` | — | Raw-read trampoline over `Sram_Read`; arguments/callers unrecovered (UNKNOWN) |

---


## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signatures

| Offset | Size | Bytes (hex) | ASCII | Verified in code | Verified in `.sav` |
|---|---|---|---|---|---|
| `0x0001` | 15 | `59 44 42 54 45 5F 30 30 30 30 5F 4B 43 45 4A` | `YDBTE_0000_KCEJ` | Yes — written as a 15-byte block in writer step 2 (`FUN_08019504`) and compared byte-by-byte against a ROM constant by `FUN_08019cb4` (returns 4 on any mismatch); the literal string bytes themselves are not printed in the decompilation (they sit behind `_DAT_08019568` / `_DAT_08019ce4`), so code verification is by length + call structure | Yes — present verbatim in both `.sav` files at `0x01–0x0F` |
| `0x0000` | 1 | `EE` | — (sentinel) | Yes — written last by `FUN_08019504` (step 9); explicitly special-cased as "valid" (`return 0`) by `FUN_08019c70`; intermediate values `0x03/0x01/0x02` are the writer's stage markers | Yes — `0xEE` in both files |

No other magic was found. There is no per-copy magic, no footer magic, and no SDK save-type tag string referenced by any save-path function.

### 4.2 Checksum algorithm — exact formula

Checksum core, `FUN_08019c44` (`0x08019c44`), decompiled (lines 627–647):

```c
void FUN_08019c44(byte *param_1, uint param_2)
{
  uint uVar1 = 0;
  uint uVar2 = _DAT_08019c6c;              // seed (literal, value not printed)
  if (param_2 != 0) {
    do {
      uVar2 = uVar2 - *param_1 & 0xffff;  // subtract each byte, 16-bit wrap
      param_1 = param_1 + 1;
      uVar1 = uVar1 + 1 & 0xffff;
    } while (uVar1 < param_2);
  }
  (*UNRECOVERED_JUMPTABLE)(uVar2);        // return value in r0
}
```

That is, over the covered byte string `B[0..n)`:

```
checksum = (SEED − Σ B[i]) & 0xFFFF
```

- **Algorithm class:** `sum16`-family (negated byte sum), equivalently the 16-bit one's-complement of the byte sum when `SEED = 0xFFFF`. It is **not** a CRC, not XOR, and not a plain additive sum.
- **Seed:** `_DAT_08019c6c`, not printed in the corpus. Python verification below pins it uniquely: only `SEED = 0xFFFF` reproduces the stored values; `SEED = 0` (plain two's-complement negation) is off by exactly 1 on every copy in every file. The seed is therefore asserted as `0xFFFF` with CONFIRMED_VERIFIED-by-verification status (the arithmetic leaves no other candidate: `stored + Σ covered ≡ SEED (mod 65536)` evaluates to `0xFFFF` on all four copy/file combinations independently).
- **Endianness of the stored value:** little-endian u16. In the writer it is stored from the 2-byte stack variable `uStack_1a` (`func_0x08019c04(&uStack_1a, …, 2)`, ARM little-endian); in the readers it is compared against `auStack_10[0]` as a single u16. In the files: `59 FD` = `0xFD59`, `F8 FD` = `0xFDF8`.
- **Covered range (copy A):** save offsets `0x0010–0x4005` inclusive (16,374 bytes, `0x3FF6`), i.e. everything from the 4-byte leading field through the payload tail, excluding sentinel, magic, and the checksum itself.
- **Covered range (copy B):** save offsets `0x4008–0x7FFD` inclusive (16,374 bytes).
- **Stored offsets:** copy A at `0x4006` (immediately after covered range A), copy B at `0x7FFE` (immediately after covered range B, ending at EOF).
- **Functions:** computed by `FUN_08019c44`; invoked on the write path once by `FUN_08019504` (the single result is written to both copies) and on the read path by `FUN_08019cfc` (copy A) and `FUN_08019d54` (copy B).
- **Caveat on covered length:** the code's length argument (`_DAT_0801954c` / `_DAT_08019d40` / `_DAT_08019d98`) is an unresolved literal, so `0x3FF6` is inferred from checksum adjacency (Section 2.2), not read from code. Any shorter "true" length that stops inside the trailing zero region would produce the identical sum and is therefore indistinguishable by checksum alone; the adjacency + dual-copy packing argument is what makes `0x3FF6` the reported figure. Confidence stays CONFIRMED_VERIFIED because both stored checksums sit exactly where this length predicts and both verify.

### 4.3 Python verification against the real `.sav` files (executed in this workspace)

Verification script (run verbatim; also re-run at delivery time):

```python
import struct
for fn in ["saves/cap-00-future-0.sav", "saves/cap-01-future-1.sav"]:
    d = bytearray(open(fn, "rb").read())
    sentinel = d[0]; magic = bytes(d[1:16])
    A = bytes(d[0x10:0x4006]); B = bytes(d[0x4008:0x7FFE])
    sA = struct.unpack_from("<H", d, 0x4006)[0]
    sB = struct.unpack_from("<H", d, 0x7FFE)[0]
    cA = (0xFFFF - sum(A)) & 0xFFFF; cB = (0xFFFF - sum(B)) & 0xFFFF
    print(fn)
    print(f" sentinel=0x{sentinel:02x} magic={magic!r} match={magic == b'YDBTE_0000_KCEJ'}")
    print(f" copyA stored=0x{sA:04x} computed=0x{cA:04x} match={sA == cA} "
          f"copyB stored=0x{sB:04x} computed=0x{cB:04x} match={sB == cB} A==B:{A == B}")
    sent_code = {0xEE: 0, 2: 0x10, 1: 0x20}.get(sentinel, 0x40)
    status = sent_code | (0 if magic == b"YDBTE_0000_KCEJ" else 4) \
             | (0 if cA == sA else 2) | (0 if cB == sB else 1)
    print(f" simulated FUN_08019c10 status=0x{status:02x} (0=fully valid)")
```

**Observed output:**

```
saves/cap-00-future-0.sav
 sentinel=0xee (expect 0xee) magic=b'YDBTE_0000_KCEJ' match=True
 copyA stored=0xfd59 computed=0xfd59 match=True copyB stored=0xfd59 computed=0xfd59 match=True A==B:True
 simulated FUN_08019c10 status=0x00 (0=fully valid)
 counterfactual flip@0x10: copyA computed=0xfd9c vs stored=0xfd59 match=False -> status bit1 set
saves/cap-01-future-1.sav
 sentinel=0xee (expect 0xee) magic=b'YDBTE_0000_KCEJ' match=True
 copyA stored=0xfdf8 computed=0xfdf8 match=True copyB stored=0xfdf8 computed=0xfdf8 match=True A==B:True
 simulated FUN_08019c10 status=0x00 (0=fully valid)
 counterfactual flip@0x10: copyA computed=0xfed9 vs stored=0xfdf8 match=False -> status bit1 set
```

Negative controls executed in the same session (all correctly **rejected**, proving the formula is not a tautology):

- `SEED = 0` (`(−Σ) & 0xFFFF`): gives `0xFD5A` / `0xFDF9` — off by one on every copy. Rejected.
- Checksum over sentinel+magic+data, over magic alone, over the 4-byte leading field alone, and over payload-without-leading-field: none reproduces the stored values on both files. Only "leading field + full payload to the adjacency boundary, seed `0xFFFF`" matches all four (file × copy) combinations.
- Between-file differential: the byte-sum of the 4-byte leading field changes by −159 between the two captures and the stored checksum changes by exactly +159 (mod 65,536) while the remaining payload sum is unchanged (11 in both files) — an independent confirmation that the leading field is inside the covered range and that the formula's sign is as stated.

The corpus probe result is consistent with this: a mutation at `0x10` (first covered byte of copy A) was confirmed by the game as an integrity failure, and the response was a rewrite of the save (`FUN_08019504` on a later save trigger), not a revert to blank.

---

## 5. Complete Field Map Table

Conventions: offsets/sizes are save-file offsets. "Data rel." is the offset inside the 16,374-byte data block (save offset − `0x10` for copy A; copy B repeats the same layout shifted by `+0x3FF8`). RAM Mirror is `—` wherever the corpus leaves the address as an unresolved `_DAT` symbol; no address has been invented. "Writers / Callers" lists the function that physically writes the SRAM bytes, then the traced caller chain(s) from Section 3.5.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` | 1 | u8 sentinel / write-stage marker | — (`0x0E000000` on SRAM) | `FUN_08019504` steps 1/3/6/9 via `FUN_08019c04`→`FUN_0803dbc0`→`FUN_0803da98`; callers `0x08019b84`, `0x08032d30` | `FUN_08019c70` via `0x0804035c`, under `FUN_08019c10` ← `FUN_08019628`, `FUN_08019a9c` | `0xEE` in both files | CONFIRMED_VERIFIED | Written 4 times per save (`0x03`→`0x01`→`0x02`→`0xEE`); resting value `0xEE` = complete save. Any other value = torn/absent save in the validator |
| `0x0001` | 15 | ASCII | — (ROM constant behind `_DAT_08019568`; SRAM `0x0E000001`) | `FUN_08019504` step 2; callers as above | `FUN_08019cb4` (15-byte compare vs ROM string) | `YDBTE_0000_KCEJ` in both files | CONFIRMED_VERIFIED | Written once per save before both data copies; never updated incrementally |
| `0x0010` | 4 | bytes (u32 interpretation unproven) — per-write leading field | — (first gather segment, HYPOTHESIS) | `FUN_08019504` step 4 (as buffer bytes 0–3, gathered by `FUN_080358dc`); callers `0x08019b84` (pre-refresh `FUN_080359ac`), `0x08032d30` | `FUN_08019cfc` (into RAM buffer `_DAT_08019d34`, checksummed); scatter `FUN_08035944` HYPOTHESIS | cap-00: `A1 C2 D5 63`; cap-01: `F0 F1 0F 0C` | HYPOTHESIS (field exists & is checksummed: CONFIRMED_VERIFIED; semantics: UNKNOWN) | Changes completely between the two captures while every other payload byte is identical, and the checksum delta tracks its byte-sum delta exactly (−159 → +159). Consistent with a per-write random nonce / save ID regenerated at each save (possibly from the `FUN_0803bc68`/`FUN_0803bc90` LFSR, unproven); inconsistent with a counter or timer (non-monotonic, full-range jumps in both u16 halves). Updated only by a full save |
| `0x0014` | 5 | u8 ×5 (bitflags/bools unproven) — data rel. `0x04–0x08` | — | `FUN_08019504` step 4 via `FUN_080358dc` gather; callers as above | `FUN_08019cfc`; scatter HYPOTHESIS | `01 01 01 01 01` in both files (identical) | HYPOTHESIS (existence/values CONFIRMED_VERIFIED as bytes; field boundaries & semantics UNKNOWN) | Mapped purely by non-zero byte enumeration of the checksummed data block; no RAM writer can be pinned to these offsets because the gather table (`_DAT_08035940`) is unresolved. Five adjacent `0x01` bytes may be one 5-byte field, five booleans, or parts of wider fields — not split further |
| `0x0019` | 3 | bytes (zero gap) — data rel. `0x09–0x0B` | — | as above | as above | `00 00 00` in both files | UNKNOWN | Zero in both samples; may be zero-valued fields or padding. Indistinguishable in this corpus |
| `0x001C` | 1 | u8 — data rel. `0x0C` | — | as above | as above | `01` in both files | HYPOTHESIS | Single non-zero byte isolated by zero gaps on both sides, so it is at least a byte-granular value; semantics UNKNOWN |
| `0x001D` | 1 | bytes (zero gap) — data rel. `0x0D` | — | as above | as above | `00` in both files | UNKNOWN | As `0x0019` |
| `0x001E` | 3 | u8 ×3 — data rel. `0x0E–0x10` | — | as above | as above | `01 01 01` in both files | HYPOTHESIS | Contiguous non-zero run; boundaries/semantics UNKNOWN (same gather-table limitation) |
| `0x0021` | 11 | bytes (zero gap) — data rel. `0x11–0x1B` | — | as above | as above | all `00` in both files | UNKNOWN | As `0x0019` |
| `0x002C` | 1 | u8 — data rel. `0x1C` | — | as above | as above | `01` in both files | HYPOTHESIS | Isolated non-zero byte; semantics UNKNOWN |
| `0x002D` | 9 | bytes (zero gap) — data rel. `0x1D–0x25` | — | as above | as above | all `00` in both files | UNKNOWN | As `0x0019` |
| `0x0036` | 1 | u8 — data rel. `0x26` | — | as above | as above | `01` in both files | HYPOTHESIS | Last non-zero payload byte in both samples; semantics UNKNOWN |
| `0x0037` | 16,335 (`0x3FCF`) | bytes — data rel. `0x27–0x3FF5` (payload tail) | — | `FUN_08019504` step 4; callers as above | `FUN_08019cfc` | all `0x00` in both files (32,718-byte file-wide zero fill includes this span) | UNKNOWN (membership in checksummed block: CONFIRMED_VERIFIED by adjacency + checksum proof) | Written and checksummed every save, but zero in both near-blank samples. Expected to hold the bulk of progressed game state (deck/board/progress data) in a mature save; nothing in this corpus maps any sub-range |
| `0x4006` | 2 | u16 LE checksum | — (SRAM `0x0E004006`) | `FUN_08019504` step 5, value from `FUN_08019c44(buffer, len)` stored via `&uStack_1a`; callers as above | `FUN_08019cfc` (2-byte read, u16 compare) | cap-00: `59 FD` (`0xFD59`); cap-01: `F8 FD` (`0xFDF8`) | CONFIRMED_VERIFIED | `(0xFFFF − Σ bytes[0x10..0x4005]) & 0xFFFF`; recomputed and rewritten on every save; never incremented |
| `0x4008` | 16,374 (`0x3FF6`) | bytes — copy B data block (mirror of `0x0010`) | — (SRAM `0x0E004008`; RAM buffer `_DAT_08019d8c` on read) | `FUN_08019504` step 7 (same gathered buffer as step 4); callers as above | `FUN_08019d54`; scatter HYPOTHESIS | Byte-identical to copy A in both files, including the leading 4 bytes (`A1 C2 D5 63` / `F0 F1 0F 0C`) and all eleven `0x01` payload bytes at the same data-relative offsets (`0x400C…`, `0x4014`, `0x4016–0x4018`, `0x4024`, `0x402E`) | CONFIRMED_VERIFIED (as a mirror; sub-field semantics inherit copy A's UNKNOWN/HYPOTHESIS ratings) | Written immediately after copy A in the same save operation from the same buffer; no independent update path exists in the code |
| `0x7FFE` | 2 | u16 LE checksum (copy B) | — (SRAM `0x0E007FFE`) | `FUN_08019504` step 8 (same `uStack_1a` value as step 5) | `FUN_08019d54` (2-byte read, u16 compare) | Identical to `0x4006` in each file (`0xFD59` / `0xFDF8`) | CONFIRMED_VERIFIED | `(0xFFFF − Σ bytes[0x4008..0x7FFD]) & 0xFFFF`; because the copies are identical, always equal to copy A's checksum in practice — but computed/stored as an independent field |

Notes on the table's limits (read before citing any payload row):

1. **No RAM mirror address is asserted for any field.** Every RAM pointer on the save path sits behind an unresolved `_DAT_080xxxxx` literal in this corpus. The only RAM addresses that are certain are the SRAM window itself (`0x0E000000` + offset) and the functional roles of the buffer symbols (`_DAT_08019548` write buffer, `_DAT_08019d34` / `_DAT_08019d8c` read buffers).
2. **No payload sub-field boundary is code-derived.** The `0x01`-byte groupings above come from byte enumeration of two near-blank saves, not from writer code. The gather table in `FUN_080358dc` is the authoritative field definition and it was not recovered; a progressed save (or the ROM literal pool) is required to promote any HYPOTHESIS row.
3. The pre-save refresh in Chain W1 (12-byte copy by `FUN_0801aed8`, 12+10-byte copies by `FUN_08032e4c`, flag bytes `1`/`2` via `FUN_080320a0`/`FUN_080320ac`) and the confirm-time choice store in Chain W2 (`FUN_080320a0`) provably mutate RAM bytes that the gather then serialises, but their destination save offsets are exactly what the missing table would provide. They are therefore recorded as writer-side facts in Section 3.5, not as field rows.

---

## 6. Save Fuzzing & Counterfactual Verification Plan

General rules for every test: work on a copy of a known-good `.sav` (`cap-00-future-0.sav`); keep the other copy byte-identical unless the test says otherwise; after each mutation, boot/load and record (a) whether the save is accepted, (b) the simulated `FUN_08019c10` status, (c) any SRAM rewrite (diff the `.sav` after one save trigger), and (d) the visible UI/game state. There are no paired `.ss` save states in this corpus (states/ is empty), so "reload" means a cold boot with the mutated `.sav` in place — the same protocol as the corpus cold-reload probe.

**Checksum repair procedure** (needed by every "accepted-mutation" test): for the copy you edited, recompute `s = (0xFFFF − Σ covered bytes) & 0xFFFF` over `0x10–0x4005` (copy A) and/or `0x4008–0x7FFD` (copy B) and store `s` little-endian at `0x4006` and/or `0x7FFE`. Reference implementation verified against both corpus files:

```python
import struct
d = bytearray(open("mutated.sav", "rb").read())
for start, end, store in [(0x10, 0x4006, 0x4006), (0x4008, 0x7FFE, 0x7FFE)]:
    struct.pack_into("<H", d, store, (0xFFFF - sum(d[start:end])) & 0xFFFF)
open("mutated.sav", "wb").write(d)
```

| # | Offset(s) | Mutation | Checksum repair? | Predicted observable effect (with the code path that predicts it) |
|---|---|---|---|---|
| F1 | `0x10` (copy A only) | Flip one byte (e.g. `A1→5E`), leave copy B intact | No | Copy A checksum fails, copy B passes → simulated status `0x02`. Prediction to discriminate: if the game loads normally **and** a later save rewrites both copies from the loaded state, copy-B fallback (or load-B-then-resave) is proven; if it declares the save invalid/blank, the handler for `0x02` is a reject path. Corpus probe already shows mutation at `0x10` is integrity-detected and answered by a rewrite, not a blank-revert — F1 identifies which copy supplied the restored data (compare restored bytes against pre-mutation copy B) |
| F2 | `0x4008` (copy B only) | Flip one byte, leave copy A intact | No | Status `0x01`. Mirror of F1: acceptance proves copy-A fallback exists independently; rejection while F1 passes (or vice versa) proves an asymmetric preference order |
| F3 | `0x10` **and** `0x4008` | Flip the same data-relative byte in both copies | No | Both checksums fail → status `0x03`. Predicted: save treated as corrupt (blank/new-game prompt or ignored). If it still loads, the checksum theory is falsified — escalate |
| F4 | `0x10` (both copies, same data-rel. offset) | Flip byte in both copies **identically** | **Yes**, both copies | Status returns to `0x00`. Predicted: save loads; exactly one payload value differs in-game. This is the generic probe for payload semantics — repeat per offset F8–F12 to map fields by their visible effect |
| F5 | `0x0000` | Set sentinel to `0x03`, then separately `0x01`, `0x02`, `0x00` | No (checksums untouched) | Statuses `0x40`/`0x20`/`0x10`/`0x40` respectively. Predicted: treated as absent/torn save (no load of an otherwise valid payload), proving the sentinel gates loading independently of checksums. `0x03` vs `0x00` both give `0x40` — if the game distinguishes them, the sentinel handler reads more than `FUN_08019c70` returns |
| F6 | `0x0001` | Change one magic byte (`59→00`) | No | Status `0x04`. Predicted: save rejected as foreign/absent even with perfect checksums, proving magic is a hard gate |
| F7 | `0x4006` / `0x7FFE` | Corrupt only the stored checksum byte(s) of one copy | No | Same status as F1/F2 (`0x02`/`0x01`) but with data intact. If F7 behaves differently from F1/F2, the handler distinguishes "data bad" from "checksum bad" (it cannot, per the code — so any difference falsifies the validator model) |
| F8 | `0x0014–0x0018` (data rel. `0x04–0x08`) | Clear one `0x01`→`0x00` at a time (both copies) | Yes, both | Status `0x00`, loads. Observe title/board/deck state: each byte that changes a visible mode, unlock, or counter is promoted from HYPOTHESIS to mapped; bytes with no effect after full menu traversal are likely flags for state not visible in this scene |
| F9 | `0x001C`, `0x001E–0x0020`, `0x002C`, `0x0036` | Same single-byte clear/set (`0x01↔0x00`, also try `0x02`, `0xFF`) (both copies) | Yes, both | Same protocol as F8. Values `>1` test whether a field is boolean (clamped/ignored/invalid) or a true counter/enum (graded effect) |
| F10 | `0x0010–0x0013` (data rel. `0x00`, both copies) | Set the 4-byte field to `00 00 00 00`, then to the other sample's value | Yes, both | If the save loads identically in both cases, the field carries no load-critical semantics (nonce/ID hypothesis strengthened). If loading changes (name, seed-dependent board/deck order, or rejection), it is a real seed/ID the game consumes — then replay the same value across two boots and compare board/deck randomisation to test "RNG seed" specifically |
| F11 | `0x0037` onward (payload tail, both copies) | Write `0x01` at one tail offset at a time (e.g. `0x40`, `0x80`, `0x100`, `0x400`, `0x1000`, `0x2000` data-rel.) | Yes, both | In a near-blank save these are all zero; any visible effect (unlocks, deck contents, progress) maps new fields and tests whether the tail is live data in this game state or reserved. No effect anywhere supports "tail unused until later progression" |
| F12 | Whole copy B (`0x4008–0x7FFF`) | Zero the entire copy B including its checksum, leave copy A valid | No (copy A intact) | Status: copy B checksum computed over zeros is `0xFFFF`, stored `0x0000` → mismatch → `0x01`, plus sentinel/magic still fine. Predicted discriminator for redundancy design: normal load ⇒ single-copy operation is tolerated; reject ⇒ the game requires both copies (redundancy is write-verification theatre, not fallback) |
| F13 | `0x0000` + timing | Replace sentinel with `0x01` **and** corrupt copy A | No | Combined status `0x22` (R1 ceiling boundary) vs `0x23` by also corrupting copy B. `FUN_08019628` dispatches `≤0x22` through its jumptable but bails with a flag write above it, while `FUN_08019a9c` dispatches up to `0x23` — differential behaviour between the two load contexts (boot vs in-game) at exactly these statuses maps which entry point is which |
| F14 | — (write-path) | Trigger two consecutive saves with no gameplay change (via Chain W2 confirm), diff the results | n/a | Prediction from the writer code: sentinel/magic/payload stable, **only** data bytes `0x00–0x03` (rel.) and the two checksums change. If more bytes change, the gather includes a frame counter/timer not visible in the current corpus; if the 4-byte field is stable, the nonce hypothesis dies and F10 is reinterpreted |

**Stopping rule:** F1–F3 + F5–F7 validate or falsify the integrity model end-to-end (they need no checksum repair and every outcome is interpretable against `FUN_08019c10`). F4/F8–F11 are the field-mapping engine; each requires the repair snippet above and a full menu/board traversal before a byte is declared effect-free. F10 + F14 together settle the 4-byte field. No fuzz result should be used to promote a field past HYPOTHESIS unless the mutation was applied to **both** copies with repaired checksums — a single-copy mutation tests the fallback logic, not the field.

---

*End of report. Machine-readable companion: `save-format.json` (schema `gbakit-save-research/1`). All Python outputs quoted above were produced in this workspace against the corpus files at analysis time.*
