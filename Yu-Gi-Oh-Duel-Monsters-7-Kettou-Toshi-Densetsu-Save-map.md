> **[← Back to Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu](Yu-Gi-Oh-Duel-Monsters-7-Kettou-Toshi-Densetsu)** · **[Save Data Index](Save-Data)** · Release Key: `AY7J-r0-a60ea170e5daaee6` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/yu-gi-oh-duel-monsters-7-kettou-toshi-densetsu/yu-gi-oh-duel-monsters-7-kettou-toshi-densetsu.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yu-gi-oh-duel-monsters-7-kettou-toshi-densetsu/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format — Clean-Room Reverse-Engineering Report

- **Title:** Yu-Gi-Oh! Duel Monsters 7 - Kettou Toshi Densetsu (Japan)
- **Release Key:** `AY7J-r0-a60ea170e5daaee6`
- **Game Code / Header Family:** `AY7J` / `AY7`
- **ROM SHA-256:** `a60ea170e5daaee64f475bedf3ae8ba94219d61dac0db98816c0b3b438a5e102`
- **Engine / SDK Community:** `comm-002`
- **Evidence used (only):** `saves/*.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (174 functions), `ghidra/save_related_functions.c` (5 MMIO seeds + neighbours, 8 functions), `ghidra/callgraph.json`, plus standard GBA hardware addresses from the packet. No third-party game-specific source was used.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: `MEDIUM`**

### Proven (verified by decompiled code AND `.sav` bytes — `CONFIRMED_VERIFIED`)

1. The save medium is **SRAM at `0x0E000000`**, 32 KiB (`SRAM 256K`). The formatter writes the entire chip in four `0x2000`-byte verified-write chunks (`0x0E000000`, `0x0E002000`, `0x0E004000`, `0x0E006000`) from a zeroed RAM mirror. No Flash command sequence (`0x5555`/`0x2AAA`) and no EEPROM/DMA3 (`0x040000D4`, `0x0D000000`) reference exists anywhere in `ghidra/decompiled.c` or `ghidra/save_related_functions.c` (grep: zero hits).
2. A 15-byte ASCII magic **`020322_DM7_KCEJ`** is stored at file offset `0x01` and is written by code (`FUN_08005ecc`, length `0xF`) and validated by code (`FUN_08005ee4`, byte-by-byte compare of 15 bytes read from SRAM against a ROM string).
3. The integrity value is a **16-bit byte-sum (`sum16`)**. `FUN_0801fffc` accumulates `s16 += (u8)*p++` over a RAM buffer. Recomputed in Python over payload copy A `sav[0x10:0x401E]`, the sum is **`0x112E`**, exactly matching the u16-LE stored at `0x401E` — and the identical value stored at `0x7FFE` for copy B (see §4 for the overlap caveat and full output).
4. The payload exists in **two byte-identical copies** (A at `0x0010`, B at `0x3FF0`, each `0x400E` bytes), differing only at the two bytes where copy A's checksum physically overlaps copy B's payload (see §2).
5. Byte `0x0000` is a **status/commit byte** that the formatter cycles `1 → 2 → 3 → 0` while writing copy A, copy B, and the header, leaving `0` (committed) in the observed save. The validator `FUN_08005a84` requires this byte to be `< 3`.

### Static-only (`CONFIRMED_STATIC` — in code, not observable in the two samples)

- The writer/validator call architecture in §3, including the exact state-decoding table of `FUN_08005a84` and the default-value initializers called by `FUN_08005d30` (e.g. constants `0x640`, `0x48`, `1`, a 40×u16 list copy, a `0x385`-byte table copy).
- The verified-write retry semantics (copy + compare, up to 3 attempts) of `FUN_08034230` / `FUN_08034094`.

### Hypotheses / unknowns (`HYPOTHESIS` / `UNKNOWN`)

- **Semantic labels** for payload sub-fields (card-collection counts, a 40-entry card-ID list, currency-like counters). Only two snapshots exist — one completely erased (`0xFF`) and one populated — so no gameplay delta can be correlated with any field. All semantics are inferred from byte shapes and initializer constants only.
- **Numeric RAM mirror addresses.** Every pointer in the decompilation is an unresolved `_DAT_0800xxxx` literal-pool symbol; this Ghidra export does not include the literal values. Therefore no field can be bound to a concrete `0x02xxxxxx`/`0x03xxxxxx` address from the available evidence. `save-format.json` honestly records `ram_addr: null` for all fields.
- **Seven leaf functions are missing** from the 174-function decompilation (they appear only as `func_0x…` calls and have no `callgraph.json` node): `0x08005dd8`, `0x08005e34`, `0x08005e5c`, `0x08005c3c`, `0x08005c64`, `0x08005b08`, `0x08005be4`, plus `0x08020310`. Their roles below are inferred from call sites and naming proximity, never from their bodies.
- The exact covered length constant of `FUN_0801fffc` (a `_DAT_` bound) and the destinations/lengths inside `FUN_08005ba4` / `FUN_08005bc4` are unresolved for the same literal-pool reason. The covered range in §4 is pinned empirically by the `.sav` verification, not by the constant.

Why not `HIGH`: the checksum, magic, medium, and geometry are verified, but field semantics, RAM addresses, slot-selection semantics, and the loader path rest on static inference and a single populated sample.

---

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM (`sram`) | Writes to `0x0E000000` in `FUN_08005c98`; PACKET "SRAM 256K" |
| Total size | 32768 bytes (`0x8000`) | Both `.sav` files; four `0x2000` writes cover `0x0E000000–0x0E007FFF` |
| SDK save tags in ROM | none detected | PACKET §1 |
| Erased / blank state | `0xFF` fill (`cap-00-future-0.sav` is 32768×`0xFF`) | Python byte histogram |
| Populated dominant fill | `0x00` (32497 of 32768 bytes in `cap-01-future-1.sav`) | Python byte histogram |
| Active spans (populated) | Header `0x00–0x0F`; sparse payload data up to `0x83C` in copy A (mirrored in copy B); checksums at `0x401E`, `0x7FFE`; remainder zero | Python run analysis; `saves/hexdump_and_diffs.txt` agrees |

### Slot geometry (offsets are `.sav` file offsets = SRAM offsets)

```
0x0000  ┌ status byte (0 = committed; 1/2/3 = write phase, see §3)
0x0001  │ magic "020322_DM7_KCEJ" (15 bytes)
0x0010  ├─ Payload copy A  (0x400E bytes: 0x0010–0x401D)
0x401E  │  checksum A: u16-LE sum16 of copy A payload
0x3FF0  ├─ Payload copy B  (0x400E bytes: 0x3FF0–0x7FFD)  ← starts 0x3FE0 after copy A
0x7FFE  └  checksum B: u16-LE, same value as checksum A
0x8000  end of SRAM
```

Facts and caveats:

- **Two copies, stride `0x3FE0`, deliberately overlapping.** Copy B begins `0x2E` bytes before copy A ends. Consequently the two checksum-A bytes at `0x401E–0x401F` are physically also payload bytes `+0x2E/+0x2F` of copy B. A byte-for-byte comparison of the two payloads (Python, §4) shows they are **identical at every one of the `0x400E` positions except those two overlapped bytes**. This is not corruption: the writer computes the checksum once from the RAM payload struct (before any SRAM checksum write) and stores that one value at both `0x401E` and `0x7FFE`, so on disk copy B "contains" copy A's checksum in its overlap window while its own stored checksum still encodes the pristine RAM payload.
- **No generation/sequence counter was found.** Neither copy carries an incrementing counter in the observed save: byte `0x0000` is a phase/commit flag (final value `0`), and no other header field differs between copies. Copy preference therefore cannot be counter-based; it is validity-based (next bullet). Confidence: `CONFIRMED_STATIC` for the absence in code paths traced; a counter inside the un-decoded payload cannot be excluded (`UNKNOWN`).
- **Selection rule (static inference).** `FUN_08005a84` returns a state in `{0,1,2,3}` from three validity inputs — magic OK (`FUN_08005ee4`), status byte `< 3` (`func_0x08005dd8`), and two per-copy integrity results (`func_0x08005e34`, `func_0x08005e5c`, bodies missing). `FUN_08005b44` dispatches on that state: `2 → func_0x08005c3c()`, `3 → func_0x08005c64()` (both missing; interpreted as the per-copy loaders/repairers). The boot dispatcher `FUN_08020258` treats state `0` as "no valid save" and falls through to the formatter `FUN_08005c98` when its sub-dialog also returns `0`. Which numeric state maps to copy A vs. copy B cannot be proven without the missing loader bodies: `HYPOTHESIS`.
- **Redundancy role.** Copy A is labelled `primary` and copy B `backup` in `save-format.json` solely because A shares the header block (status + magic at `0x00`) and is written first (phase byte `1` precedes A's chunk write, `2` precedes B's). The validator gives no proven priority; this labelling is `HYPOTHESIS`.
- **Cold-reload probe (PACKET):** the populated save survived reload (`save_preserved_on_load: true`, visual delta on load), consistent with both copies + checksums validating at boot.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses are Thumb functions in ROM (`0x08xxxxxx`). "How mapped" for every caller below is one of: (a) direct call instruction visible in `ghidra/decompiled.c`, cross-checked against `ghidra/callgraph.json` `callers`/`callees`; (b) call via an unresolved `func_0x…` symbol (address known, body absent); or (c) entry via an unrecovered jumptable (function has no static callers in the graph). The decompiler's `UNRECOVERED_JUMPTABLE` epilogues mean many true callers are invisible statically — "no callers" below means "none recoverable from this export", not "dead code".

### 3.1 Low-level hardware I/O drivers

| Function | Role | Evidence |
|---|---|---|
| `FUN_08033f2c` | BIOS SWI `0x0B` wrapper (CpuSet-class copy/fill; called as `func_0x08033f2c(src,dst,control)`) | Body is only `software_interrupt(0xb)` |
| `FUN_08033f34` | BIOS SWI `0x11` wrapper | Body is only `software_interrupt(0x11)` |
| `FUN_08033fc0` | Byte-copy loop `dst[i]=src[i]`; first programs a WAITCNT-class register (`*_DAT & mask \| 3`, cf. `0x04000204`) | Used only by `FUN_08034094` |
| `FUN_0803410c` | Second byte-copy loop, same WAITCNT-class prologue | Used only by `FUN_08034230` |
| `FUN_08034094` | **Verified SRAM write, variant 1:** up to 3× { `FUN_08033fc0` copy; `FUN_08034030` compare }; returns last compare result | Callees in code; `FUN_08034030` builds a stack copy of a helper routine and ends in `func_0x08036430(...)` |
| `FUN_08034230` | **Verified SRAM write, variant 2:** up to 3× { `FUN_0803410c` copy; `func_0x08036430` compare }; returns last compare result | This is the variant used for all multi-byte SRAM writes in the save cluster |
| `FUN_08034030` | Compare/verify helper for variant 1 (copies a code fragment to the stack, then calls `FUN_08036430` through it — consistent with executing a read/compare routine from RAM) | Static only |
| `FUN_08036430` | Unrecovered library routine (body is a bare jumptable in this export) used as the read/compare primitive by both write variants, by `FUN_08034030`, and by the magic reader `FUN_08005ee4` | `CONFIRMED_STATIC` existence; exact semantics `UNKNOWN` |
| `FUN_08034198` | SRAM-driver initialisation (copies two ROM code blocks into RAM, stores constants, programs WAITCNT-class register); sole caller is the stub `FUN_08005c8c` | Static only; not on the save path traced below |
| `FUN_08005c8c` | One-line wrapper: `func_0x08034198()`; no callers in graph | Static only |

There is **no** Flash unlock/erase sequence, **no** EEPROM serial bitstream, and **no** DMA3 (`0x040000D4`) programming anywhere in the corpus — the "SRAM byte-copy" branch of the packet's driver taxonomy is the one that applies, in two verified-write variants whose distinguishing prologue constants are literal-pool values this export does not resolve.

### 3.2 Checksum, serialization, and header routines

| Function | Role |
|---|---|
| `FUN_0801fffc` | **Checksum.** `s16 acc = 0; p = *_DAT_08020020; for (i=0; i <= _DAT_08020024; i++) acc += (u8)*p++; return acc;` — a byte-wise sum truncated to 16 bits over a contiguous RAM payload buffer (base and bound are unresolved literals). Called only from `FUN_08005c98` (as `func_0x0801fffc`). |
| `FUN_08020028` | **Serializer (pack).** Walks a table of `(src_ptr, length)` pairs at `_DAT_08020084` and concatenates the chunks contiguously at `*_DAT_08020088`. Called by `FUN_08005c98` after default-initialisation, immediately before the checksum — i.e. it assembles the contiguous RAM payload image that `FUN_0801fffc` sums and that the chunk writers flush. |
| `FUN_08005ecc` | **Magic writer.** `func_0x08034230(_DAT_08005edc, _DAT_08005ee0, 0xf)` — verified-writes 15 bytes (the ROM string `020322_DM7_KCEJ`) to SRAM. Destination literal unresolved; the `.sav` proves it lands at `0x0E000001`. |
| `FUN_08005ee4` | **Magic validator.** Reads 15 bytes from SRAM (`func_0x08036430(_DAT_08005f00, stack, 0xf, …)`) and compares them byte-by-byte against a ROM string (`_DAT_08005f08`); returns `1` iff all 15 match. Called by `FUN_08005a84`. |
| `FUN_08005dfc` | **Checksum writer A.** Verified-writes the u16 argument to `_DAT_08005e14` (2 bytes). `.sav` geometry proves the destination behaves as SRAM `+0x401E`. |
| `FUN_08005e18` | **Checksum writer B.** Same, to `_DAT_08005e30` → SRAM `+0x7FFE`. |
| `FUN_08005d84` | Writes status byte `1` to SRAM `+0` via `FUN_08034094`. |
| `FUN_08005da0` | Writes status byte `2` to SRAM `+0` via `FUN_08034230`. |
| `FUN_08005dbc` | Writes status byte `3` to SRAM `+0` via `FUN_08034230`. |
| `FUN_08005d68` | Writes status byte `0` to SRAM `+0` via `FUN_08034094` (final commit). |
| `FUN_08005ba4` | Chunk writer A: `func_0x08034230(*_DAT_08005bbc, _DAT_08005bb8, _DAT_08005bc0)` (src/dst/len all literal-pool). Inferred (from its position between status `1` and checksum-A write) to flush payload copy A. `CONFIRMED_STATIC` for the call; destination/length `UNKNOWN`. |
| `FUN_08005bc4` | Chunk writer B: identical shape; inferred to flush payload copy B (positioned between status `2` and checksum-B write). Same confidence split. |
| `func_0x08005dd8` | **Missing body.** Called by `FUN_08005a84`; result `& 0xFF` must be `< 3` and feeds the state bits as the status value. Inferred reader of SRAM byte `0`. |
| `func_0x08005e34` | **Missing body.** Called by `FUN_08005a84`; `& 1` becomes state bit 1. Inferred per-copy integrity validator (recompute/compare one copy's checksum). |
| `func_0x08005e5c` | **Missing body.** Same; `& 1` becomes state bit 0. Inferred validator for the other copy. |
| `func_0x08005c3c` | **Missing body.** Called by `FUN_08005b44` when the save state is `2`. Inferred loader/repairer for one copy. |
| `func_0x08005c64` | **Missing body.** Called by `FUN_08005b44` when the save state is `3`. Inferred loader/repairer for the other copy. |
| `func_0x08005b08` | **Missing body.** Called by `FUN_08020258` with the fresh result of `FUN_08005a84()` on the "valid save" path. Inferred load/apply entry. |
| `func_0x08005be4` | **Missing body.** Called by `FUN_08020258` right after `func_0x08005b08`. Inferred post-load step. |
| `func_0x08020310` | **Missing body.** Called by `FUN_08020258` when `FUN_08005a84() != 0`; its return decides format-vs-load. |

### 3.3 The formatter / save creator — `FUN_08005c98`

Sole static caller: `FUN_08020258`. Exact sequence (all steps visible in `ghidra/decompiled.c` and duplicated in `ghidra/save_related_functions.c`):

1. `uVar2 = *_DAT_08005d28` (RAM mirror base, unresolved), zero-fill a mirror field via `func_0x08033f2c(stack_zero, uVar2, _DAT_08005d2c)`.
2. Flush the mirror to the **whole SRAM** with four verified writes: `func_0x08034230(uVar2, 0x0E000000, 0x2000)`, `…0x0E002000…`, `…0x0E004000…`, `…0x0E006000…`. At this point SRAM is a zero image (this is also why an interrupted format leaves a zeroed, magic-less chip that the validator rejects).
3. `FUN_08005d30()` — initialise the in-RAM save struct to new-game defaults (see §3.5).
4. `FUN_08020028()` — pack the scattered RAM fields into the contiguous payload image.
5. `uVar1 = func_0x0801fffc()` — compute `sum16` over the packed payload.
6. `FUN_08005d84()` status `=1`; `FUN_08005ba4()` flush chunk A; `FUN_08005dfc(uVar1)` store checksum A; `FUN_08005da0()` status `=2`; `FUN_08005bc4()` flush chunk B; `FUN_08005e18(uVar1)` store checksum B (same value); `FUN_08005dbc()` status `=3`; `FUN_08005ecc()` write magic; `FUN_08005d68()` status `=0` (commit).

Interpretation (`CONFIRMED_STATIC` for the sequence; semantics `HYPOTHESIS`): this is the **create/format path** for a new save, not a general "save progress" routine — no other SRAM writer exists in the corpus, so routine gameplay saving either re-uses the `FUN_08005ba4`/`FUN_08005bc4` + checksum-writer tail through unrecovered jumptable callers, or was not captured by the trace-guided decompilation. The in-RAM struct is mutated (step 3 defaults, or by gameplay) **before** the pack step (`FUN_08020028`) and checksum step; the on-disk mutation order is strictly: whole-chip zero flush → copy A → checksum A → copy B → checksum B → magic → committed status. A power loss mid-sequence leaves a detectable state: status `1`/`2`/`3`, a missing/stale magic, or a copy whose checksum fails — all inputs to `FUN_08005a84`.

### 3.4 Validator and dispatchers

**`FUN_08005a84` (save-state validator)** — callers: `FUN_08005b44`, `FUN_08020258` (both confirmed in code and graph). Logic:

```c
state_bits = 0xFF;
if (FUN_08005ee4() != 0) {                    // magic "020322_DM7_KCEJ" matches
    s = func_0x08005dd8() & 0xFF;             // status byte reader (missing body)
    if (s < 3)
        state_bits = ((s & 3) << 2) | ((func_0x08005e34() & 1) << 1) | (func_0x08005e5c() & 1);
}
return decode(state_bits);
```

Decoded return table (traced branch-by-branch from the decompiled comparisons; `CONFIRMED_STATIC`):

| combined bits (status≪2 \| a≪1 \| b) | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | other/`0xFF` |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| returned state | 0 | 3 | 2 | 1 | 0 | 3 | 0 | 3 | 0 | 0 | 2 | 2 | 0 |

For the observed save (status `0`, magic OK, both copy checksums OK → combined `0b011 = 3`) the predicted state is **`1`**. Any checksum failure, status `≥ 3`, or magic mismatch collapses most combinations to `0` ("no usable save"), with states `2`/`3` reserved for specific single-sided validity patterns. Which of `func_0x08005e34`/`func_0x08005e5c` belongs to copy A vs. B is `UNKNOWN` (bodies missing).

**`FUN_08005b44` (load dispatcher)** — no static callers. `s = FUN_08005a84(); if (s == 2) func_0x08005c3c(); else if (s == 3) func_0x08005c64();` Inferred: states 2 and 3 select different copy loaders/repair paths (`HYPOTHESIS`).

**`FUN_08020258` (boot/title dispatcher)** — no static callers (entry via jumptable/main loop). Chain:

```c
if (FUN_08005a84() == 0) c = func_0x08020294();       // present in decompiled.c: menu/new-game flow
else                     c = func_0x08020310();       // missing body
if (c == 0) FUN_08005c98();                           // format / create save
else { func_0x08005b08(FUN_08005a84()); func_0x08005be4(); }  // load path (missing bodies)
func_0x08020500();
```

`FUN_08020294` itself (decompiled) runs a menu loop calling `FUN_080038bc`, `FUN_08003928`, `FUN_0801ff24`, `func_0x08031a78`, `func_0x080204a0`, `FUN_0801ffe4`, `func_0x08020518` — UI/state-machine plumbing with no SRAM access; it is the "no save / new game" branch, not a save reader.

### 3.5 How the in-RAM struct is mutated before flushing — `FUN_08005d30` callees

`FUN_08005d30` (no static callers; called by `FUN_08005c98`) invokes, in order (targets are unresolved `_DAT_` RAM addresses — effects described by shape, `CONFIRMED_STATIC`):

| Callee | Effect on RAM struct |
|---|---|
| `FUN_08001bf4` | Zeroes 9 bytes at one RAM field via `FUN_08038aa0` (byte-zero loop) |
| `FUN_08004134` | Copies `0x385` (901) bytes from one RAM/ROM address to another — a default table (identical twin `FUN_0801a524` does the same copy and is *not* called here) |
| `func_0x08013abc` → `FUN_08013abc` | Copies `0x28` (40) u16 values to `dst+10` — a default 40-entry u16 list (compare the 40×u16 field at sav `0x3D2`, §5) |
| `FUN_0801377c` | Stores constant `0x640` (1600) to one field (compare sav field at `0x41C–0x421` region and list tail) |
| `FUN_08013800` | Stores constant `0x48` (72) to one field (compare the `0x48` byte at sav `0x422`) |
| `FUN_08015900` | Zeroes a strided array (`0x19` iterations over u16 pairs) |
| `FUN_080182cc` | Stores byte `1` to one field |
| `FUN_080181cc` | Stores two u32 constants to adjacent fields |
| `func_0x08031b80` → `FUN_08031b80` | Stores byte `1` to one field |
| `FUN_08031340` | Zeroes `0x32` (50) bytes |
| `FUN_08031a34` | Zeroes 2 bytes |

After `FUN_08005d30`, `FUN_08020028` packs the struct (table-driven scatter-copy) and `FUN_0801fffc` sums it. During normal play (outside this traced corpus) gameplay code must mutate the same RAM fields directly and re-run the pack → checksum → `FUN_08005ba4`/`FUN_08005bc4` + `FUN_08005dfc`/`FUN_08005e18` flush tail; those gameplay writers are **not** in the 174-function corpus and are recorded as `UNKNOWN` rather than invented.

### 3.6 Caller-chain summary

1. **Boot/load:** `FUN_08020258` → `FUN_08005a84` → (`FUN_08005ee4`, `func_0x08005dd8`, `func_0x08005e34`, `func_0x08005e5c`) → state; then `func_0x08020310`/`FUN_08020294` decides → `func_0x08005b08(state)`, `func_0x08005be4()` (load) **or** `FUN_08005c98` (format).
2. **Load dispatch (alternate entry):** `FUN_08005b44` → `FUN_08005a84` → `func_0x08005c3c` (state 2) / `func_0x08005c64` (state 3).
3. **Format/create:** `FUN_08005c98` → `FUN_08033f2c` (zero mirror) → `FUN_08034230`×4 (whole-chip flush) → `FUN_08005d30` (defaults: `FUN_08004134`, `FUN_08013abc`, `FUN_0801377c`, `FUN_08013800`, `FUN_08015900`, `FUN_080182cc`, `FUN_080181cc`, `FUN_08031b80`, `FUN_08031340`, `FUN_08031a34`, …) → `FUN_08020028` (pack) → `FUN_0801fffc` (sum16) → `FUN_08005d84`/`FUN_08005ba4`/`FUN_08005dfc`/`FUN_08005da0`/`FUN_08005bc4`/`FUN_08005e18`/`FUN_08005dbc`/`FUN_08005ecc`/`FUN_08005d68`.
4. **Driver init (off the traced save path):** `FUN_08005c8c` → `FUN_08034198`.

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

| Property | Value |
|---|---|
| Bytes (hex) | `30 32 30 33 32 32 5F 44 4D 37 5F 4B 43 45 4A` |
| ASCII | `020322_DM7_KCEJ` |
| File offset | `0x0001`, length 15 (`0xF`) |
| Writer | `FUN_08005ecc` → `FUN_08034230(src_ROM_string, SRAM+1, 0xF)` (destination literal unresolved; offset proven by `.sav`) |
| Validator | `FUN_08005ee4` — reads 15 SRAM bytes via `FUN_08036430`, compares each against the ROM string, returns `1` only if all 15 match |
| Verified in code | Yes (`CONFIRMED_VERIFIED`) |
| Verified in `.sav` | Yes — `cap-01-future-1.sav` contains the string at offset 1; `cap-00-future-0.sav` (blank `0xFF`) contains it nowhere |
| Other magics | None. The status byte at `0x0000` is not part of the magic (the validator reads exactly `0xF` bytes starting after it, and the formatter writes the magic only in phase 3, after both payload copies) |

Decompiled proof (`FUN_08005ee4`, abridged):

```c
uVar5 = 1;
func_0x08036430(_DAT_08005f00, acStack_18, 0xf, *_DAT_08005f04);   // read 15 bytes from SRAM
pcVar1 = acStack_18; pcVar2 = _DAT_08005f08;                      // ROM string
while (*pcVar1 == *pcVar2) { if (0xe < ++uVar3) return 1; ... }
return 0;
```

### 4.2 Checksum algorithm

- **Algorithm:** `sum16` — plain additive sum of unsigned bytes, truncated to 16 bits. No seed, no complement, no XOR folding, no CRC polynomial.
- **Formula:** `stored_u16le = ( Σ byte[i] for i in covered_range ) mod 65536`
- **Covered range (copy A):** file offsets `[0x0010, 0x401E)` — i.e. the entire `0x400E`-byte payload, excluding the 16-byte header (status + magic) and excluding the stored checksum itself. Copy B uses the identical payload bytes at `[0x3FF0, 0x7FFE)`.
- **Stored offsets / size:** u16 little-endian at `0x401E` (copy A) and `0x7FFE` (copy B), written by `FUN_08005dfc` / `FUN_08005e18` from the single value returned by `FUN_0801fffc`.
- **Endianness:** stored little-endian (`2E 11` = `0x112E`); the accumulator in code is a signed `short`, whose bit pattern is identical to the unsigned sum mod 65536.
- **Why the header is excluded:** it could not be otherwise — in `FUN_08005c98` the checksum is computed from the RAM payload (`FUN_08020028` pack output) **before** the magic is written to SRAM, and summing the on-disk header (`0x00` + magic ASCII) would give `0x14FA ≠ 0x112E`. The Python check below confirms the header-excluded range is the one that matches.

Decompiled proof (`FUN_0801fffc`, abridged):

```c
sVar3 = 0;                                   // short accumulator
pbVar1 = (byte *)*_DAT_08020020;             // payload base (literal unresolved)
uVar2 = 0;
do { sVar3 = sVar3 + (ushort)*pbVar1; pbVar1++; uVar2++; }
while (uVar2 <= _DAT_08020024);              // count = bound+1 bytes (literal unresolved)
return sVar3;
```

### 4.3 Python verification against the real `.sav` files (actual output)

Script: `/tmp/verify_save.py` (run in this workspace; reproduced in §6.3).

```
saves/cap-00-future-0.sav 32768 2d864c0b789a4321 magic@ -1 status_byte= 255
saves/cap-01-future-1.sav 32768 3292f41cf9c1265b magic@ 1 status_byte= 0
copyA covered [0x10,0x401e) computed=0x112e stored=0x112e
copyB(raw, incl. A-checksum overlap) computed=0x116d stored=0x112e
copyB (RAM-view, overlap=payload zeros) computed=0x112e stored=0x112e match=True
A sum match: True
header-included sum (magic in file) would be: 0x14fa != stored -> header excluded / zero in RAM at compute time
payload copies A vs B: len 0x400e diff offsets (A-abs): ['0x3e', '0x3f']
u16@0x814= 0x1f4 byte@0x83c= 1 byte@0x422= 0x48 u16s@0x3ce= ['0x31a', '0xc3']
card-list first/last u16@0x3d2: ['0x150', '0x152', '0x189', '0x18f', '0x195', '0x1b4'] ... ['0x66', '0x337', '0x640', '0x0']
```

Reading of the copy-B line: summing copy B's **on-disk** bytes naively yields `0x116D`, exactly `0x112E + 0x3F`, where `0x3F = 0x2E + 0x11` is the byte-sum of copy A's stored checksum sitting in B's overlap window (§2). Replacing those two overlapped bytes with the pristine payload bytes the writer summed in RAM (`0x00, 0x00`, equal to copy A's bytes at `0x003E–0x003F`) reproduces `0x112E` exactly. Both stored checksums therefore verify under the writer's computation model. This also proves the checksum is computed **from RAM, once**, not per-copy from SRAM.

For the blank sample there is nothing to verify: no magic, status `0xFF (≥ 3)`, so `FUN_08005a84` returns `0` and the boot path offers format/new-game — consistent with `FUN_08005c98` being the first writer to touch a blank chip.

Confidence: checksum formula, covered range (copy A), stored offsets, and magic are `CONFIRMED_VERIFIED`. The precise RAM-side count constant of `FUN_0801fffc` remains `CONFIRMED_STATIC`-bounded (any covered end between the last non-zero payload byte `0x83C` and `0x401E` gives the same sum on this sample because the tail is zero; the `[0x10,0x401E)` end is chosen because it is exactly the stored-checksum offset, i.e. payload length `0x400E`).

---

## 5. Complete Field Map Table

Conventions: offsets are `.sav`/SRAM offsets. "Copy B offset" = A offset + `0x3FE0` for payload fields (copy B spans `0x3FF0–0x7FFD`, checksums at `0x7FFE`). RAM mirror address is `null`/unknown for every field — all RAM pointers in this Ghidra export are unresolved `_DAT_` literals (§1). Writers/readers list only functions evidenced in the corpus; `func_0x…` denotes a called-but-not-decompiled function. Observed values are from `cap-01-future-1.sav` (populated) unless noted; `cap-00-future-0.sav` is uniformly `0xFF`.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` | 1 | u8 (status/commit) | unknown (null) | `FUN_08005d84` (=1), `FUN_08005da0` (=2), `FUN_08005dbc` (=3), `FUN_08005d68` (=0), all called by `FUN_08005c98` | `func_0x08005dd8` (missing) via `FUN_08005a84` | `0x00` (committed); `0xFF` in blank sample | CONFIRMED_VERIFIED | Written 1→2→3→0 around copy-A write, copy-B write, magic write during format; validator requires `<3` and feeds it into the state bits. Any non-zero residue marks an interrupted write |
| `0x0001` | 15 | ascii | unknown (null) | `FUN_08005ecc` via `FUN_08034230`, called by `FUN_08005c98` | `FUN_08005ee4` via `FUN_08005a84` | `020322_DM7_KCEJ` | CONFIRMED_VERIFIED | Verified-written once per format, after both payload copies and checksums, before final status commit; compared byte-by-byte on every validation |
| `0x0010` | `0x3BE` (958) | bytes (one u8 per index) | unknown (null) | `FUN_08005ba4` (inferred flush) via `FUN_08005c98`; packed by `FUN_08020028` | `func_0x08005c3c` / `func_0x08005c64` (missing, inferred) | 42 bytes = `0x01`, rest `0x00`; set indices (rel. to `0x10`): `0x42,0x51,0xA2,0xB4,0xC2,0xE0,0xF9,0xFE,0x126,0x15A,0x1C2–0x1C4,0x1C7,0x1C8,0x1D3,0x1D4,0x1DF,0x1E5,0x1ED,0x1F5,0x20E,0x214,0x21D,0x21E,0x221,0x22C,0x231,0x245,0x248,0x256,0x25C,0x25D,0x267,0x26C,0x2B4,0x2BD,0x316,0x339,0x341,0x370,0x392` | HYPOTHESIS (bytes CONFIRMED_VERIFIED) | Byte-per-index array at payload start. Shape (sparse 0/1, one per index) fits per-card ownership/count flags, but with one populated sample the semantics cannot be distinguished from e.g. event flags. Updated in RAM during play, packed by `FUN_08020028`, flushed wholesale — no per-field writer exists in the corpus |
| `0x03CE` | 4 | u16_le ×2 | unknown (null) | `FUN_08005ba4` (inferred flush) via `FUN_08005c98` | inferred loaders (missing) | `0x031A`, `0x00C3` | HYPOTHESIS | Header pair immediately preceding the u16 list at `0x3D2`; candidate count/length fields for that list or its source data. No writer distinguishes them in the corpus |
| `0x03D2` | 80 | u16_le ×40 | unknown (null) | `FUN_08013abc` writes a default 40×u16 list in RAM (via `FUN_08005d30`); flushed by `FUN_08005ba4` (inferred) | inferred loaders (missing) | Sorted-ascending run `0x0150,0x0152,0x0189,0x018F,0x0195,0x01B4,0x01CC,0x01DB,0x01F2,0x01F8,0x01FA,0x0204,0x0205,0x020F,0x0218,0x021C,0x0220,0x0223,0x0224,0x0225,0x022C,0x022E,0x0233,0x0242,0x0243,0x024F,0x0256,0x025A,0x0263,0x0274,0x027B,0x0284,0x02A9` (33 entries), then `0x0300,0x0315,0x02B5,0x0066,0x0337,0x0640,0x0000` | HYPOTHESIS | 40-entry u16 list whose entry count exactly matches `FUN_08013abc`'s `0x28`-entry default copy. ID-shaped values (mostly `0x150–0x2A9`) fit a deck/card-ID list; the unsorted tail and the `0x0640` entry warn that the last entries may instead be adjacent scalar fields — boundaries inside the tail are UNKNOWN |
| `0x0422` | 1 | u8 | unknown (null) | Flushed by `FUN_08005ba4` (inferred); RAM default `0x48` stored by `FUN_08013800` via `FUN_08005d30` | inferred loaders (missing) | `0x48` (72) | HYPOTHESIS | Single byte immediately after the 40×u16 list. Its value equals the `FUN_08013800` default constant, suggesting this RAM field survives from new-game defaults in this early save; which field it is semantically is UNKNOWN |
| `0x0423` | `0x6B` (107) | bytes (reserved/zero) | unknown (null) | `FUN_08005ba4` (inferred flush) | inferred loaders (missing) | all `0x00` | UNKNOWN | Zero gap between the list region and the flag at `0x48E`; no code in the corpus addresses it distinctly |
| `0x048E` | 1 | u8 | unknown (null) | `FUN_08005ba4` (inferred flush) | inferred loaders (missing) | `0x01` | HYPOTHESIS | Isolated `1` in a zero field. Two `FUN_08005d30` callees store byte `1` into RAM fields (`FUN_080182cc`, `FUN_08031b80`), so a default-on flag is plausible; semantics UNKNOWN |
| `0x048F` | `0x385` (901) | bytes (table) | unknown (null) | `FUN_08004134` copies a `0x385`-byte default table in RAM (via `FUN_08005d30`); flushed by `FUN_08005ba4` (inferred) | inferred loaders (missing) | all `0x00` | HYPOTHESIS | Region length exactly equals `FUN_08004134`'s copy length (`0x385`), a striking size match, but with all-zero content and unresolved RAM addresses the alignment cannot be proven |
| `0x0814` | 2 | u16_le | unknown (null) | `FUN_08005ba4` (inferred flush) | inferred loaders (missing) | `0x01F4` (500) | HYPOTHESIS | Only multi-byte scalar inside the payload outside the list region. A round value (500) fits a currency/points counter; no writer in the corpus stores `500` distinctly, and one sample cannot confirm — treat as counter candidate only |
| `0x0816` | `0x26` (38) | bytes (reserved/zero) | unknown (null) | `FUN_08005ba4` (inferred flush) | inferred loaders (missing) | all `0x00` | UNKNOWN | Zero gap before the flag at `0x83C` |
| `0x083C` | 1 | u8 | unknown (null) | `FUN_08005ba4` (inferred flush) | inferred loaders (missing) | `0x01` | HYPOTHESIS | Last non-zero payload byte. Same default-on-flag hypothesis as `0x48E` (cf. `FUN_080182cc`/`FUN_08031b80` storing `1`); semantics UNKNOWN |
| `0x083D` | `0x37E1` (14305) | bytes (reserved/zero tail of payload) | unknown (null) | `FUN_08005ba4` (inferred flush) | inferred loaders (missing) | all `0x00` | CONFIRMED_STATIC (as payload extent) | Zero tail of the `0x400E`-byte payload. Its extent is fixed by the checksum verification (§4): the covered range must end at the checksum offset `0x401E`, and every byte here contributes `0` to the sum on this sample |
| `0x401E` | 2 | u16_le (checksum A) | unknown (null) | `FUN_08005dfc` with value from `FUN_0801fffc`, via `FUN_08005c98` | `func_0x08005e34` / `func_0x08005e5c` (missing, inferred) via `FUN_08005a84` | `0x112E` (`2E 11`) | CONFIRMED_VERIFIED | sum16 over `[0x10,0x401E)`; written after copy A flush, before status advances to `2`. Physically overlaps copy B payload bytes `+0x2E/+0x2F` (§2) |
| `0x3FF0` | `0x400E` (16398) | bytes (payload copy B, duplicate of `0x0010` field block) | unknown (null) | `FUN_08005bc4` (inferred flush) via `FUN_08005c98`; packed by `FUN_08020028` | `func_0x08005c3c` / `func_0x08005c64` (missing, inferred) | Byte-identical to copy A except at `0x401E–0x401F` (copy A's checksum, inside B's window); all sub-fields mirror the A rows above at offset `+0x3FE0` (list at `0x43AE`, scalar `0x01F4` at `0x47F4`, last flag at `0x481C`) | CONFIRMED_VERIFIED (duplication); HYPOTHESIS (backup role) | Written after checksum A, under status `2`. Its sub-fields are not separately itemised in `save-format.json` beyond this row and the checksum row, to avoid double-counting hypotheses |
| `0x7FFE` | 2 | u16_le (checksum B) | unknown (null) | `FUN_08005e18` with the same `FUN_0801fffc` value, via `FUN_08005c98` | `func_0x08005e34` / `func_0x08005e5c` (missing, inferred) via `FUN_08005a84` | `0x112E` (`2E 11`) | CONFIRMED_VERIFIED | sum16 over the pristine (RAM-view) payload; on-disk naive sum differs by the overlap artifact (§4.3). Written after copy B flush, before status advances to `3` and the magic is written |

