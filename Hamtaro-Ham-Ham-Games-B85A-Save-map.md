> **[← Back to Hamtaro - Ham-Ham Games](Hamtaro-Ham-Ham-Games-B85A)** · **[Save Data Index](Save-Data)** · Release Key: `B85A-r0-2b20acddd425242b` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/hamtaro-ham-ham-games-b85a/hamtaro-ham-ham-games-b85a.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hamtaro-ham-ham-games-b85a/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — Hamtaro - Ham-Ham Games (Japan, USA) (En,Ja)

- Release key: `B85A-r0-2b20acddd425242b`, game code `B85A`, header family `B85`, community `comm-001`
- ROM SHA-256: `2b20acddd425242b088b1aa19721c06ae886281a37d11dd87ef59f0db271e4d1`
- Corpus: `saves/cap-00-future-0.sav` (blank/erased state), `saves/cap-01-future-1.sav` (populated state); `ghidra/decompiled.c` (399 functions), `ghidra/save_related_functions.c` (9 functions), `ghidra/callgraph.json`
- Clean-room basis: only the files above plus standard GBA hardware map (SRAM `0x0E000000`, EWRAM `0x02000000`, IWRAM `0x03000000`). No third-party game data was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven by both code and `.sav` bytes (`CONFIRMED_VERIFIED`):

- The save medium is 32 KiB SRAM (`SRAM 256K`); every `.sav` is exactly 32768 bytes with erased fill `0xFF`.
- There is **one logical save**, stored as **59 chunks** (descriptor table stride `0x18`, span `0x588 = 59 × 24`, loop bound `0x3B`) written **twice**: a primary copy and a byte-identical backup copy at SRAM offset `+0x3E00`.
- The populated snapshot contains the ASCII magic `Hamtaro\0` at file offsets `0x200` (primary) and `0x4000` (backup), and the stored checksum pair `0x4D49 / 0xB2B6` satisfies `0xB2B6 == ~0x4D49` in **both** copies.
- The blank snapshot is the erased state: only the 332-byte global header at offset `0x0000` was ever written (all zero); everything else is `0xFF`. The game treats this as "no save" (magic test fails) and initialises a new save.

Proven by code only (`CONFIRMED_STATIC`):

- The integrity algorithm is a 16-bit additive byte sum over the 59 chunk buffers with a ones'-complement shadow word (Section 4), recomputed by `FUN_08002f84`, validated by `FUN_080038c0`, and delta-repaired/flushed by `FUN_08002fd8`.
- Boot/save orchestration lives in `FUN_080038c0`; new-game initialisation in `FUN_08002434`; sub-structure reset in `FUN_08002634`; slot/character selection in `FUN_080031a0`; play counters in `FUN_0800327c`; name/text rebuild in `FUN_080034b0`.

Open / not proven (`HYPOTHESIS` / `UNKNOWN`):

