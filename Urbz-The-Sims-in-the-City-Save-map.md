> **[← Back to Urbz, The - Sims in the City](Urbz-The-Sims-in-the-City)** · **[Save Data Index](Save-Data)** · Release Key: `BOCE-r0-60ee5a1720b5a61f` · Confidence: `MEDIUM`

# GBA Clean-Room Save Format Report — Urbz, The - Sims in the City (USA, Europe) (En,Fr,De,Es,It,Nl)

Release key `BOCE-r0-60ee5a1720b5a61f` · Game code `BOCE` · ROM SHA-256 `60ee5a1720b5a61f62fb11e501b9e4f6596478469942be88b395ae0a76bf06dd`

All findings below are derived only from `saves/*.sav`, `ghidra/decompiled.c` (278 functions), `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, and standard GBA hardware addresses. No third-party game-specific source was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM** (header, media geometry, flash drivers and both checksums are HIGH/verified; most sector-0 payload semantics are LOW/unknown).

Proven by both code and `.sav` bytes (`CONFIRMED_VERIFIED`):

- Media is Flash 512K (64 KiB file), SDK tag `FLASH512_V131`, base `0x0E000000`, 4 KiB sectors. Only sectors 0–4 (`0x0000–0x4FFF`) are used; `0x5000–0xFFFF` is erased `0xFF` in both samples.
- Magic `URBZ0011` at file offset `0x00`, compared byte-by-byte (8 bytes) in [FUN_0804d694](ghidra/decompiled.c:5964) and present in both `.sav` files.
- Header checksum: 16-bit little-endian word-sum over `0x00–0x17` must equal `0x0000`; the stored word at `0x0E` is the two's-complement negation of the sum of the other 11 words. Verified numerically on both samples (Section 4).
- Per-sector checksum for sectors 1–4: the same word-sum over the whole `0x1000` sector must equal `0x0000`, checked by [FUN_0804d9b4](ghidra/decompiled.c:6205). In both samples sectors 1–4 are all-zero, so this passes trivially (weak verification — see open questions).
- The PACKET cold-reload probe (mutation at `0x0B` → save rejected/re-initialised) is fully explained: byte `0x0B` lies inside the header checksum cover, so any single-byte header mutation breaks the zero-sum (reproduced in Python, Section 4).

Static-only (`CONFIRMED_STATIC`): the full load/save caller chains (Section 3), the language byte at `0x0A`, the sector-valid flags at `0xCC–0xCF`, and the stream cursor at `0xD4`.

Unknown / hypothesis: semantics of almost all sector-0 payload bytes at `0x18–0xFFF` beyond observed pointer-like values. No backup/mirror copy and no generation counter were found (byte `0x0B` is a flag written as literal `1`, not an increment — see Section 2). There is **no integrity cover over the sector-0 payload** (`0x18–0xFFF`): the header checksum covers only `0x00–0x17`.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | Flash 512K (`flash512`) | PACKET SDK tag `FLASH512_V131@21514580`; driver command sequences at `0x0E000000` in [FUN_0806b3c8](ghidra/save_related_functions.c:9), [FUN_0806ba34](ghidra/save_related_functions.c:151), [FUN_0806bad0](ghidra/decompiled.c:9058) |
| File size | 65536 bytes | Both `saves/*.sav` are 65536 B |
| Fill / erased byte | `0xFF` | `0x5000–0xFFFF` is uniformly `0xFF` in both samples |
| Sector size | `0x1000` (4096 B) | Address/length are shifted `>> 0xC` in [FUN_0800d7b4](ghidra/decompiled.c:1272) and [FUN_0800d800](ghidra/decompiled.c:1309) |
| Used range | `0x0000–0x4FFF` (5 sectors) | Non-`0xFF` range in both samples; init loop in [FUN_0804d6f0](ghidra/decompiled.c:6052) writes sectors at `0x1000,0x2000,0x3000,0x4000` |
| Sector 0 role | Global header + main save struct | Header created/written by [FUN_0804da48](ghidra/decompiled.c:6268) / [FUN_0804d624](ghidra/decompiled.c:5964); file offset equals in-RAM struct offset (flags at `0xCC` corroborate this, Section 5) |
| Sectors 1–4 role | Four independently checksummed `0x1000` blocks, each deserialised into one `0x2C`-byte RAM entry | [FUN_0804d938](ghidra/decompiled.c:6157) loops `slot = 0..3`, reads `(slot+1)*0x1000` via [FUN_0804d9e4](ghidra/decompiled.c:6226) |
| Redundancy / mirroring | **None found.** No second copy of sector 0 or of sectors 1–4 exists in the used range; `0x5000+` is erased | Byte inspection of both samples; no writer references offsets `>= 0x5000` |
| Generation / sequence counter | **None found.** Byte `0x0B` changes `0 → 1` between samples, but its only traced writer [FUN_0804d74c](ghidra/decompiled.c:6091) stores the literal `1`; no increment of a persisted counter exists in the traced code | Decompiled writer + diff `0x0B: 00→01`, checksum byte compensates (Section 4) |
| Selection rule | Header-first: if header magic+checksum validates, sectors 1–4 are each loaded/validated independently (invalid → RAM entry zeroed, valid → deserialised). If the header fails, the whole 5-sector area is re-initialised (new header, zeroed sectors 1–4) — this is the "reverted to blank" behaviour in the PACKET probe | [FUN_0804d6f0](ghidra/decompiled.c:6052), [FUN_0804d938](ghidra/decompiled.c:6157) |

Note on "slots": sectors 1–4 are not proven to be player-facing save slots. They are four equal blocks feeding four `0x2C`-byte records; calling them `slot_1..slot_4` in `save-format.json` is a structural label only.

## 3. Save Writer, Reader & Caller-Chain Architecture

Addressing note: Ghidra `_DAT_080xxxxxx` symbols are literal-pool pointers whose target values are not recovered in this decompilation, so absolute RAM mirror addresses (`0x02xxxxxx`) cannot be honestly stated. Struct-relative offsets (`+0x0A`, `+0xCC`, …) are exact as decompiled. Every function below ends in an `UNRECOVERED_JUMPTABLE` indirect jump in the decompilation; callers/callees were therefore mapped by combining `ghidra/callgraph.json` with a textual `FUN_`/`func_0x` reference scan of `ghidra/decompiled.c` (the callgraph alone under-reports edges through those trampolines — e.g. it lists no callers for `0x0806b61c`, while the text shows [FUN_0800d7b4](ghidra/decompiled.c:1272) calling it).

### 3.1 Low-level Flash I/O driver (SDK, `0x0806bxxx`, runs partly via IWRAM trampolines `0x0806bd14–0x0806bd50`)

| Function | Role | Key behaviour (decompiled proof) |
|---|---|---|
| [FUN_0806b3c8](ghidra/save_related_functions.c:9) | Identify flash | Unlock `0xAA→[base+0x5555]`, `0x55→[base+0x2AAA]` (via `_DAT` pointers), command `0x90`, reads two ID bytes via trampoline `func_0x0806bd28` at `0x0E000000`, reset `0xF0` twice; returns `(manufacturer<<8)\|device` |
| [FUN_0806b8a4](ghidra/save_related_functions.c:110) | Select flash descriptor | Sets WAITCNT-style register `& mask \| 3`, calls Identify, walks a descriptor table comparing the ID against entry `+0x28` (`short`), copies 5×`u32` + a `+0x14` pointer from the matched entry into globals. Caller: [FUN_0800d7a4](ghidra/decompiled.c:1257) |
| [FUN_0806ba34](ghidra/save_related_functions.c:151) | Erase sector | Only for sector `< 0x10`; sequence `AA/55/80/AA/55/30` to `0x0E000000 + (sector << shift)` (shift from descriptor `+8`), then polls via `func_0x0806bd20(2, addr, 0xFF, …)`. No direct static caller — reached through an IWRAM trampoline (below) |
| [FUN_0806bad0](ghidra/decompiled.c:9058) | Program byte | Sequence `AA/55/A0`, `*dest = *src`, poll via `func_0x0806bd20(1, …)`. No direct static caller — IWRAM trampoline only |
| [FUN_0806b61c](ghidra/save_related_functions.c:75) | Read bytes | WAITCNT `\| 3`; if flash size global `== 0x20000` (Flash 1M) it first bank-switches via `func_0x0806b3a4(sector>>4)` and uses `sector & 0xF`; copies via `func_0x0806bd20(0x0E000000 + (sector<<shift) + off, dest, len, …)`. Caller: [FUN_0800d7b4](ghidra/decompiled.c:1272) |
| [FUN_0806b5b8](ghidra/save_related_functions.c:49) | Copy routine to RAM/stack | Copies a code range (`_DAT_0806b5d8.._DAT_0806b5dc`) to the caller's buffer — the classic "run flash code from RAM" staging used by Identify and Erase |
| `0x0806bd14–0x0806bd50` | IWRAM trampolines | Bare indirect jumps through pointers in `0x03007xxx` IWRAM. A pointer of exactly this class is observed persisted in the save at `0x87C` (`0x03007D65`/`0x03007D41`, Section 5), consistent with the save struct being a verbatim dump of the RAM struct including live pointers |

### 3.2 Mid-level Flash wrappers (game SDK glue, `0x0800d7xx`)

| Function | Role | Callers (traced) |
|---|---|---|
| [FUN_0800d7a4](ghidra/decompiled.c:1257) | Identify/init flash (`FUN_0806b8a4`) | [FUN_0804d6f0](ghidra/decompiled.c:6052) |
| [FUN_0800d878](ghidra/decompiled.c:1357) | Begin flash access (save/restore wait-state via [FUN_0806b48c](ghidra/decompiled.c:8824) with mode `2`); returns success flag | [FUN_0800d7b4](ghidra/decompiled.c:1272), [FUN_0800d800](ghidra/decompiled.c:1309) (flash, not the game function of the same low digits) |
| [FUN_0800d8bc](ghidra/decompiled.c:1380) | End flash access (restore saved register) | Same two wrappers |
| [FUN_0800d7b4](ghidra/decompiled.c:1272) | **Read** `len` bytes at flash `offset` to RAM, in `0x1000` chunks via `FUN_0806b61c` | [FUN_0804d624](ghidra/decompiled.c:5964), [FUN_0804d694](ghidra/decompiled.c:6012), [FUN_0804d9e4](ghidra/decompiled.c:6226) |
| [FUN_0800d800](ghidra/decompiled.c:1309) (flash wrapper) | **Write/verify** whole sectors: `count = len>>12`, per sector up to 3 retries of trampoline `func_0x0806bd1c(sector, src, …)`, `src += 0x1000` | [FUN_0804d624](ghidra/decompiled.c:5964), [FUN_0804d6f0](ghidra/decompiled.c:6052), [FUN_0804da48](ghidra/decompiled.c:6268) |

### 3.3 Game-level save system (`0x0804d6xx–0x0804da48`)

**Checksum core** — [FUN_0804da24](ghidra/decompiled.c:6242): `s16 sum = 0; for (i = len>>1; i; i--) sum += *ptr++; return sum;` (16-bit wrap). Callers: [FUN_0804d624](ghidra/decompiled.c:5964), [FUN_0804d9b4](ghidra/decompiled.c:6205).

**Load / init (entry)** — [FUN_0804d6f0](ghidra/decompiled.c:6052) (no static caller; reached via unrecovered jump-table/state dispatch):

1. Allocates a `0x1000` buffer ([FUN_08032e48](ghidra/decompiled.c:4762), malloc+memset) and stores the pointer at struct `+0x18`.
2. `FUN_0800d7a4()` identifies the flash chip.
3. [FUN_0804d694](ghidra/decompiled.c:6012) reads the 24-byte header (`FUN_0800d7b4(0, 0x18, struct)`), requires `FUN_0804da24`-style sum of 12 words `== 0`, then compares 8 bytes against a second (ROM template) copy — the `URBZ0011` check.
4. On failure: [FUN_0804da48](ghidra/decompiled.c:6268) creates a fresh header (Section 4), [FUN_0804d764](ghidra/decompiled.c:6113) zeroes the buffer ([FUN_08032fac](ghidra/decompiled.c:4835) = memset), and sectors `0x1000–0x4000` are written from the zeroed buffer — i.e. blank re-initialisation, exactly the probe outcome.
5. [FUN_0804d938](ghidra/decompiled.c:6157) loads sectors 1–4 (below).
6. `FUN_08061a80(*(u8*)(struct+10))` applies the persisted language byte (Section 3.4).

**Sector 1–4 loader** — [FUN_0804d938](ghidra/decompiled.c:6157), for `slot = 0..3` (entry stride `0x2C`):

- Retries (up to 2 attempts in the decompiled loop) [FUN_0804d9e4](ghidra/decompiled.c:6226)`(slot)` = read `(slot+1)*0x1000, 0x1000` into the `+0x18` buffer, then [FUN_0804d9b4](ghidra/decompiled.c:6205)`(slot)` sets `*(bool*)(struct + 0xCC + slot) = (FUN_0804da24(buffer, 0x1000) == 0)`.
- Invalid: the `0x2C` RAM entry is memset to 0 ([FUN_08032fac](ghidra/decompiled.c:4835)).
- Valid: stream cursor globals are reset (`struct+0xD4 = buffer`, `struct+0xD8 = 0`) and [FUN_08023e3c](ghidra/decompiled.c:3882) deserialises the block into the entry (Section 3.4).

**Save / flush trigger** — [FUN_0802e5f8](ghidra/decompiled.c:4331) (no static caller; jump-table dispatched):

1. `FUN_08061a80(*(struct2 + 0xC))` — switch current language from another struct field.
2. [FUN_0804d74c](ghidra/decompiled.c:6091) — **mutates the in-RAM save struct before flush**: `*(u8*)(struct+0x0A) = FUN_08061afc()` (current language global, [FUN_08061afc](ghidra/decompiled.c:6907)) and `*(u8*)(struct+0x0B) = 1`.
3. `FUN_0805ba4c()` → [FUN_08068398](ghidra/decompiled.c:7791) (pre-flush hook; clears bits in two globals — semantics unknown, possibly sound/timer).
4. [FUN_0804d624](ghidra/decompiled.c:5964) — **flush sector 0**: reads the on-flash header back to the stack (`FUN_0800d7b4(0,0x18,stack)`), zeroes RAM word at `+0x0E`, stores `*(s16*)(struct+0x0E) = -FUN_0804da24(struct, 0x18)`, compares the RAM struct against the read-back copy, and if different writes the whole sector (`FUN_0800d800(0, 0x1000, struct)`). Honest caveat: the decompiled compare loop counts `0x400` iterations against a `0x18`-byte stack buffer, which cannot be literally correct; the compare extent (header-only vs. full sector) is a decompiler artefact and is marked `CONFIRMED_STATIC` for the flow, `UNKNOWN` for the exact extent. Either way, the mutated fields from step 2 (`0x0A`, `0x0B`, checksum `0x0E`) are exactly the bytes that differ in the header between the two samples.
5. `FUN_0805ba58()` → [FUN_08068368](ghidra/decompiled.c:7777) (post-flush hook, unknown semantics), then a scene/state call (`FUN_080333b8(3)` or `FUN_080333c8(5,2,0)`).

**Header creation** — [FUN_0804da48](ghidra/decompiled.c:6268): memcpy (`FUN_08033018`, [FUN_08033018](ghidra/decompiled.c:4886)) of a 24-byte template into the struct, sum of 12 words computed inline, `struct_u16[7] = -sum` (byte offset `0x0E`), then sector-0 write via the flash `FUN_0800d800(0, 0x1000, …)`. This proves the magic and default header bytes exist as a ROM template in code, not just in the `.sav`.

### 3.4 Serialisation / stream reader (sectors 1–4 → RAM entries)

- [FUN_0804d800](ghidra/decompiled.c:6130) (**game** stream-copy, distinct from the flash wrapper at `0x0800d800`): maintains cursor at `struct+0xD4` and a state word at `struct+0xD8` (if `> 0`, cursor is advanced by 1 and the state cleared — an alignment/skip step), then `memcpy(dst, cursor, n); cursor += n;`. This is a sequential **deserialiser** over the sector buffer. No symmetric serialiser was found in the traced set — the sector 1–4 writer is an open question (Section 6 of the JSON); sector 0 is written as a raw struct dump, so sectors 1–4 may likewise be raw dumps of another RAM image and this reader may serve a different (e.g. preview/header) purpose.
- [FUN_08023e3c](ghidra/decompiled.c:3882) deserialises one `0x2C` entry: 1 byte to a global, then 4 B → `entry+0x00`, 6 B → `entry+0x04`, 3 B → `entry+0x0C` (with sign-extension of bit 23: `if (v & 0x800000) v |= 0xFF000000`), 16 B → `entry+0x10`, then [FUN_08048d8c](ghidra/decompiled.c:5790) unpacks 5 packed bytes into 10 fields at `entry+0x20` offsets `{0,2,5, 1,6, 3,9, 4,7, 8}` (bit-fields of widths 1/2/5, 3/5, 4/4, 3/5, 5 bits — needs/motives-style nibble stats is a hypothesis only, not asserted).
- [FUN_08061a80](ghidra/decompiled.c:6881): stores its argument to a global byte and, if `< 6`, dispatches through a 6-entry table — six locales matching the title's `(En,Fr,De,Es,It,Nl)`. This is why header byte `0x0A` is identified as the language id. Callers: `FUN_0804d6f0` (load), `FUN_0802e5f8` (save trigger), `FUN_08061a60`.

### 3.5 Caller-chain summary

```text
LOAD:  [dispatch] -> FUN_0804d6f0
         -> FUN_0800d7a4 -> FUN_0806b8a4 -> FUN_0806b3c8 (identify)
         -> FUN_0804d694 -> FUN_0800d7b4 -> FUN_0806b61c (read header, verify magic+sum)
         -> (invalid) FUN_0804da48 (new header) + FUN_0804d764 (zero) + flash-write x5
         -> FUN_0804d938 -> FUN_0804d9e4 (read sector) + FUN_0804d9b4 (sum check)
                            -> FUN_08023e3c -> FUN_0804d800(game) + FUN_08048d8c (deserialise)
         -> FUN_08061a80 (apply language @0x0A)
SAVE:  [dispatch] -> FUN_0802e5f8
         -> FUN_08061a80, FUN_0804d74c (struct+0x0A = language, +0x0B = 1)
         -> FUN_0805ba4c -> FUN_08068398
         -> FUN_0804d624 -> FUN_0800d7b4 (read-back) + FUN_0804da24 (checksum)
                            -> FUN_0800d800(flash) -> trampoline 0x0806bd1c -> erase/program
         -> FUN_0805ba58 -> FUN_08068368
```

How each caller was mapped: (1) start from the three MMIO seeds in `ghidra/save_related_functions.c`; (2) take callers/callees from `ghidra/callgraph.json`; (3) repair missing edges with a textual scan for `FUN_080…`/`func_0x080…` in `ghidra/decompiled.c` (needed because most functions exit via unrecovered jump tables); (4) read each candidate body in full before assigning a role. Chains terminate at `FUN_0804d6f0` and `FUN_0802e5f8`, which have no static callers — they are reached through the game's unrecovered state dispatch, and no caller is invented for them.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic

- Bytes `55 52 42 5A 30 30 31 31` = ASCII `URBZ0011` at offset `0x00`, size 8.
- In code: [FUN_0804d694](ghidra/decompiled.c:6012) compares 8 bytes of the RAM header against a template copy after the checksum passes; [FUN_0804da48](ghidra/decompiled.c:6268) installs that template with a 24-byte memcpy. Verified in both `.sav` files. **Confidence: CONFIRMED_VERIFIED.**

### Checksum algorithm (one core, two uses)

Core ([FUN_0804da24](ghidra/decompiled.c:6242)):

```c
short FUN_0804da24(short *p, uint len) {   // len in bytes
  short s = 0;
  for (uint n = len >> 1; n != 0; n--) s += *p++;
  return s;                                // sum16_le, modulo 2^16
}
```

- **Header checksum**: covered range `0x00–0x17` (24 bytes, 12×`u16_le`), stored as `u16_le` at `0x0E` (word index 7). Writer sets the word to `0`, sums, stores `-sum` ([FUN_0804d624](ghidra/decompiled.c:5964); creator does the equivalent inline in [FUN_0804da48](ghidra/decompiled.c:6268)). Validator requires the total, including the stored word, to be `0x0000` ([FUN_0804d694](ghidra/decompiled.c:6012)). Formula: `stored = (-Σ other 11 words) mod 65536`; equivalently `Σ all 12 words ≡ 0 (mod 65536)`. No seed, no XOR/CRC, no complement beyond negation — this is `sum16_le` with two's-complement store.
- **Sector 1–4 checksum**: same core over the full `0x1000` bytes ([FUN_0804d9b4](ghidra/decompiled.c:6205) requires `FUN_0804da24(buffer, 0x1000) == 0`). No separate stored field was located inside those blocks; for an all-zero block the sum is trivially 0. Where the compensating word lives in a non-empty block is unknown (no writer traced), so this use is `CONFIRMED_STATIC` in code and only weakly verified on samples.

### Python verification (run in this workspace against the real `.sav` files)

Script: `/tmp/verify.py` (sum of `u16_le` words; stored vs. `(-sum of other words) & 0xFFFF`). Output:

```text
saves/cap-00-future-0.sav 65536 6d4f20ee06cc785c b'URBZ0011'
  header sum16[0x00:0x18]=0x0000 (want 0) stored@0x0E=0xf289 computed -sum(others)=0xf289 match=True
  sector0 @ 0x0000 sum16[+0:+0x1000]=0x6739 allzero=False
  sector1 @ 0x1000 sum16[+0:+0x1000]=0x0000 allzero=True
  sector2 @ 0x2000 sum16[+0:+0x1000]=0x0000 allzero=True
  sector3 @ 0x3000 sum16[+0:+0x1000]=0x0000 allzero=True
  sector4 @ 0x4000 sum16[+0:+0x1000]=0x0000 allzero=True
  tail[0x5000:0x10000] all 0xFF: True  byte0x0A(lang?)=0 byte0x0B(flag?)=0 u16@0x12=0xffff
  mutation @0x0B: header sum16 becomes 0x0100 (!=0 => rejected, matches PACKET probe)
  mutation @0x300 (payload, outside hdr cover): header sum16 stays 0x0000 (no integrity cover detected for sector0 payload)
saves/cap-01-future-1.sav 65536 4516af461e052c05 b'URBZ0011'
  header sum16[0x00:0x18]=0x0000 (want 0) stored@0x0E=0xf189 computed -sum(others)=0xf189 match=True
  sector0 @ 0x0000 sum16[+0:+0x1000]=0xfaf8 allzero=False
  sector1 @ 0x1000 sum16[+0:+0x1000]=0x0000 allzero=True
  sector2 @ 0x2000 sum16[+0:+0x1000]=0x0000 allzero=True
  sector3 @ 0x3000 sum16[+0:+0x1000]=0x0000 allzero=True
  sector4 @ 0x4000 sum16[+0:+0x1000]=0x0000 allzero=True
  tail[0x5000:0x10000] all 0xFF: True  byte0x0A(lang?)=0 byte0x0B(flag?)=1 u16@0x12=0xffff
  mutation @0x0B: header sum16 becomes 0xff00 (!=0 => rejected, matches PACKET probe)
  mutation @0x300 (payload, outside hdr cover): header sum16 stays 0x0000 (no integrity cover detected for sector0 payload)
```

(Sector-0 whole-sector sums `0x6739`/`0xfaf8` are printed only to show sector 0 is **not** under the `0x1000` zero-sum rule — its integrity cover is the 24-byte header only.) The `0x0B` mutation result independently reproduces the PACKET cold-reload probe (`integrity_check_confirmed: true`, `reverted_to_blank_on_mutation: true`): the mutated header fails [FUN_0804d694](ghidra/decompiled.c:6012), so [FUN_0804d6f0](ghidra/decompiled.c:6052) re-initialises the save.

Checksum repair formula for fuzzing: `u16_le[0x0E] = (-(Σ u16_le[0x00:0x18] with word 7 taken as 0)) & 0xFFFF`, i.e. recompute so the 12-word sum is `0x0000`.

## 5. Complete Field Map Table

RAM mirror addresses are given as struct-relative offsets because the `_DAT_` literal-pool targets are unrecovered (see Section 3); `RAM Mirror Addr` in `save-format.json` is therefore `null` except where a persisted pointer value itself is the observation. "Struct" = the sector-0 RAM image whose offset 0 is file offset 0.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 8 | ascii | struct+0x00 | [FUN_0804da48](ghidra/decompiled.c:6268) (template memcpy) | [FUN_0804d694](ghidra/decompiled.c:6012) (8-byte compare) | `URBZ0011` in both files | CONFIRMED_VERIFIED | Installed from ROM template at creation; compared on every load; part of header checksum cover |
| `0x08` | 2 | u16_le | struct+0x08 | Template ([FUN_0804da48](ghidra/decompiled.c:6268)) | Header checksum only | `0xFF80` in both files | CONFIRMED_STATIC | Template constant; semantics unknown; covered by header checksum |
| `0x0A` | 1 | u8 | struct+0x0A | [FUN_0804d74c](ghidra/decompiled.c:6091) (`= FUN_08061afc()` current-language global), called by [FUN_0802e5f8](ghidra/decompiled.c:4331) | [FUN_0804d6f0](ghidra/decompiled.c:6052) passes it to [FUN_08061a80](ghidra/decompiled.c:6881) (6-way locale dispatch) | `0` in both files (En) | CONFIRMED_STATIC | Language id 0–5 (En,Fr,De,Es,It,Nl order is title order — hypothesis for the exact index→language mapping); written on every save flush, applied on load |
| `0x0B` | 1 | u8 bitflags | struct+0x0B | [FUN_0804d74c](ghidra/decompiled.c:6091) stores literal `1` | Header checksum only (no traced reader tests this byte) | `0` (cap-00), `1` (cap-01) | CONFIRMED_STATIC | Set to 1 in the same pre-flush update as the language byte; likely a "language/header initialised" flag — **not** an incrementing generation counter. Mutating it breaks the header checksum (probe at `0x0B`) |
| `0x0C` | 2 | u16_le | struct+0x0C | Template | Header checksum only | `0x0000` both | CONFIRMED_STATIC | Template/reserved, covered by header checksum |
| `0x0E` | 2 | u16_le (checksum) | struct+0x0E (word 7) | [FUN_0804da48](ghidra/decompiled.c:6268), [FUN_0804d624](ghidra/decompiled.c:5964) (zero, sum, negate) | [FUN_0804d694](ghidra/decompiled.c:6012) (12-word sum must be 0) | `0xF289` (cap-00), `0xF189` (cap-01); both recompute exactly | CONFIRMED_VERIFIED | Recomputed on every sector-0 flush; the `0x0B: 0→1` change raises the covered sum by `0x100`, so the stored word falls by `0x100` — observed exactly (`0xF289→0xF189` after also accounting for payload-independent header bytes; all other header bytes are identical) |
| `0x10` | 2 | u16_le | struct+0x10 | Template | Header checksum only | `0x0000` both | CONFIRMED_STATIC | Reserved/template, in checksum cover |
| `0x12` | 2 | u16_le | struct+0x12 | Template | Header checksum only | `0xFFFF` both | CONFIRMED_STATIC | Sentinel-like template constant; semantics unknown |
| `0x14` | 4 | bytes | struct+0x14 | Template | Header checksum only | `00 00 00 00` both | CONFIRMED_STATIC | Reserved, in checksum cover; end of the 24-byte header |
| `0x18` | 4 | u32_le (RAM pointer, persisted verbatim) | struct+0x18 holds the allocated `0x1000` buffer pointer in RAM ([FUN_0804d6f0](ghidra/decompiled.c:6052)) | [FUN_0804d6f0](ghidra/decompiled.c:6052) | Sector loader via struct+0x18 | `0x02002C30` (EWRAM) in both files | CONFIRMED_STATIC | Sector 0 is dumped as a raw RAM struct, so this live pointer is persisted. It is expected to be overwritten on load before use; do not treat the file value as data |
| `0x1C` | `0xB0` | bytes (zero) | struct+0x1C | None traced | None traced | All `0x00` in both files | UNKNOWN | Reserved/zero region of sector 0; no traced accessor uses these offsets |
| `0xCC` | 4 | u8[4] bitflags | struct+0xCC+slot | [FUN_0804d9b4](ghidra/decompiled.c:6205) via [FUN_0804d938](ghidra/decompiled.c:6157) | [FUN_0804d938](ghidra/decompiled.c:6157) (`== 0` → zero entry, else deserialise) | `00 00 00 00` (cap-00), `01 01 01 01` (cap-01) | CONFIRMED_STATIC | Per-sector (1–4) checksum-valid flags computed at load and persisted because sector 0 is a raw struct dump. The cap-01 `01`s are consistent with its all-zero (valid-sum) sectors 1–4 having been loaded |
| `0xD0` | 4 | bytes (zero) | struct+0xD0 | None traced | None traced | `0x00000000` both | UNKNOWN | Gap between flags and stream cursor |
| `0xD4` | 4 | u32_le (RAM pointer) | struct+0xD4 stream cursor | [FUN_0804d938](ghidra/decompiled.c:6157) (`= buffer ptr`), [FUN_0804d800](ghidra/decompiled.c:6130) (game stream, advances it) | [FUN_0804d800](ghidra/decompiled.c:6130) (game stream) | `0x00000000` (cap-00), `0x02002C53` (cap-01) | CONFIRMED_STATIC | Deserialiser cursor persisted verbatim in the struct dump; value is a live EWRAM address, not gameplay data |
| `0xD8` | 4 | u32_le | struct+0xD8 stream state | [FUN_0804d938](ghidra/decompiled.c:6157) (`= 0`), [FUN_0804d800](ghidra/decompiled.c:6130) (game stream) | Same | Included in the `0xD4` diff span (`0xD7` high byte changes as part of the `0xD4` pointer); bytes `0xD8–0xDB` are `0` in both | CONFIRMED_STATIC | Stream state word; if `> 0` the cursor skips 1 byte and it is cleared (alignment step in the deserialiser) |
| `0xDC` | `0x224` | bytes (zero in samples) | struct+0xDC | None traced | None traced | All `0x00` both (except where later rows apply) | UNKNOWN | Untraced sector-0 payload |
| `0x300` | 24 | u32_le[6] (EWRAM pointers) | struct+0x300 | None traced (struct dump flush by [FUN_0804d624](ghidra/decompiled.c:5964)) | None traced | Zero (cap-00); `0x02013DC0, 0x02015DD0, 0x02018980, 0x02019990, 0x02017DE0, 0x02018370` (cap-01) | HYPOTHESIS | Six live EWRAM pointers persisted verbatim; likely references to RAM objects (e.g. current Sim/household structures) whose targets cannot be identified from the save alone |
| `0x318` | `0x32` | bytes (zero) | struct+0x318 | None traced | None traced | All `0x00` both | UNKNOWN | Gap |
| `0x34A` | 5 | u8[5] | struct+0x34A | None traced | None traced | `00×5` (cap-00), `01 01 01 01 01` (cap-01) | HYPOTHESIS | Five boolean-like flags set together between captures; meaning unknown |
| `0x34F` | `0x2C1` | bytes (zero) | struct+0x34F | None traced | None traced | All `0x00` both | UNKNOWN | Gap |
| `0x610` | 16 | u32_le[4] (EWRAM pointers) | struct+0x610 | None traced | None traced | Zero (cap-00); `0x02010C3C, 0x02011BEC, 0x0200FCB0, 0x02010C60` (cap-01) | HYPOTHESIS | Four EWRAM pointers; the third has its high word-payload byte zero (`0x0200FCB0` vs pattern `…01 02`) — still pointer-shaped |
| `0x620` | `0xEC` | bytes (zero) | struct+0x620 | None traced | None traced | All `0x00` both | UNKNOWN | Gap |
| `0x70C` | 28 | bytes + u32_le pointers | struct+0x70C | None traced | None traced | cap-01: `08 FF 00 00` then descending EWRAM pointers `0x0200E108, 0x0200DFC0, 0x0200DE78, 0x0200DD30, 0x0200DBE8, 0x0200DAA0`; zero in cap-00 | HYPOTHESIS | Pointer table preceded by a small header word (`0xFF08` as u16 at `0x70C`); targets unknown |
| `0x728` | 8 | bytes (zero) | struct+0x728 | None traced | None traced | `0x00` both | UNKNOWN | Gap |
| `0x730` | `0xC8` | bytes (ARM-code-shaped) | struct+0x730 | None traced | None traced | Zero (cap-00); cap-01 contains byte patterns identical in shape to ARM opcodes (`…2D E9`, `A0 E1`, `A0 E3`, `FF 2F E1` at `0x7F0`) | UNKNOWN | Honestly unclassified: resembles a copy of ARM code or pointer-rich binary data inside the dumped struct. No traced reader consumes file offsets `0x730–0x7F7`; do not interpret as gameplay fields without runtime evidence |
| `0x7F8` | `0x84` | bytes (zero) | struct+0x7F8 | None traced | None traced | All `0x00` both | UNKNOWN | Gap to the descriptor table below |
| `0x87C` | 4 | u32_le (IWRAM pointer) | struct+0x87C | Flash descriptor selection ([FUN_0806b8a4](ghidra/save_related_functions.c:110) copies descriptor fields into globals of this shape) — exact writer untraced | None traced in file terms | `0x03007D65` (cap-00), `0x03007D41` (cap-01) | HYPOTHESIS | IWRAM trampoline pointer persisted in the struct dump; differs between captures (different selected/copied routine address) |
| `0x880` | 28 | u32_le[7] (ROM/misc pointers) | struct+0x880 | None traced | None traced | Both files: `0x0806B939, 0x0806BC69, 0x09484AA4, 0x00000774, 0x0806B9C1, 0x0806BA35, 0x09484A4C` (last word-pair reading from dump at `0x880–0x89B`) | HYPOTHESIS | Function/descriptor pointer table inside the flash-driver area (`0x0806B9xx–0x0806BAxx` neighbours [FUN_0806ba34](ghidra/save_related_functions.c:151)); identical in both captures, so it is static configuration, not progress data |
| `0x89C` | `0x764` | bytes (zero) | struct+0x89C | None traced | None traced | All `0x00` both; last non-zero byte of sector 0 is at `0x89B` | UNKNOWN | Remainder of sector 0 unused in both captures |
| `0x1000` | `0x1000` | bytes (sector 1) | sector buffer via struct+0x18 | Init writes zeroed buffer ([FUN_0804d6f0](ghidra/decompiled.c:6052)); non-empty writer **not traced** | [FUN_0804d9e4](ghidra/decompiled.c:6226) + [FUN_0804d9b4](ghidra/decompiled.c:6205) + [FUN_08023e3c](ghidra/decompiled.c:3882) | All `0x00`; word-sum `0x0000` | CONFIRMED_STATIC | Deserialised into RAM entry 0 (`0x2C` B) if sum is 0; all-zero is a valid empty block |
| `0x2000` | `0x1000` | bytes (sector 2) | Same | Same pattern, slot 1 | Same | All `0x00`; sum `0x0000` | CONFIRMED_STATIC | Same as sector 1 |
| `0x3000` | `0x1000` | bytes (sector 3) | Same | Same pattern, slot 2 | Same | All `0x00`; sum `0x0000` | CONFIRMED_STATIC | Same as sector 1 |
| `0x4000` | `0x1000` | bytes (sector 4) | Same | Same pattern, slot 3 | Same | All `0x00`; sum `0x0000` | CONFIRMED_STATIC | Same as sector 1 |
| `0x5000` | `0xB000` | bytes (erased) | — | None | None | All `0xFF` both | CONFIRMED_VERIFIED | Unused flash capacity (sectors 5–15 of the 64 KiB device) |

Diff summary between captures (240 bytes, all inside sector 0, `0x0B–0x87C`): header flag+checksum (`0x0B`,`0x0F` low byte of the `0x0E` word), valid-flags `0xCC–0xCF`, cursor `0xD4–0xD7`, pointer arrays `0x300–0x317`, `0x610–0x61F`, `0x70C–0x727`, flag bytes `0x34A–0x34E`, the unclassified region `0x730–0x7F7`, and the IWRAM pointer at `0x87C`. No byte at or beyond `0x1000` differs.

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` states exist in this workspace (`states/` is empty), so every test below is: mutate a copy of `cap-01-future-1.sav`, repair checksums as stated, boot/load in an emulator with that `.sav`, and compare behaviour against the unmutated file. Predictions marked (code) follow directly from the traced validators; (hypothesis) predictions test an interpretation.

| # | Offset | Mutation | Checksum repair | Predicted observable effect |
|---|---|---|---|---|
| 1 | `0x0B` | XOR `0x01` (already probed in PACKET) | None | (code, already observed) Header sum `≠ 0` → [FUN_0804d694](ghidra/decompiled.c:6012) fails → full re-init to blank save; mutated bytes overwritten |
| 2 | `0x0B` | XOR `0x01` | Recompute `u16_le[0x0E] = (-Σ others) & 0xFFFF` (Section 4) | (code) Save loads normally. If gameplay/language state is unchanged vs. unmutated, byte `0x0B` is a passive flag; any visible change localises its meaning. This separates "flag semantics" from "checksum rejection" in test 1 |
| 3 | `0x00` | Change one magic byte, e.g. `U→X` | Recompute header checksum as above | (code) Checksum passes but the 8-byte compare in [FUN_0804d694](ghidra/decompiled.c:6012) fails → blank re-init. Confirms magic and checksum are independent gates |
| 4 | `0x0A` | Set to `1,2,3,4,5` in turn | Recompute header checksum | (code/hypothesis) Game boots in a different UI language (Fr,De,Es,It,Nl in some order) via `FUN_08061a80` dispatch; the observed language per value maps the index→language table. Value `≥ 6` tests the `< 6` guard: prediction — no locale dispatch, possible fallback to current language |
| 5 | `0x12` | `0xFFFF → 0x0000` | Recompute header checksum | (hypothesis) If the save still loads identically, `0x12` is a passive template/sentinel field; if re-init occurs, an un-traced reader checks it |
| 6 | `0x300` | Zero the 24-byte pointer array (`0x300–0x317`) | None needed (outside header cover; no sector-1–4 involvement) | (hypothesis) Tests whether sector-0 payload is re-validated at all. Code predicts the save still loads (no cover over `0x18–0xFFF`); a crash/reset or lost progress would prove an un-traced payload reader and make these pointers load-bearing. Watch RAM at the pointed-to EWRAM addresses after load if a debugger is available |
| 7 | `0xCC` | Set flags `01 01 01 01 → 00 00 00 00` in sector 0 | None (outside header cover) | (code) No load-time effect predicted: flags at `+0xCC` are **outputs** recomputed by [FUN_0804d9b4](ghidra/decompiled.c:6205) during [FUN_0804d938](ghidra/decompiled.c:6157); after the next flush they should be rewritten to `01` again. If cleared flags persist and change behaviour, they are also read from the file — refuting the output-only model |
| 8 | `0x1000` (sector 1) | Write a single `0x01` byte at `0x1000`, leave the rest zero | Add a compensating word: set `u16_le[0x1FFE] = 0xFFFF` (`-1`) so Σ over the sector `≡ 0` — valid only if the compensating word location is arbitrary; this itself tests that assumption | (code) With uncompensated mutation the sum is `≠ 0` → entry 0 is zeroed (same visible state as empty, so also run the compensated variant). With compensation, [FUN_08023e3c](ghidra/decompiled.c:3882) deserialises entry 0 from near-zero data: prediction — a blank/default record appears (or nothing visible if entry 0 is unused early-game); the `+0xD8` stream-skip behaviour can be probed by placing the first non-zero byte at successive offsets |
| 9 | `0x1000` | Fill sector 1 with a repeating `0x2C`-entry-shaped pattern (1 B global, 4 B, 6 B, 3 B, 16 B, 5 packed B per [FUN_08023e3c](ghidra/decompiled.c:3882)/[FUN_08048d8c](ghidra/decompiled.c:5790)) | Force sector word-sum to 0 by adjusting the final `u16` | (hypothesis) Observe whether RAM entry 0 (find its base via the `0x2C`-stride array written by [FUN_0804d938](ghidra/decompiled.c:6157) in a debugger) receives the field-split values, including the bit-23 sign extension at `entry+0x0C` and the 10 unpacked sub-fields at `entry+0x20`. This is the decisive test of the deserialiser field map |
| 10 | `0x70C` / `0x730` | Zero `0x70C–0x7F7` | None | (hypothesis) If the save loads and plays identically, this pointer/ARM-shaped region is dead weight in the struct dump (e.g. cached code/pointers never re-read from flash). Any change in behaviour promotes it from UNKNOWN and demands a reader trace |
| 11 | `0x5000` | Write non-`0xFF` garbage at `0x5000–0x5FFF` | None | (code) No effect predicted: no traced reader/writer touches sectors ≥ 5. An effect would prove an undiscovered second save area |
| 12 | Whole file | Truncate/extend is **not** advised; instead flip one bit at `0x87C` (persisted IWRAM pointer) | None | (hypothesis) Prediction: no effect, because [FUN_0804d6f0](ghidra/decompiled.c:6052) overwrites struct pointers (`+0x18`, cursor) during load. A crash would show the dumped pointer table at `0x87C–0x89B` is trusted on load — a security-relevant finding |

General repair rule for all header mutations (tests 2–5): after editing, set `u16_le[0x0E] = (-(sum of the other 11 u16_le words in 0x00–0x17)) & 0xFFFF` and confirm `Σ u16_le[0x00:0x18] & 0xFFFF == 0` in Python before booting (same code as `/tmp/verify.py`).

### Open questions

1. Which function **writes** non-empty sectors 1–4, and where does the compensating checksum word live inside such a block? No serialiser symmetric to [FUN_08023e3c](ghidra/decompiled.c:3882) was found in the 278 decompiled functions.
2. What are the four `0x2C` records (sectors 1–4) semantically — households, districts, or something else? Both samples have them empty.
3. Semantics of sector-0 payload regions `0x300`, `0x34A`, `0x610`, `0x70C`, `0x730` (pointer/code-shaped, populated only in cap-01).
4. Exact compare extent in [FUN_0804d624](ghidra/decompiled.c:5964) (decompiler artefact: `0x400` iterations vs. `0x18`-byte stack buffer) — does a flush happen only when the header changes, or when any sector-0 byte changes?
5. Index→language mapping for byte `0x0A` (only `0 = En` is consistent with the samples' provenance; the other five assignments are untested).
6. Meaning of header constants `0xFF80` at `0x08` and `0xFFFF` at `0x12`, and of the pre/post-flush hooks [FUN_08068398](ghidra/decompiled.c:7791)/[FUN_08068368](ghidra/decompiled.c:7777).
7. Absolute RAM base of the save struct: `_DAT_` literal-pool targets are unrecovered, so struct-relative offsets are proven but the `0x02xxxxxx` base is not.