Notes on completeness: every byte of the 32 KiB file is accounted for — header (`0x00–0x0F`), payload copy A (`0x10–0x401D`), checksum A (`0x401E–0x401F`), payload copy B (`0x3FF0–0x7FFD`, overlapping A's checksum window), checksum B (`0x7FFE–0x7FFF`). There is no third copy, no footer, and no hidden trailer: outside the spans above the populated save is entirely `0x00`, and the PACKET profile confirms a single active range `0x0–0x7FFF` with one magic string.

---

## 6. Save Fuzzing & Counterfactual Verification Plan

**Constraint from the corpus:** `states/` contains **0 paired save states** for this title, so no `.ss` reload harness exists in the workspace. Every test below is therefore specified as: mutate a copy of `cap-01-future-1.sav`, optionally repair checksums (recipe in §6.3), load the mutated `.sav` cold in a GBA emulator with the matching ROM (SHA-256 in §1 header), and observe (a) whether the boot path accepts, repairs, or rejects the save — this discriminates the `FUN_08005a84` state table — and (b) the predicted field-level effect. None of these predictions has been executed here; they are falsifiable predictions, not results.

### 6.1 Integrity / selection tests (no checksum repair unless stated)

| # | Mutation | Repair? | Predicted observable outcome (what it proves) |
|---|---|---|---|
| F1 | Flip one magic byte, e.g. `0x0005: '2'→'3'` | No | `FUN_08005ee4` fails → state `0` → boot behaves as blank: new-game/format offer (`FUN_08020258` → `FUN_08020294` branch), progress ignored. Proves magic is a hard gate |
| F2 | Set status `0x0000 = 0x01` (also try `0x02`, `0x03`, `0xFF`) | No | `0x01`/`0x02`: combined bits shift (status≪2), predicted state changes away from `1` — watch for copy-repair behaviour or rejection. `0x03`/`0xFF`: `func_0x08005dd8` result `≥3` → state `0` → treated as no save. Proves status is an interrupted-write marker, not a slot selector |
| F3 | Corrupt one copy-A payload byte only, e.g. `0x0814: 0xF4→0xF5` | No | Copy-A checksum fails, copy B valid → nonzero combined bits → state `2` or `3` (per §3.4 table) → `FUN_08005b44`-style dispatch loads/repairs from B; gameplay should show the **original** value (500), and a subsequent in-game save should re-write A. Proves per-copy fallback and identifies which state = "A bad" |
| F4 | Corrupt one copy-B payload byte only, e.g. `0x47F4: 0xF4→0xF5` (skip `0x401E–0x401F`, which is A's checksum) | No | Mirror of F3 with the opposite state. If both F3/F4 load the good copy, copy priority is validity-based, not fixed. If one direction instead rejects the save, that copy is primary-only |
| F5 | Corrupt the **same logical byte in both copies** (`0x0814` and `0x47F4`) | No | Both checksums fail → combined `…00` → state `0` → save rejected/formatted despite intact magic. Proves the checksum, not the magic alone, gates loading |
| F6 | Zero both stored checksums (`0x401E`, `0x7FFE`) without touching payload | No | Same prediction as F5 (stored `0x0000` ≠ computed `0x112E`). Confirms validators recompute-and-compare rather than trusting any stored flag |
| F7 | Corrupt copy A, then **repair only checksum A** (§6.3) | Yes (A) | Save loads with the mutated A value (e.g. counter shows 501 if F3's byte is used) **unless** the loader cross-compares copies. If it instead loads B's value, an A/B consistency check exists beyond the checksums — a new finding that would revise §2 |
| F8 | Truncate/erase simulation: fill `0x0000–0x7FFF` with `0xFF` (= `cap-00`) and, separately, with `0x00` | No | `0xFF`: state `0` (magic fail + status ≥3) → format path. `0x00`: magic fails (all-zero ≠ string) → also state `0`. Proves no "all-zero is valid empty save" shortcut |

### 6.2 Field-semantics tests (always repair BOTH checksums after mutating, §6.3; mutate both copies identically unless probing copy priority)

| # | Mutation | Predicted observable outcome (what it proves) |
|---|---|---|
| G1 | Set one clear index byte `0x0010+0x42` region neighbour, e.g. offset `0x0053: 0x00→0x01`; in a second run set an already-set byte to `0x02` and to `0x00` | If the §5 array is per-card ownership/counts: a new card appears in the collection/trunk UI (count 1), `0x02` shows two copies or is clamped, clearing removes it. No UI change refutes the card hypothesis and points to event flags |
| G2 | Change list entry `0x03D2: 0x0150→0x0151` (first u16 of the 40-entry list) | If it is a deck list: the corresponding deck slot shows the neighbouring card ID. If instead a collection screen changes, the list is a trunk/owned list. No change anywhere → the list is derived/cached data, weakening §5's deck hypothesis |
| G3 | Change `0x0814: 0x01F4 (500) → 0x03E8 (1000)`, then `→ 0xFFFF` | If it is currency/DP: the wallet display follows the value (and may clamp at `0xFFFF`). No visible change → it is an internal counter (e.g. wins/points) to correlate with a duel result screen instead |
| G4 | Set `0x03CE: 0x031A→0x031B` and separately `0x03D0: 0x00C3→0x00C4` | Tests whether the header pair are counts tied to the list (UI list length/order changes, or a crash/reject if they are length fields the loader trusts). A reject here also warns the loader bounds-checks against them |
| G5 | Clear flag `0x048E: 0x01→0x00` and, separately, `0x083C: 0x01→0x00` | Watch for a tutorial/intro re-trigger, a locked menu becoming locked again, or no effect. Any repeatable UI delta names the flag's subsystem; no delta keeps them as default-on markers |
| G6 | Set `0x0422: 0x48→0x49` | If this byte is the `FUN_08013800`-defaulted field, a small numeric UI value (page, index, volume-class setting) should move by one; observing which screen changes binds the field |
| G7 | After any single-field mutation above, save in-game, then diff the new `.sav` against the mutated input | The game should rewrite **both** copies identically and refresh both checksums to the same new `sum16`, with status returning to `0x00`. Any field the game rewrites to its old value is derived data; any field it preserves is authoritative — this is the strongest available probe of the pack layout (`FUN_08020028`) short of RAM tracing |
| G8 | Write a deliberately inconsistent pair: copy A counter `0x0814=1000` (repaired A checksum), copy B counter untouched (valid B checksum) | Both copies individually valid but semantically different. Whichever value the game displays identifies the preferred copy and directly tests §2's `primary`/`backup` labelling; a reject implies a cross-copy consistency check |

### 6.3 Checksum repair recipe (exact)

The writer computes **one** value from the RAM payload and stores it at both checksum offsets. To repair a mutated file so both copies validate under that model:

```python
import struct
d = bytearray(open('mutated.sav','rb').read())
# 1) make the logical payload copies identical (copy A at 0x10 is the reference)
d[0x3FF0:0x7FFE] = d[0x10:0x401E]
# 2) compute sum16 over copy A payload and store it at both checksum offsets
s = sum(d[0x10:0x401E]) & 0xFFFF
struct.pack_into('<H', d, 0x401E, s)
struct.pack_into('<H', d, 0x7FFE, s)
# 3) ensure the committed status
d[0x00] = 0x00
open('mutated.sav','wb').write(d)
```

Note the deliberate ordering: step 1 copies A's payload over B **including** the window at `0x401E`, and step 2 then writes checksum A over those two bytes — reproducing exactly the on-disk overlap artifact of §2/§4.3 (a naive verifier summing copy B raw will then read `stored + 0x3F`; that is expected, cf. §4.3). If a future loader is found to sum copy B raw instead, repair B independently as `sum(d[0x3FF0:0x7FFE])` stored at `0x7FFE` after step 1 — F3/F4/F7 discriminate which model the loader uses.

### 6.4 Verification script actually executed for this report

The output quoted in §4.3 was produced in this workspace by:

```bash
python3 /tmp/verify_save.py
```

where `/tmp/verify_save.py` computes both file hashes, locates the magic, evaluates `sum16` over `[0x10,0x401E)` and `[0x3FF0,0x7FFE)` (raw and RAM-view), diffs the two payload copies byte-by-byte, and prints the candidate scalar fields (`0x814`, `0x83C`, `0x422`, `0x3CE`, `0x3D2`). Its full logic is: `sum(d[a:b]) & 0xFFFF` compared against `struct.unpack_from('<H', d, stored_offset)[0]`. Re-running it against any future mutated save (before repair) is the fastest oracle for whether a mutation touched covered bytes: the computed value must move by exactly the byte delta, and the stored value must not.