- **Exact checksum coverage cannot be recomputed from the `.sav` files alone.** The 59-entry descriptor table (RAM pointer, size, SRAM offset per chunk) is ROM-resident; Ghidra left every table address as an unresolved `_DAT_08003bf0`-style placeholder and no ROM/data dump exists in this workspace. A plain byte sum over the whole populated SRAM span gives `0x5442`, not the stored `0x4D49` (Section 4.3). The summed set is therefore a proper subset of the span (per-chunk buffers, excluding inter-chunk SRAM bytes), but the per-chunk boundaries are unrecoverable from the workspace. This is the main reason the grade is MEDIUM, not HIGH.
- Absolute EWRAM/IWRAM addresses of the RAM save struct and its chunks are unknown (all `_DAT_*` placeholders unresolved). Field semantics beyond offsets/sizes (which counter is "days", which byte is a character id, etc.) are hypotheses from code shape only.
- The MMIO-seed extraction in `ghidra/save_related_functions.c` over-matched: the `FUN_080021c8 / FUN_0800223c / FUN_08002268 / FUN_0800227c` wrappers and most of their callers are a **bitfield/unlock-flag service** (via `FUN_0808b4d0` bit-test, `FUN_0808b4f8` bit-set, `FUN_0808b560` bit-clear, `FUN_0808b6cc` bit-range write), not save I/O. Real save I/O uses the SRAM copy routines at `0x080bbb00 / 0x080bbc38 / 0x080bbb64 / 0x080bbbd4` and the unresolved DMA/copy stub `FUN_080bbc7c`.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM (`sram`) | Explicit SRAM base `0x0E000000` in `FUN_080038c0` (`FUN_080bbc38(*piVar1, 0x0E000000, 0x14C)`, `FUN_080bbb00(0x0E000000, ...)`) |
| Total size | 32768 bytes (256 Kbit) | Both `.sav` files; PACKET `SRAM 256K` |
| SDK save tags | none | PACKET: `none detected`; no `EEPROM_V*`/`SRAM_V*`/`FLASH*_V*` string is referenced by any save function in `ghidra/decompiled.c` |
| Fill / erased byte | `0xFF` | `cap-00`: 32436 of 32768 bytes are `0xFF`; populated tail `0x7DC4..0x8000` is all `0xFF` |
| Save slots | 1 logical save | No slot indexing anywhere; `FUN_080031a0` writes a single selection byte at struct `+0xCC` |
| Copies | 2 (primary + backup) | `FUN_080038c0` loads/writes every chunk at SRAM offset `desc+0x0C` and again at `desc+0x0C + 0x3E00`; `.sav` primary span `0x0200..0x3FC4` is byte-identical to backup span `0x4000..0x7DC4` |
| Generation / sequence counter | none found | No monotonic counter is compared in `FUN_080038c0`; selection is validity-based only (below). Struct `+0x0C = 4` in the populated save is a candidate version/type word (`HYPOTHESIS`) |
| Global header region | file `0x0000..0x014C` (332 bytes) | Written/read as one block in `FUN_080038c0`; all-zero in both snapshots |

SRAM layout (file offsets = SRAM offsets from `0x0E000000`):

```
0x0000..0x014C  global header block (0x14C bytes, all zero in both samples)
0x014C..0x0200  never written (0xFF in both samples)
0x0200..0x3FC4  primary copy: 59 chunks packed back-to-back (0x3DC4 bytes total)
0x3FC4..0x4000  never written (0xFF)
0x4000..0x7DC4  backup copy: identical 0x3DC4 bytes (primary + 0x3E00)
0x7DC4..0x8000  never written (0xFF)
```

Copy selection rule (from `FUN_080038c0`, decompiled lines 2445–2544 of `ghidra/decompiled.c`):

1. Load backup chunks (`+0x3E00`) into the canonical RAM struct, copy canonical → mirror RAM struct (`FUN_0808c818`), then load primary chunks into canonical RAM. (Load order inferred from the two `FUN_080bbc7c` loops; `FUN_080bbc7c` itself is an unresolved jump-table stub, so direction is `CONFIRMED_STATIC`, not byte-proven.)
2. If the first string of **both** RAM structs differs from the magic (`FUN_080bdb94` = `strcmp`, returns non-zero), call `FUN_08002434` (new-save init), copy canonical → mirror, and write the global header block to SRAM with verify (`FUN_080bbc38(..., 0x0E000000, 0x14C)`).
3. Validate each RAM copy: byte-sum over all 59 chunks must equal the `u16` at struct `+8`, and struct `+10` must equal its ones' complement. Results land in `aiStack_28[0]` (canonical/primary) and `aiStack_28[1]` (mirror/backup).
4. If the selected copy is invalid but the other is valid, rebuild RAM from the valid copy and call `FUN_08002fd8` to delta-repair and rewrite both SRAM copies. If both are invalid, re-initialise via `FUN_08002434`, write the global header, call `FUN_08002268(0xF20)` (flag service) and set `0x05000000 = 0x1F` (display control; outside save geometry).

Redundancy verdict: full dual-copy mirroring of every chunk, no interleaving, no generation counter — classic "last valid copy wins, else rebuild" scheme.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O drivers

| Addr | Role | Evidence |
|---|---|---|
| `FUN_080bbb64` (`0x080bbb64`) | Byte-copy loop `*dst++ = *src++` after WAITCNT-style setup (`*_DAT_080bbb9c = ... \| 3`) | `ghidra/decompiled.c:13460` |
| `FUN_080bbbd4` (`0x080bbbd4`) | Verify/read-back copy (same skeleton as `FUN_080bbb00`; returns compared result via `FUN_080bbc7c` stub) | `ghidra/decompiled.c:13482` |
| `FUN_080bbc38` (`0x080bbc38`) | Write-with-verify: up to 3 attempts of `FUN_080bbb64` + `FUN_080bbbd4` until verify returns 0 | `ghidra/decompiled.c:13510`; used for the global header at SRAM `0x0E000000` |
| `FUN_080bbb00` (`0x080bbb00`) | SRAM read block (sets wait-state bits, copies via `FUN_080bbc7c` stub) | `ghidra/decompiled.c:13430`; called as `FUN_080bbb00(0x0E000000, ram, 0x14C)` |
| `FUN_080bbc7c` (`0x080bbc7c`) | Per-chunk transfer used by `FUN_080038c0` and `FUN_08002fd8` with `(ram_ptr, sram_offset[, +0x3E00], size, arg4)`; body is an unrecovered jump table, so it may be DMA3 or CPU copy — direction/width `UNKNOWN` | `ghidra/decompiled.c:13566` |

No Flash command sequence (`0x5555/0x2AAA` writes), no EEPROM-over-DMA3 bitstream, and no `0x0D000000`/`0x040000D4` access exists in any save path. This is a plain byte-wide SRAM design, consistent with `SRAM 256K`.

Support routines (identified by body, Ghidra prototypes are arity-stripped): `FUN_0808c788` = word-fill/memset, `FUN_0808c7e4/FUN_0808c828` = byte memset, `FUN_0808c818` = struct copy (via `FUN_0808c720`), `FUN_0808c720` = byte copy, `FUN_080bdb94` = `strcmp`, `FUN_0808c670` = formatted log/print (called with the global-header string fields; treated as diagnostics, not save data).

Flag service (seed over-match, documented for completeness): `FUN_0808b4d0` tests bit `n` of a byte array, `FUN_0808b4f8` sets it, `FUN_0808b560` clears it, `FUN_0808b6cc` writes a bit range. Wrappers `FUN_080021c8` (range-write), `FUN_0800223c` (clear), `FUN_08002268` (set), `FUN_0800227c` (test, returns bool) index a global flags object through `_DAT_* + 4`. The 59-entry descriptor table doubles as the lookup table for these wrappers: loops scan `table + i*0x18`, compare `*(table + i*0x18 + 4)` against a key, and convert the hit index with `index >> 3`-style arithmetic before touching the flag array.

### 3.2 Serialisation, checksum and orchestration functions

| Addr | Role | Key behaviour |
|---|---|---|
| `FUN_080038c0` | Boot/load orchestrator; also global-header writer | Loads both chunk copies to RAM, magic test, dual checksum validation, copy selection, repair-or-reinit (Section 2) |
| `FUN_08002434` | New-save constructor | Zeroes struct, seeds header words, writes selection byte `+0xCC`, calls `FUN_080034b0`, `FUN_0800327c(struct,1,3,1)`, `FUN_08002634`, then `FUN_08002f84` (checksum) |
| `FUN_08002634` | Sub-structure reset | Zeroes struct `+0xF0..+0x310` (0x220 bytes) and `+0x3B0..+0x3C8`, plants `4` sentinels and `0..7` index patterns across strided record arrays (Section 5) |
| `FUN_08002f84` | Checksum recompute | `sum16` over all 59 chunk buffers (relative to the passed struct base), stores at `+8`, stores `~sum` at `+10` |
| `FUN_08002fd8` | Flush + delta-repair | Per chunk: reload from SRAM, compare RAM vs SRAM byte sums; if different, adjust stored checksum by the delta (`+8 += ram_sum - sram_sum; +10 = ~+8`). Then copy each present chunk RAM→mirror (`FUN_0808c720`) and write mirror→SRAM backup (`FUN_080bbc7c(..., +0x3E00)`) |
| `FUN_080031a0` | Selection setter | Writes byte at struct `+0xCC`, invokes flag range-write, calls `FUN_080034b0` |
| `FUN_0800327c` | Counter setter | Clamps/writes bytes at `+0xD1` (1..4, wraps via `param_2+1`), `+0xD0` (1..7), `+0xCF` (≤100); on `+0xCF` change also calls `FUN_08002634` |
| `FUN_080034b0` | Derived-text rebuild | Builds 8 text/name entries guarded by bits of a `u16` at struct-relative `_DAT_080035c8`; reads struct `+0xCC` to pick a `+0x400/+0x500` glyph offset. Does not touch SRAM directly |

### 3.3 ALL traced callers (from `ghidra/callgraph.json`, bodies read in `ghidra/decompiled.c`)

How callers were mapped: every address in each function's `callers`/`callees` array in `ghidra/callgraph.json` was cross-checked against the body text in `ghidra/decompiled.c` (Ghidra call sites survive as `func_0x…`/`FUN_…` calls even where prototypes are stripped). A caller counts as a *save* caller only if it passes the save struct (or a struct later handed to `FUN_08002fd8`/`FUN_08002434`) — flag-service-only callers are listed separately.

Save-relevant chains:

1. **`FUN_080038c0` (entry, no callers — boot/root task).** Calls `FUN_0800227c` (flag test on the loaded header), `FUN_08002434` (twice: both-magics-bad path and both-checksums-bad path), `FUN_08002fd8` (single-valid-copy repair path), `FUN_080021c8` (per-copy flag range-write for copies whose selection byte `< 6`), `FUN_0800223c(0xF20)`, `FUN_08002268(0xF20)`. RAM mutation before flush: none of its own — it only loads, validates and delegates; the flush is `FUN_08002fd8`'s chunk writes plus its own verified global-header write `FUN_080bbc38(*piVar1, 0x0E000000, 0x14C)`.
2. **`FUN_080038c0` → `FUN_08002434(struct, lang/selection)`.** Mutates the whole RAM struct (zero, seed fields listed in Section 5, checksum via `FUN_08002f84`); `FUN_080038c0` then copies it to the mirror buffer (`FUN_0808c818`) — SRAM chunk persistence happens on the next `FUN_08002fd8`/boot cycle.
3. **`FUN_0801b93c` (menu/state handler) → `FUN_080031a0(save_struct, choice)` → `FUN_080034b0`, then `FUN_0801b93c` → `FUN_08002fd8(save_struct)`.** This is the interactive "confirm selection and save" path: `FUN_080031a0` writes the chosen index byte at struct `+0xCC` and rebuilds derived text; `FUN_08002fd8` then repairs the checksum by delta and writes all present chunks to the backup SRAM region (and mirror RAM). Before that, `FUN_0801b93c` reads struct `+0xCC` (`*(iVar9 + 0xCC)`) to build its menu state — i.e. it is also a *reader* of the selection byte.
4. **`FUN_0800327c` (no static callers besides `FUN_08002434`'s init call) → `FUN_08002634`.** Counter updates: writes `+0xCF/+0xD0/+0xD1` bytes; a `+0xCF` change resets the `+0xF0…` record region via `FUN_08002634`. No direct SRAM write — persistence is deferred to the next `FUN_08002fd8` flush. (Callgraph lists `FUN_0800327c` with no callers because the `FUN_08002434` call site is through the stripped-prototype `func_0x0800327c` form; the body text at `ghidra/decompiled.c:1494` proves the edge.)
5. **`FUN_08002f84` (no callgraph callers; body-proven caller `FUN_08002434` at `ghidra/decompiled.c:1533`).** Pure RAM checksum recompute; no SRAM access.

Flag-service-only callers (traced, explicitly **not** save writers): `FUN_0800b060`, `FUN_0800c17c`, `FUN_0802bb68` (entity/object constructors calling `FUN_0800223c`), `FUN_0804e9d0`, `FUN_0808f5cc`, `FUN_0808f628`, `FUN_0808f75c` (calling `FUN_08002268`), `FUN_080093dc`, `FUN_0801b3d0` (calling `FUN_0800227c` to test a flag before writing `0xA00000` into a pointed struct — gameplay state, not the save struct). None of them touches `0x0E000000`, a chunk descriptor, or struct `+8/+10`.

Readers of the save struct (RAM): `FUN_080038c0` (magic + checksum + `+0xCC` + global-header `+0x100/+0x140/+0x144/+0x148`), `FUN_08002fd8` (per-chunk sums, flag bits), `FUN_080034b0` (`+0xCC`, guard bits), `FUN_0801b93c` (`+0xCC`), `FUN_0800327c` (`+0xCF/+0xD0/+0xD1` read-compare before write).

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

- Bytes: `48 61 6D 74 61 72 6F 00` = ASCII `Hamtaro\0`, at struct offset `+0x00` → file offsets `0x200` (primary) and `0x4000` (backup).
- Code proof: `FUN_080038c0` calls `FUN_080bdb94` (word-optimised `strcmp`, `ghidra/decompiled.c:13884`) on both loaded RAM structs against a ROM string pointer; both must differ before a new save is created. The literal string itself lives in ROM (not dumped in this workspace), so the code-side byte identity is `CONFIRMED_STATIC`; the `.sav`-side bytes are `CONFIRMED_VERIFIED`.
- Blank sample: offsets `0x200/0x4000` are `0xFF…`, so the magic test fails on both copies — exactly the observed "no save" state.

### 4.2 Checksum algorithm (code-proven)

From `FUN_08002f84` (`ghidra/decompiled.c:1976`), mirrored in `FUN_080038c0` (lines 2445–2482) and `FUN_08002fd8` (lines 2053–2078):

```c
// for each of 59 chunks i:  ptr = desc[i].ram_ptr (+ struct-base delta), len = desc[i].size
u16 sum = 0;
for (i = 0; i < 59; i++) {
    u16 chunk_sum = 0;
    for (j = 0; j < desc[i].size; j++) chunk_sum += (u8)ptr[j];
    sum += chunk_sum;              // all arithmetic mod 2^16
}
struct[+8]  = sum;                 // u16 LE
struct[+10] = ~sum;                // u16 LE ones' complement
```

Validation is the pair test `struct[+8] == sum && struct[+10] == (u16)~sum`. `FUN_08002fd8` never recomputes from scratch on the flush path; it adjusts incrementally: `+8 += (ram_chunk_sum - sram_chunk_sum)` per differing chunk, then `+10 = ~+8` — algebraically identical if exactly the flushed chunks changed.

Stored location: struct `+0x08` (2 bytes, LE) and struct `+0x0A` (2 bytes, LE) → file `0x208/0x20A` (primary), `0x4008/0x400A` (backup). Covered range: the union of the 59 chunk buffers — **not** a single contiguous file range, and explicitly excluding the checksum words' own chunk header semantics is unresolvable (see 4.3).

### 4.3 Python verification against the real `.sav` files

Script: `/tmp/verify_save.py` (run in this workspace; full output reproduced in the working notes). Decisive output for `saves/cap-01-future-1.sav`:

```
primary @0x0200 magic=b'Hamtaro\x00' sum16=0x4d49 stored_comp=0xb2b6 ~sum=0xb2b6 comp_ok=True
backup  @0x4000 magic=b'Hamtaro\x00' sum16=0x4d49 stored_comp=0xb2b6 ~sum=0xb2b6 comp_ok=True
primary==backup over 0x3DC4 bytes: True
byte-sum16(primary span as-is) = 0x5442 | excl. cksum bytes = 0x5244 | stored = 0x4d49 -> full-span recomputation MATCH: False
```

And for `saves/cap-00-future-0.sav`: magic absent (`0xFF…`), header block all zero, chunk spans still erased — consistent with the boot code creating a fresh save on first run.

Interpretation (brutally honest):

- **Verified:** magic bytes, stored checksum value, complement relation, dual-copy identity, blank-vs-populated state machine. The PACKET cold-reload probe (`integrity_check_confirmed: true`, mutation at `0x3DAC` rewritten) independently corroborates that an integrity check guards this span — `0x3DAC` lies inside the primary chunk span.
- **Not verified:** recomputing `0x4D49` from file bytes. Every contiguous candidate fails (whole span `0x5442`; excluding the 4 checksum bytes `0x5244`; from `+0x0C` `0x4F78`; head-only and suffix searches over all start/end pairs found no contiguous match). The covered set must be the 59 descriptor-delimited RAM buffers, whose sizes/offsets are ROM data absent from this workspace. The algorithm is therefore `CONFIRMED_STATIC` (three independent code sites agree) with the stored pair `CONFIRMED_VERIFIED`, and exact coverage is `UNKNOWN`. Any future dump of the descriptor table at `_DAT_08003bf0` (ROM `0x08…` address) closes this gap mechanically.

## 5. Complete Field Map Table

Offsets are struct-relative; file offset = `0x200 + struct offset` (primary) or `0x4000 + struct offset` (backup). RAM mirror addresses are `UNKNOWN` (unresolved `_DAT_*`); the canonical struct is `*piVar2` in `FUN_080038c0`, its mirror is `_DAT_08003bf8`. Confidence key: `CONFIRMED_VERIFIED` = code + `.sav`, `CONFIRMED_STATIC` = code only, `HYPOTHESIS` = inferred, `UNKNOWN` = unmapped.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `+0x00` (file `0x200`) | 8 | ascii, NUL-terminated | UNKNOWN | `FUN_08002434` (via struct zero + seed copy `*param_1 = **piVar1`) | `FUN_080038c0` via `FUN_080bdb94` strcmp | cap-01: `Hamtaro\0` both copies; cap-00: `FF…` (absent) | CONFIRMED_VERIFIED | Magic; written at new-save creation, compared at every boot |
| `+0x08` (file `0x208`) | 2 | u16_le checksum | UNKNOWN | `FUN_08002f84`, `FUN_08002fd8` (delta) | `FUN_080038c0` | cap-01: `0x4D49` both copies; cap-00: `0xFFFF` (erased) | CONFIRMED_VERIFIED (stored pair); coverage UNKNOWN | Sum16 over 59 chunks (Section 4.2); full recompute at init, delta-adjusted at flush |
| `+0x0A` (file `0x20A`) | 2 | u16_le complement | UNKNOWN | `FUN_08002f84`, `FUN_08002fd8` | `FUN_080038c0` | cap-01: `0xB2B6` = `~0x4D49` both copies | CONFIRMED_VERIFIED | Always stored as `~(+0x08)` in the same write |
| `+0x0C` (file `0x20C`) | 4 | u32_le | UNKNOWN | seed copy in `FUN_08002434` (`param_1[1]`) | none traced | cap-01: `4`; cap-00: `0xFFFFFFFF` | HYPOTHESIS | Candidate format/version word; set once at creation from a ROM template struct |
| `+0x18` (file `0x218`) | 4 | u32_le bitflags | UNKNOWN | none traced (template seed) | none traced | cap-01: `0x00008040` | HYPOTHESIS | Candidate capability/unlock bitset; `FUN_080034b0` guards text rebuild on a similar u16 bitmask |
| `+0x52` (file `0x252`) | 2 | u16_le | UNKNOWN | none traced | none traced | cap-01: `8` | UNKNOWN | Non-zero only in populated save; no code site resolved (table-driven chunk interior) |
| `+0xBF..+0xCB` (file `0x2BF..`) | ~13 | bytes / bitflags | UNKNOWN | chunk-table-driven (no direct site) | chunk sum only | cap-01: `C0 … FF FF 01 01 03` pattern at `0x2BF..0x2D8` | UNKNOWN | Interior of an early chunk; mutated between blank and populated states |
| `+0xCC` (file `0x2CC`) | 1 | u8 (selection index) | UNKNOWN | `FUN_080031a0` (from `FUN_0801b93c` choice), seed in `FUN_08002434` (`*(param_1+0x33)` as `undefined4*` = byte `+0xCC`) | `FUN_080038c0` (`< 6` test), `FUN_080034b0`, `FUN_0801b93c` | cap-01: `0`; cap-00: `0xFF` | CONFIRMED_STATIC | Written on selection confirm, then flushed by `FUN_08002fd8`; selects flag range-write `1 << value` and text variant `+0x400/+0x500` |
| `+0xCF` (file `0x2CF`) | 1 | u8 counter (≤100) | UNKNOWN | `FUN_0800327c` (`param_4`, clamped to 100) | `FUN_0800327c` read-compare | cap-01: `1` (init call passes `1`) | CONFIRMED_STATIC | On change: flag writes + full `FUN_08002634` record reset; deferred flush |
| `+0xD0` (file `0x2D0`) | 1 | u8 counter (1..7) | UNKNOWN | `FUN_0800327c` (`param_2`; `>7` wraps to 1 and bumps `+0xCF`) | `FUN_0800327c` read-compare | cap-01: `1` … file word at `0x2D0` is `0x00000301`-shaped with neighbours | CONFIRMED_STATIC | Increment-with-carry into `+0xCF`; candidate day/date component (semantics HYPOTHESIS) |
| `+0xD1` (file `0x2D1`) | 1 | u8 counter (1..4) | UNKNOWN | `FUN_0800327c` (`param_3`; `>4` resets to 1 and bumps `+0xD0`) | `FUN_0800327c` read-compare | cap-01: `3` (init call passes `3`) | CONFIRMED_STATIC | Lowest-order counter of the `+0xCF/D0/D1` carry chain; candidate time/season component (semantics HYPOTHESIS) |
| `+0xF0..+0x310` (file `0x2F0..0x510`) | 0x220 | bytes / record array | UNKNOWN | `FUN_08002634` (zero + `4` sentinels + `0..7` strided indices) | chunk sum only | cap-01: repeating u32 records `4,1,2,3 / 4,1,2,3…` with occasional `5,6,7` groups from `0x2F5` | CONFIRMED_STATIC (layout), HYPOTHESIS (meaning) | Reset on new save and on `+0xCF` change; per-record values then mutated by gameplay (chunk-interior, table-driven) |
| `+0x310..+0x3A5` (file `0x510..0x5A5`) | ~0x95 | bytes | UNKNOWN | chunk-table-driven | chunk sum only | cap-01: mostly `00`, sparse record tails ending near `0x5B8` | UNKNOWN | Interior of mid chunks; zero in blank save because erased `0xFF`→ written `0x00` on first flush |
| `+0x3B0..+0x3C8` (file `0x5B0..`) | 0x18 | u8[0x18] small array | UNKNOWN | `FUN_08002634` (zero, then bytes `0,1,2,3` at `+0x3B4…`) | none traced | cap-01: within the `0x5B8` active tail | CONFIRMED_STATIC | Initialised ordering/permutation array candidate |
| mid chunks (file `0x5E4..0x3DA4`) | ~0x37C0 | bytes (zero-filled) | UNKNOWN | chunk-table-driven | `FUN_080038c0`/`FUN_08002f84` sums | cap-01: all `0x00` (verified: byte sum of `0x200..0x3DA0` equals sum of `0x200..0x5E4`) | CONFIRMED_VERIFIED (content), UNKNOWN (fields) | Reserved/per-entity chunk payloads, zero until gameplay writes them |
| tail chunks (file `0x3DA5..0x3FC4`) | 0x21F | bytes / packed records | UNKNOWN | chunk-table-driven; PACKET probe mutated `0x3DAC` and the save was rewritten | `FUN_080038c0` sum validation | cap-01: dense patterns `0A 05 21 FF 8D 04 21 FF…`, `59 5A 5B 5C` at `0x3FB8` | HYPOTHESIS | Candidate rankings/records tables; integrity-protected (probe rewrite), exact record format unmapped |
| global `0x0000..0x014C` (separate block) | 0x14C | bytes (all zero observed) | UNKNOWN (`*piVar1` in `FUN_080038c0`) | `FUN_080038c0` via `FUN_080bbc38` verified write | `FUN_080038c0` via `FUN_080bbb00`; fields `+0x100` (char), `+0x140/+0x144` (args), `+0x148` read for log call | both files: all `0x00`; written even in blank cap-00 | CONFIRMED_STATIC (existence), UNKNOWN (fields) | Boot-persisted global block; non-zero `+0x100` byte gates a diagnostic print path — candidate debug/serial string area, no gameplay field proven |
| SRAM `0x014C..0x0200`, `0x3FC4..0x4000`, `0x7DC4..0x8000` | — | unused | — | never written | — | `0xFF` in both files | CONFIRMED_VERIFIED | Erased padding between the global block, the two copies, and end of SRAM |

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states exist in this workspace (`states/` is empty), so predictions are stated as observable RAM/SRAM/UI outcomes on reload via `FUN_080038c0`. Every mutation below assumes the file is otherwise the populated `cap-01` image. "Repair" means recomputing the Section 4.2 sum — which, until the descriptor table is dumped, can only be done by the delta rule: adjust `+0x08` by the byte-sum delta of the mutated chunk and set `+0x0A = ~+0x08`, applied identically to both copies unless stated.

| # | Mutation | Checksum repair | Predicted observable effect |
|---|---|---|---|
| 1 | Flip one byte inside a mid chunk, e.g. file `0x1000` (`0x00→0x01`), primary only | none | Boot validation: primary sum mismatch, backup valid → game silently restores primary from backup (`FUN_08002fd8` path); reloaded SRAM shows the byte reverted and no new-game reset. Falsifies dual-copy selection if a reset or the mutated value survives. |
| 2 | Same flip at `0x1000` in **both** copies (`0x1000` and `0x4E00`) | none | Both copies invalid → `FUN_08002434` re-init path: magic rewritten, counters back to `+0xCF/D0/D1 = 1/1/3`, record region reseeded; observable as a blank/new save. |
| 3 | Corrupt magic primary only: `0x200: 'H'→'X'` | none (magic is checked before/regardless of sum) | Primary rejected; backup copy selected and primary rebuilt. If instead a new save appears, the magic test is per-copy OR-ed differently than read here. |
| 4 | Corrupt magic in both copies | none | Both `strcmp` tests fail → new-save init regardless of checksum validity; header block at `0x0000` rewritten (still zeros) and chunks reseeded. |
| 5 | Set struct `+0xCC` (file `0x2CC`/`0x40CC`) from `0` to `5` in both copies | delta-repair both copies (`+0x08 += 5`, `+0x0A = ~`) | Reload keeps save (no reset); selection-dependent UI/text (the `FUN_080034b0` `+0x400/+0x500` variant and `FUN_080038c0` `1 << value` flag write) changes. Value `≥6` should skip the flag write (`< 6` guard) — test `6` as boundary. |
| 6 | Set `+0xD1` (file `0x2D1`) `3→4`, both copies | delta-repair | Accepted silently (counter is only read-compared in `FUN_0800327c`, not range-validated at load). Next in-game increment should wrap `4→1` and bump `+0xD0`. |
| 7 | Set `+0xCF` (file `0x2CF`) to `100` vs `101`, both copies | delta-repair | Load accepts both (clamp lives in the writer, not the loader); next `FUN_0800327c` call clamps to `100` and triggers `FUN_08002634` record reset — observable as the `0x2F0…` record region returning to `4,1,2,3…` seeds. |
| 8 | Truncate/erase tail chunk byte at PACKET probe offset `0x3DAC` (primary only) | none | Reproduces the probe: primary invalid, backup restores it, save rewritten after mutation (`save_rewritten_after_mutation: true`); visual delta expected per probe thumbs. |
| 9 | Zero the global block field at file `0x100` after setting it to `1` in both… (global block has no second copy) | n/a (no checksum covers `0x0000` block in traced code) | Toggling file `0x100` should only affect the diagnostic log gate in `FUN_080038c0`, not save validity — a validity change here would prove an untraced checksum over the global block. |
| 10 | Swap primary and backup spans wholesale | none needed (identical) | No observable change (control): confirms copies are truly interchangeable and no hidden generation counter distinguishes them. Any behavioural delta falsifies the "no generation counter" finding. |

Priority order: 1–4 (selection state machine), 10 (control), 5 (only field with a proven UI-visible writer), then 6–9.
