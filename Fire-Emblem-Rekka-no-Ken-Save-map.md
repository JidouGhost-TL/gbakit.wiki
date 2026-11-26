> **[← Back to Fire Emblem - Rekka no Ken](Fire-Emblem-Rekka-no-Ken)** · **[Save Data Index](Save-Data)** · Release Key: `AFEJ-r0-f08ba500343d0663` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/fire-emblem-rekka-no-ken/fire-emblem-rekka-no-ken.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/fire-emblem-rekka-no-ken/save-format.json) (`gbakit-save-research/1`).

# GBA Clean-Room Save Format Report — Fire Emblem - Rekka no Ken (Japan) (Beta) (2003-02-19)

Release key: `AFEJ-r0-f08ba500343d0663` · Game code `AFEJ` / header family `AFE` · Community `comm-009`
ROM SHA-256: `f08ba500343d0663525d5e8b9c739047f7646108e746fcb35c15d58faa19b1ea`
Evidence used, and only this evidence: `PACKET.md`, `saves/cap-00-future-0.sav`,
`saves/cap-01-future-1.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c`
(291 trace-guided functions), `ghidra/save_related_functions.c`, `ghidra/callgraph.json`,
plus standard GBA hardware addresses named in `PACKET.md`. No third-party game wiki,
decompilation, or cheat table was used. `_DAT_0x08......` pointer-table values are **not
resolved to their ROM contents anywhere in this workspace**, so every conclusion that would
require reading a `_DAT_` value is labelled accordingly below.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven by both decompiled code and real `.sav` bytes (`CONFIRMED_VERIFIED`):

- The save is a 32,768-byte SRAM image, fill byte `0xFF`, with three non-`0xFF` spans:
  `0x0000–0x0063` (100 B), `0x7038–0x70BF` (136 B), `0x70F8–0x711F` (40 B). 276 non-fill bytes in each sample.
- A 100-byte header block at file offset `0x0000` starts with the ASCII magic `AGB-FE7\0`,
  is validated by `FUN_080a1370` (string compare + `u32 @ +8` compare + `u16 @ +0xC` compare +
  checksum compare), and is created by `FUN_080a142c` / written by `FUN_080a13f0`.
- One checksum algorithm is used by every save block: `FUN_080a1344`, a 16-bit
  `(sum16 + xor16) mod 2^16` over little-endian `u16` words. It **verifies non-trivially** on
  the header block (computed `0xa990` = stored `0xa990` at `+0x60`, both samples) and on the
  20-byte block at `0x70F8` (computed `0x0800` = stored `0x0800` at `+0x10` in
  `cap-01-future-1.sav`, where the payload is non-zero; `0x0000=0x0000` in `cap-00-future-0.sav`).
- The only two bytes that differ between the two samples (`0x7103: 0x00→0x04`,
  `0x7109: 0x00→0x08`) are exactly one payload-bit set plus its checksum-byte update in that
  20-byte block: set bit 90 (`u32` word 2, bit 26) of a 128-bit bit array. This matches the
  only traced in-game writer of that block type, `FUN_080a24b8`, called from `FUN_08003e04`.

Static-only (`CONFIRMED_STATIC` — code is unambiguous, `.sav` bytes are all-zero so they
cannot independently confirm it):

- Four further block types exist with the same checksum: a second 100-byte block
  (`FUN_080a1f28`/`FUN_080a1f84`), a 36-byte block (`FUN_080a1e50`/`FUN_080a1ea8`), and two
  20-byte bit-array blocks (`FUN_080a23fc`/`FUN_080a2454`, `FUN_080a2520`/`FUN_080a2578`).
  Their sizes sum with the header to exactly the 276 active bytes (100+100+36+20+20),
  which strongly constrains, but does not by itself prove, their file offsets.
- The low-level SRAM byte-copy / write-with-verify / read path
  (`FUN_080c1000`, `FUN_080c1124`, trampoline `func_0x080c11a4`, wrapper `FUN_080a12a0`).

Open / hypothesis (`HYPOTHESIS` / `UNKNOWN`):

- Exact file offsets of the second 100-byte block, the 36-byte block, and which of the two
  20-byte blocks sits at `0x70F8` vs `0x710C` (sizes fit two orders; zero payloads cannot
  discriminate — see §2).
- The 36-byte block's checksum length anomaly (writer and validator both pass `0x24`,
  i.e. the stored word at `+0x22` is inside the summed range — see §4).
- No fixed EWRAM/IWRAM mirror address (`0x02xxxxxx`/`0x03xxxxxx`) can be named for any
  field: all traced buffers are stack buffers and all `_DAT_` pointer values are unresolved.
- `FUN_080a1558` (seven 16-byte records) and `FUN_080a01f0` (100-byte read, then a
  `0x8000`-byte read, five-way branch on `u32 @ +8`) use the same read trampoline but
  cannot be placed in the `.sav` layout from the available evidence.
- Negative result: the two "MMIO seed" functions in `ghidra/save_related_functions.c`,
  `FUN_080c126c` and `FUN_080c1424`, are **not save functions at all**. They are signed
  divide/remainder library routines (shift-and-subtract loops, `func_0x080c1268()` trap on
  divisor 0, no memory-mapped I/O anywhere in their bodies). The seed extraction is a
  false positive; the real save cluster is at `0x080a12xx–0x080a25xx` plus
  `0x080c1000/0x080c1124/0x080c11a4`, found by following `FUN_080a1344` and its callers.
- Negative result: no Flash command sequence (`0x5555`/`0x2AAA` writes), no EEPROM DMA3
  pattern (`0x040000D4`), and no literal `0x0E000000`/`0x04000204` appears anywhere in
  `ghidra/decompiled.c` (full-text search, 0 hits each). The traced save path is SRAM-style
  byte copy with read-back verification, consistent with the `SRAM 256K` media in `PACKET.md`.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM (`sram`) | `PACKET.md` "SRAM 256K" = 256 Kbit = 32,768 B; byte-copy + verify driver (§3); no Flash/EEPROM signatures |
| Total size | 32,768 bytes (`0x8000`) | Both `.sav` files are exactly 32,768 B (Python `len`) |
| SDK save tags in ROM | none | `PACKET.md` "none detected"; no tag string in decompiled text |
| Fill / erased byte | `0xFF` | 32,492 of 32,768 bytes are `0xFF` in each sample; erase routine `FUN_080a1308` writes `0xFF` chunks |
| SHA-256 (cap-00) | `5156cfb86b94f24014e2fb22eb5602d94db21f03cb5a3ab218d8a688c26da278` | Python `hashlib.sha256` |
| SHA-256 (cap-01) | `024bbac8f97586ed4d43f407ccd27e9f069cc59b44e86b88d3394f0de46f316f` | Python `hashlib.sha256` |

Active (non-`0xFF`) spans, identical in both samples (Python scan; matches
`saves/hexdump_and_diffs.txt`):

```
0x0000..0x0063   100 B   header block (magic AGB-FE7)          CONFIRMED_VERIFIED
0x0064..0x7037  28,628 B  0xFF, never written in these samples
0x7038..0x70BF   136 B   all 0x00 = 100 B block + 36 B block   HYPOTHESIS (order, see below)
0x70C0..0x70F7    56 B   0xFF gap
0x70F8..0x711F    40 B   two 20 B bit-array blocks             CONFIRMED_VERIFIED for block at 0x70F8; order HYPOTHESIS
0x7120..0x7FFF  3,808 B  0xFF, never written in these samples
```

Slot geometry. There are **no save "slots" in the usual multi-slot sense and no backup
copies**: the string `AGB-FE7` occurs exactly once in each file (Python search at `0x0`
only), no block is duplicated at a second offset, and no generation/sequence counter
changes between samples (the whole header block is byte-identical between samples;
`u32 @ +8 = 0x00030115` is a constant compared against a ROM constant by
`FUN_080a1370`, not a counter). Instead, the image is a set of five independent,
separately-checksummed blocks, each with its own validator/writer pair:

| Block | Size | Checksum len → stored at | Validator | Writer | Creator (default) | Proposed file offset |
|---|---|---|---|---|---|---|
| A — header | 100 | `0x50` → `+0x60` | `FUN_080a1370` | `FUN_080a13f0` | `FUN_080a142c` | `0x0000` CONFIRMED_VERIFIED |
| B — data100 | 100 | `0x60` → `+0x60` | `FUN_080a1f28` | `FUN_080a1f84` | `FUN_080a1fb4` | `0x7038` HYPOTHESIS |
| C — data36 | 36 (`0x24`) | `0x24`† → `+0x22` | `FUN_080a1e50` | `FUN_080a1ea8` | `FUN_080a1508` | `0x709C` HYPOTHESIS |
| D — bits20 #1 | 20 (`0x14`) | `0x10` → `+0x10` | `FUN_080a23fc` | `FUN_080a2454` | `FUN_080a23d0` | `0x70F8` HYPOTHESIS (which of D/E) |
| E — bits20 #2 | 20 (`0x14`) | `0x10` → `+0x10` | `FUN_080a2520` | `FUN_080a2578` | `FUN_080a24f4` | `0x710C` HYPOTHESIS (which of D/E) |

† See the 36-byte anomaly in §4.

Why these offsets are only `HYPOTHESIS`: every block's SRAM destination is computed from
unresolved `_DAT_` values (e.g. writer `FUN_080a1f84` calls
`FUN_080a12a0(param_1, *_DAT_080a1fac + _DAT_080a1fb0, 100)`), so no code-visible offset
exists in the workspace. The assignment above is the smallest layout consistent with the
samples: 100+36 = 136 = the `0x7038` span and 20+20 = 40 = the `0x70F8` span, with every
block zero-filled by its creator (so an all-`0x00` span is exactly what a freshly created
B/C/D/E looks like, and an `0xFF` byte inside a block's span would have contradicted it).
Two orders fit each span (B-then-C or C-then-B starting at `0x7038`; D/E in either order at
`0x70F8`), and all-zero payloads give no checksum discrimination (0 over any range = stored 0).
Boot validation order in `FUN_08000a20` is A, C, B, D, E — which is *not* assumed to be
file order and is noted here only to show it cannot settle the question either.

Selection rule / redundancy: none. There is no primary/backup pair and no "pick newest"
logic in any traced function. Each block is independently validated at boot by
`FUN_08000a20`; a block that fails validation is **recreated to its default in place**
(zero-filled, or the fixed header template for block A) and rewritten. The cold-reload
probe in `PACKET.md` (`probe_offset_hex 0x7103`, `integrity_check_confirmed: true`,
`save_rewritten_after_mutation: true`, `reverted_to_blank_on_mutation: false`) is
consistent with this: mutating a payload byte of the `0x70F8` block breaks its
`FUN_080a1344` checksum, and the boot path rewrites (recreates) the block rather than
blanking the whole save.

Erase behaviour: `FUN_080a1308` fills a 64-byte stack buffer with `0xFFFFFFFF` and writes
it in `0x40`-byte chunks via `FUN_080a12a0(auStack_50, *piVar1 + iVar4 * 0x40, 0x40)` for
`iVar4 = 0.._DAT_080a1340` (base and count unresolved). It is called by the header creator
`FUN_080a142c` before writing a fresh header, and by every branch of `FUN_080a01f0`.
Its exact span is `UNKNOWN`.

## 3. Save Writer, Reader & Caller-Chain Architecture

How callers were mapped. Three independent routes were cross-checked: (1) literal text
search of `ghidra/decompiled.c` for `func_0x08…` / `FUN_08…` call sites — the most
complete route, because most functions end in an `UNRECOVERED_JUMPTABLE` tail jump that
makes Ghidra's recovered call graph drop edges; (2) `ghidra/callgraph.json` `callers`/
`callees` (291 nodes) — corroborates many edges but is missing e.g. all
`FUN_08000a20 → creator` edges that are plainly visible in the C text, so absence in the
callgraph was never treated as evidence of absence; (3) argument-shape analysis at each
call site (buffer, length, stored-offset arithmetic) matched against the `.sav` layout.
Where callgraph and C text disagree, the C text is quoted and the disagreement is noted.

### 3.1 Low-level hardware I/O driver

| Addr | Role | Body / call-site proof | Confidence |
|---|---|---|---|
| `0x080c1000` `FUN_080c1000(src,dst,len)` | Byte copy (SRAM write/read primitive) | `*_DAT_080c1038 = *_DAT_080c1038 & (ushort)_DAT_080c103c \| 3;` then `while (len-- != -1) *dst++ = *src++;`. Setting low bits `\| 3` on a register before a byte-wise copy is consistent with selecting slow SRAM wait states at `WAITCNT 0x04000204`, but the `_DAT_` values are unresolved, so the register identity is HYPOTHESIS. | CONFIRMED_STATIC (copy); HYPOTHESIS (WAITCNT) |
| `0x080c1124` `FUN_080c1124(src,dst,len)` | Write-with-verify, 3 retries | `for (bVar1 = 0; bVar1 < 3; bVar1++) { FUN_080c1000(param_1,param_2,param_3); param_4 = func_0x080c11a4(param_1,param_2,param_3,*_DAT_080c1160); if (param_4 == 0) break; }` — write, then verify via the `0x080c11a4` trampoline; a non-zero (mismatch) result retries the write. | CONFIRMED_STATIC |
| `0x080c11a4` `func_0x080c11a4(sram,buf,len,?)` | SRAM read (and verify primitive) | Body not recovered — it is one of six consecutive 4-byte trampoline slots `0x080c1198, 0x080c119c, 0x080c11a0, 0x080c11a4, 0x080c11a8, 0x080c11b0`, each decompiled as an unrecovered indirect jump. Its role is inferred from call sites: every validator calls it to fill a fresh, uninitialised stack buffer from SRAM and then immediately string-compares / checksums that buffer (e.g. `FUN_080a1370`), which is only meaningful if it reads; `FUN_080a121c` writes a 4-byte pattern with `FUN_080c1000`, reads it back with `func_0x080c11a4`, and sets a present-flag from the comparison. In `FUN_080c1124` the same slot's non-zero return drives write retries, consistent with a read-back/verify returning a mismatch indication. Exact return semantics: UNKNOWN. | CONFIRMED_STATIC (read); UNKNOWN (return value) |
| `0x080a12a0` `FUN_080a12a0(buf,sram_addr,len)` | Game-level checked write wrapper | Asserts/logs if `param_2 > _DAT_080a12f4`, then `iVar1 = func_0x080c1124(param_1,param_2,param_3);` and on failure (`iVar1 != 0` and a debug flag byte set) calls the text-output routine `FUN_08004f38` + `func_0x08004f1c(iVar1,8)`. Sole caller set: all block writers + erase (below). | CONFIRMED_STATIC |
| `0x080a1308` `FUN_080a1308()` | Erase-to-`0xFF` | See §2. Callees: `FUN_080a12a0` only. Callers (text): `FUN_080a142c`, `FUN_080a01f0`. | CONFIRMED_STATIC |
| `0x080a121c` `FUN_080a121c()` | SRAM presence / writability probe | Calls `func_0x080c108c()` (an unrecovered setup routine that itself copies `u16` ranges and sets `\| 3` on a register), sets `*_DAT_080a127c \|= 0x2000`, writes a 4-byte ROM constant (`_DAT_080a1274`) to `*_DAT_080a1280 + _DAT_080a1284` via `FUN_080c1000`, reads it back via `func_0x080c11a4` into a second constant-initialised word, and stores `*(bool *)_DAT_080a128c = (readback == written)`. | CONFIRMED_STATIC |
| `0x080a1290` `FUN_080a1290()` | "SRAM present" gate | `return (int)*_DAT_080a129c;` — returns the flag set by `FUN_080a121c`. Every validator begins `if (FUN_080a1290() == '\0') return 0;`, so no block is read or recreated when SRAM is absent/failed. Callers (text and callgraph agree): `0x080a1370, 0x080a1e50, 0x080a1f28, 0x080a23fc, 0x080a2520, 0x080a34ac, 0x080a3dd0`. | CONFIRMED_STATIC |
| `0x080c0f58` / `0x080c0f5c` | BIOS `CpuSet` (SWI `0x0C`) / `CpuFastSet` (SWI `0x0B`) thunks | Bodies are literally `software_interrupt(0xc);` / `software_interrupt(0xb);`. Used by creators to zero-fill stack buffers (e.g. `FUN_080a1fb4`: `auStack_8[0] = 0; func_0x080c0f5c(auStack_8, auStack_6c, _DAT_080a1fd8);`) — **not** save-media I/O. Also present: `0x080c0f54` SWI `0x0E`, `0x080c0f60` SWI 6 (divide), `0x080c0fb8` SWI 5. | CONFIRMED_STATIC |
| `0x080c126c`, `0x080c1424` | Signed divide / remainder (**false MMIO seeds**) | See §1. No MMIO access; call `func_0x080c1268()` only on divisor 0. Callgraph: no callers. | CONFIRMED_STATIC (not save) |

No Flash driver (no `0x5555`/`0x2AAA` command writes, no sector-erase or byte-program
routine) and no EEPROM driver (no DMA3 `0x040000D4` setup, no serial bitstream) exists in
the traced function set. SRAM on GBA is memory-mapped at `0x0E000000` (8-bit bus, hence the
byte-wise copy loop in `FUN_080c1000`); the base value itself never appears as a literal
because all addresses arrive via unresolved `_DAT_` pointers — stated here as the standard
hardware mapping allowed by `PACKET.md`, not as a workspace-proven literal.

### 3.2 Serialization, validation, and checksum routines

One pattern is repeated for every block: a validator reads the block into a stack buffer
with `func_0x080c11a4`, recomputes `FUN_080a1344` over a block-specific length, and
compares against the stored `u16`; a writer recomputes and stores the checksum, then
flushes the whole block with `FUN_080a12a0` → `FUN_080c1124` (write + verify, 3 retries);
a creator zero-fills a stack buffer with `CpuFastSet`, sets any fixed fields, and calls
the writer. There is no separate serialisation step — the stack buffer *is* the on-media
layout (fields are accessed at the same `param_1 + offset` in validators, creators, and
writers).

| Addr | Role | Proof (decompiled C) |
|---|---|---|
| `0x080a1344` `FUN_080a1344(ushort *buf, int len_bytes) -> u16` | Checksum | Full body in §4. Callers (text): all five validators and all five writers. |
| `0x080a1370` validate A (100 B) | Validator | `func_0x080c11a4(*_DAT_080a13d4, param_1, 100, *_DAT_080a13d0);` then `FUN_08012cdc(param_1, _DAT_080a13d8)` (string-equal, `FUN_08012cdc` is a byte-wise compare returning 1 on equal) `&& *(int *)(param_1 + 8) == _DAT_080a13dc && *(ushort *)(param_1 + 0xc) == _DAT_080a13e0 && *(short *)(param_1 + 0x60) == FUN_080a1344(param_1, 0x50)`. |
| `0x080a13f0` write A | Writer | `*(undefined2 *)(param_1 + 0x60) = FUN_080a1344(param_1, 0x50); FUN_080a12a0(param_1, *_DAT_080a1414, 100);` |
| `0x080a142c` create A | Creator | `FUN_080a1308(); FUN_08012d04(auStack_6c, _DAT_080a14f4);` (`FUN_08012d04` is strcpy) `uStack_64 = _DAT_080a14f8; uStack_60 = (undefined2)_DAT_080a14fc; uStack_5e = 0; uStack_5d = 0; uStack_5c &= 0xffffff00; uStack_5c &= _DAT_080a1500 & 0xe0ffffff;` zero-loops over the `+0x14` (12 B), `+0x20` (32 B), `+0x40` (32 B) arrays and tail bytes; then `FUN_080a13f0(auStack_6c);`. Stack offsets map 1:1 onto file offsets (§5). |
| `0x080a1f28` / `0x080a1f84` / `0x080a1fb4` | Validate / write / create B (100 B) | Validator: read 100, `*(short *)(param_1 + 0x60) == FUN_080a1344(param_1, 0x60)`. Writer stores at `+0x60`, writes 100 to `*_DAT_080a1fac + _DAT_080a1fb0`. Creator: zero-fill 100 only (no fixed fields). |
| `0x080a1e50` / `0x080a1ea8` / `0x080a1508` | Validate / write / create C (36 B) | Validator: read `0x24`, `*(short *)(param_1 + 0x22) == FUN_080a1344(param_1, 0x24)`. Writer stores at `+0x22`, writes `0x24` to `*_DAT_080a1ecc + _DAT_080a1ed0`. Creator: zero-fill 36 only. See §4 anomaly. |
| `0x080a23fc` / `0x080a2454` / `0x080a23d0` | Validate / write / create D (20 B) | Validator: read `0x14`, `*(short *)(param_1 + 0x10) == FUN_080a1344(param_1, 0x10)`. Writer stores at `+0x10`, writes `0x14`. Creator: zero-fill 20 only. |
| `0x080a2520` / `0x080a2578` / `0x080a24f4` | Validate / write / create E (20 B) | Identical shape to D, different unresolved SRAM base+offset constants. |
| `0x080a1558` `FUN_080a1558(buf, idx)` | Read one of 7 sub-records (16 B) | `func_0x080c11a4(*_DAT_080a1598 + param_2 * 0x10 + 100, param_1, 0x10, *_DAT_080a1594); if (*(ushort *)(param_1 + 4) == _DAT_080a159c && param_2 < 7) dispatch via (**(code **)(param_2 * 4 + iRam080a15a0))();` i.e. records at `base + 100 + idx*16`, `idx < 7`, gated by a `u16` ID at record `+4`, then a per-index handler from a 7-entry table. Base unresolved; placement in `.sav` UNKNOWN (if base is the SRAM base, records would occupy file `0x64–0xD3`, which is `0xFF` in both samples and would fail the ID check — consistent with the fallback path taken by its callers, but not proof). |
| `0x080a2f34` `FUN_080a2f34(buf)` | Field reader for A `+0x14` array | Counts non-zero bytes: `for (i = 0; i < 0xc; i++) if (*(char *)(param_1 + 0x14 + i) != '\0') count++;` |

### 3.3 Caller chains (every traced caller, and how each mutates the in-RAM struct)

RAM-mirror note applying to every chain below: the "in-RAM save struct" in all traced
code is a **caller-owned stack buffer** (`auStack_*`), not a fixed `0x02xxxxxx`/
`0x03xxxxxx` structure. Creators/writers mutate that buffer, then `FUN_080a12a0` flushes
it to SRAM. No traced function writes a persistent EWRAM/IWRAM mirror of a save block;
any such mirror would be reached only through unresolved `_DAT_` values. `ram_addr` is
therefore `null` in `save-format.json` for all fields, with the stack buffer named in the
evidence instead.

**Chain 1 — boot validation / auto-repair (`FUN_08000a20`, no traced caller; entry point).**
```c
cVar1 = func_0x080a1370(0, …); if (cVar1 == '\0') func_0x080a142c();  // A: validate, else create header
cVar1 = func_0x080a1e50(0);    if (cVar1 == '\0') func_0x080a1508();  // C: validate, else zero-create
cVar1 = func_0x080a1f28(0);    if (cVar1 == '\0') func_0x080a1fb4();  // B: validate, else zero-create
cVar1 = func_0x080a23fc(0);    if (cVar1 == '\0') func_0x080a23d0();  // D: validate, else zero-create
cVar1 = func_0x080a2520(0);    if (cVar1 == '\0') func_0x080a24f4();  // E: validate, else zero-create
```
Each validator first gates on `FUN_080a1290()` (SRAM-present flag from `FUN_080a121c`).
Mutation of the in-RAM struct: none on success (validators only read into a scratch
buffer); on failure the paired creator builds a fresh default buffer (header template
for A, all-zero for B/C/D/E) and the writer stamps its checksum at `+0x60`/`+0x60`/
`+0x22`/`+0x10`/`+0x10` respectively before flushing. This chain, executed at boot,
fully explains the observed `.sav` initialisation: an `AGB-FE7` header at `0x0` and
zeroed blocks elsewhere, on an otherwise `0xFF` image. It also explains the `PACKET.md`
probe result at `0x7103` (block rewritten after mutation, save not blanked).

**Chain 2 — header display / status (`FUN_080a0fe8` → `FUN_080a1370`, `FUN_080a1558`, `FUN_080a2f50`).**
`FUN_080a0fe8` (no traced caller; text-output heavy via `FUN_08004f38`, a debug/status
print routine) validates A into `auStack_84`; on success it formats the `u32 @ +8` with
`FUN_080a0f9c` (renders a value as hex-digit pairs separated by `/`), then loops
`iVar5 = 0..6` calling `FUN_080a1558(auStack_20, iVar5)` (the seven 16-byte records) and
prints a fallback string when a record fails its ID check, then prints
`FUN_080a2f50()`'s result and four 1-digit values from untraced helpers
(`func_0x080a18e0/18e4/191c/19e8`, not in the decompiled set). It mutates no save struct —
read-only chain. Confidence: CONFIRMED_STATIC for structure; the exact on-screen meaning
of each printed value is UNKNOWN (string contents live in unresolved `_DAT_`s).

**Chain 3 — counted-array reader (`FUN_080a2f50` → `FUN_080a1370` → `FUN_080a2f34`; caller `FUN_08012438`).**
`FUN_080a2f50` validates A into `auStack_68` and returns `FUN_080a2f34(auStack_68)`, the
count (0–12) of non-zero bytes in A's `+0x14..+0x1F` array, or 0 if A is invalid.
`FUN_08012438` combines that count with `FUN_080123e8()`'s result (Chain 5) into a 0–10
rank/grade value (`iVar1 < 2` split, then thresholds 4/10/0x13/0x1b on `iVar2`).
Read-only; mutates nothing. This is the only traced *semantic* reader of a header field
beyond validation, and it pins `+0x14` as a 12-entry byte array whose entries are
counted as booleans.

**Chain 4 — bit-set writer, the mutated block (`FUN_08003804` → `FUN_0800375c` → `FUN_080036f0` → `FUN_08003e04` → `FUN_080a24b8` → `FUN_080a2454` → `FUN_080a12a0`).**
`FUN_08003804(p1,p2,p3)` forwards to `FUN_0800375c`, which (guard conditions on
unresolved RAM state) calls `FUN_080036f0(param_1, param_3)`. `FUN_080036f0` sets bytes
`+6 = 1, +7 = 0` and a `short @ +4` on an unrelated RAM object (`_DAT_08003750`), then
calls `func_0x08003e04(param_1, param_2)`. `FUN_08003e04`:
```c
if ((int)param_1 < 0x80) { func_0x08003e88(param_1); func_0x080a24b8(0, param_1); }
```
(`FUN_08003e88` is a sound/effect side path: values `0x5a, 0x5c, 0x5f` select
`FUN_08003e6c(8)`, others `FUN_08003e5c()` → `FUN_08003e6c(7)`.) Then the save mutation:
```c
// FUN_080a24b8(buf, idx): if buf==NULL, validate D into a stack buffer first;
*(uint *)(param_1 + ((int)param_2 >> 5) * 4) |= 1 << (param_2 & 0x1f);
FUN_080a2454(param_1);   // restamp checksum @ +0x10, write 20 B to SRAM
```
So this chain sets bit `param_1` (must be `< 0x80`, i.e. one of 128 bits in the 16-byte
payload) in block D's bit array and immediately rewrites the whole 20-byte block with a
fresh checksum. **This is the writer that produced the observed sample diff**: between
cap-00 and cap-01 exactly one bit flips — word 2 (`+8`), bit 26 → global bit
`2*32 + 26 = 90 = 0x5A` (note `0x5a` is also one of `FUN_08003e88`'s special cases) —
byte `0x70F8+0x0B = 0x7103` goes `0x00→0x04` (the byte holding bit 90, value `1 << 2`),
and the checksum byte at `0x70F8+0x11 = 0x7109` goes `0x00→0x08` because the stored
`u16 @ +0x10` becomes `0x0800` (§4). Callgraph corroboration: `callgraph.json` lists
`FUN_080a24b8` callees `0x080a23fc, 0x080a2454`; the `FUN_08003e04 → FUN_080a24b8` edge is
visible in C text but the callgraph lists no callers for `0x08003e04` (its caller
`0x080036f0` is recorded with empty callees) — a recorded example of callgraph
incompleteness, resolved in favour of the C text.

**Chain 5 — sub-record dispatch (`FUN_080123e8` → `FUN_080a34ac`/`FUN_080a3dd0` → `FUN_080a1558`).**
`FUN_080a34ac(idx)` and the near-identical `FUN_080a3dd0(idx)` (no traced caller for the
latter) gate on `FUN_080a1290()` and return `FUN_080a1558(0, idx)`. `FUN_080123e8` loops
`iVar3 = 0..2`, and for each valid record calls untraced `func_0x080a34d0(iVar3,
auStack_5c)`, reads `*(byte *)(func_0x08032c2c(cStack_4e) + 0x52)`, and tracks the
maximum — i.e. it scans three sub-records and returns an index associated with the
largest byte at record-derived offset `+0x52`. Read-only. Which physical records these
are (the `+100 + idx*16` formula, `idx < 7` in `FUN_080a1558` vs `idx < 3` here) is
UNKNOWN; in both samples the candidate bytes are `0xFF`, so this chain takes its
"invalid" path.

**Chain 6 — ambiguous loader (`FUN_080a01f0`, no traced caller).**
Reads 100 bytes with `func_0x080c11a4(*_DAT_080a032c, _DAT_080a0324, 100, *_DAT_080a0328)`
into a buffer at unresolved `_DAT_080a0324`, stores that address to `*_DAT_080a0330`,
then branches on five distinct values of `*(int *)(buf + 8)`; each branch re-reads
`0x8000` bytes from the same source into the same buffer, calls `FUN_080a1308()` (erase)
and `FUN_080a121c()` (SRAM probe), then calls three or four helpers in the
`0x0809fxxx/0x080a0xxx` range that are **absent from the traced decompilation**. Because
(a) the same `+8` field is the header block's validated ID field, (b) it erases and
re-probes SRAM, and (c) its callees are untraced, this function is recorded as a
save-adjacent loader/transfer routine of UNKNOWN purpose. It is *not* counted as a save
writer: no traced path from it reaches a block writer except via erase+probe. Its five
`+8` constants cannot be read (unresolved `_DAT_`s), and the `0x8000`-byte read cannot
be a `.sav`-internal copy at face value without knowing the destination — both are open
questions (§6).

**Writers summary.** In the entire traced set, the only functions that ever flush save
blocks to SRAM are the five writers in §3.2, reached from: the boot chain (creators
only, when validation fails), Chain 4 (`FUN_080a2454` via `FUN_080a24b8`, the one
traced *in-game* save mutation), and `FUN_080a01f0`'s erase call (span unknown). No
traced code writes blocks B, C, or E after creation, and no traced code writes block A
after creation except re-creation. Either later updates live in untraced functions, or
these blocks are write-once configuration in this beta build — stated as an open
question, not a conclusion.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic

| Offset | Bytes (hex) | ASCII | In code | In `.sav` |
|---|---|---|---|---|
| `0x0000` | `41 47 42 2d 46 45 37 00` | `AGB-FE7\0` | `FUN_080a142c` strcpy's a ROM string (`_DAT_080a14f4`, contents unresolved) into buffer `+0`; `FUN_080a1370` string-compares buffer `+0` against `_DAT_080a13d8` via `FUN_08012cdc`. The literal string is never spelled out in decompiled C — it is identified by matching the creator/validator structure to the bytes at `0x0`. | Both samples, at `0x0` only (Python search for `AGB-FE7` over all 32,768 B: single hit at `0x0`). |

Two further fixed header values are compared in code and observed in the samples, but
their ROM constants are unresolved, so the *values* come from the `.sav` bytes:
`u32 @ +8 == 0x00030115` and `u16 @ +0xC == 0x200A` in both samples. No other magic
signature exists in either sample (no SDK tag, per `PACKET.md`; full-file ASCII scan
finds only `AGB-FE7`).

### Checksum algorithm (exact)

Decompiled proof — `FUN_080a1344` at `0x080a1344`, complete body:

```c
void FUN_080a1344(ushort *param_1, int param_2)
{
  short sVar1;
  ushort uVar2;
  sVar1 = 0;
  uVar2 = 0;
  param_2 = param_2 / 2;
  if (0 < param_2) {
    do {
      sVar1 = sVar1 + *param_1;
      uVar2 = uVar2 ^ *param_1;
      param_1 = param_1 + 1;
      param_2 = param_2 + -1;
    } while (param_2 != 0);
  }
  (*UNRECOVERED_JUMPTABLE)(sVar1 + uVar2);   /* return (sum16 + xor16) */
}
```

Formula: for `u16_le` words `w[0..n-1]` over the covered byte range,
`sum = Σ w[i] mod 2^16`, `x = w[0] ^ w[1] ^ … ^ w[n-1]`,
**stored checksum = `(sum + x) mod 2^16`**, stored as `u16_le`. No seed, no complement,
no byte swap; endianness is the GBA's native little-endian `u16` load. (`sVar1` is a
signed `short`, but addition mod 2^16 is identical; the validator compares as
`*(short *)(buf + stored_off)`, the writer stores as `undefined2` — same 16 bits.)
Schema name: `custom` (a sum16+xor16 composite, not a plain `sum16_le`/`xor16_le`/CRC).

Per-block covered ranges and stored offsets (from the validator/writer pairs in §3.2):

| Block | Covered range (relative) | Stored at | Size written |
|---|---|---|---|
| A header | `[+0x00, +0x50)` (80 B, 40 words) | `+0x60` | 100 B — bytes `+0x50..+0x5F` and tail `+0x62..+0x63` are **outside** the checksum |
| B data100 | `[+0x00, +0x60)` (96 B, 48 words) | `+0x60` | 100 B — tail `+0x62..+0x63` outside |
| C data36 | `[+0x00, +0x24)` as decompiled — **includes** the stored word at `+0x22` (†) | `+0x22` | 36 B |
| D/E bits20 | `[+0x00, +0x10)` (16 B, 8 words) | `+0x10` | 20 B — tail `+0x12..+0x13` outside |

† 36-byte anomaly. `FUN_080a1ea8` computes `FUN_080a1344(param_1, 0x24)`, stores the
result at `+0x22`, and `FUN_080a1e50` recomputes over `0x24` and compares at `+0x22`.
Taken literally, the writer sums the *previous* checksum word and the validator sums the
*new* one, which cannot validate for a general non-zero payload. The all-zero sample
block satisfies every interpretation (0 = 0), so the samples cannot discriminate.
Possibilities, in order of plausibility: (1) Ghidra mis-recovered the constant and the
true length is `0x22` (covering `[+0, +0x22)`, exactly like D/E's `0x10`); (2) the
constant is real and this block's validation is effectively broken/vestigial in this
beta (its creator only ever writes zeros in traced code, where it passes trivially);
(3) the stored offset is `+0x22` relative to a buffer that is offset by 2 at the call
sites (no call site shows such an adjustment). This is flagged `HYPOTHESIS` in the JSON
and is a prime fuzzing target (§6). It does **not** affect the verified blocks: A and
the `0x70F8` bits20 block use lengths (`0x50`, `0x10`) that exclude their stored words
and verify non-trivially.

### Python verification against the actual `.sav` files

Script (run in the workspace; logic reproduced verbatim in §6's repair recipe):

```python
import struct
def cks(data):                      # FUN_080a1344
    s = x = 0
    for i in range(0, len(data), 2):
        w = struct.unpack_from('<H', data, i)[0]
        s = (s + w) & 0xffff; x ^= w
    return (s + x) & 0xffff
```

Observed output (abridged from the actual run; both files, all candidate blocks):

```
cap-00-future-0.sav  A @0x0000 len 0x50: computed=0xa990 stored@0x60=0xa990 match=True   (sum=0xbb22 xor=0xee6e)
cap-01-future-1.sav  A @0x0000 len 0x50: computed=0xa990 stored@0x60=0xa990 match=True
cap-00-future-0.sav  bits20 @0x70F8 len 0x10: computed=0x0000 stored@0x10=0x0000 match=True
cap-01-future-1.sav  bits20 @0x70F8 len 0x10: computed=0x0800 stored@0x10=0x0800 match=True   <-- non-trivial: payload word 0x0400 -> 0x0400+0x0400
cap-01-future-1.sav  bits20 @0x710C len 0x10: computed=0x0000 stored@0x10=0x0000 match=True
cap-*/future-*.sav   data100 cand @0x7038 len 0x60: computed=0x0000 stored=0x0000 match=True (trivial, all-zero)
cap-*/future-*.sav   data36 cand @0x709C len 0x20/0x22/0x24: computed=0x0000 stored=0x0000 match=True (trivial, all-zero)
Negative control: flipping byte 0x10 in cap-00's header gives computed=0xa992 != stored 0xa990 (checksum detects it).
Negative control: reverting cap-01 byte 0x7103 to 0x00 gives computed=0x0000 != stored 0x0800 (checksum detects it).
```

Discriminating-power note for block A: bytes `+0x14..+0x5F` are all zero in both samples,
so any covered length from `0x14` to `0x60` yields the same `0xa990`; the samples prove
the *algorithm and stored value*, while the exact covered length `0x50` rests on the
decompiled constant in `FUN_080a1370`/`FUN_080a13f0` (`CONFIRMED_STATIC` for the length,
`CONFIRMED_VERIFIED` for algorithm + stored offset + value). For the `0x70F8` block the
covered length `0x10` is additionally pinned by the sample pair: only `[+0,+0x10)`
contains the mutated byte `0x7103`, and its checksum byte at `+0x11` moved in exactly
the amount the formula predicts. The probe in `PACKET.md` (`integrity_check_confirmed:
true` at `0x7103`) independently agrees that this byte is integrity-protected.

Also verified: both files are 32,768 B; `AGB-FE7` occurs only at `0x0`; the inter-sample
diff is exactly `{0x7103, 0x7109}`; set-bit decode of the `0x70F8` block in cap-01 is
`u32[2] = 0x04000000` → bit 90, all other payload words zero; header block is
byte-identical between samples. No checksum, magic, or counter anywhere else in the
image changes between samples.

## 5. Complete Field Map Table

Confidence key: `CONFIRMED_VERIFIED` = code + non-trivial `.sav` evidence;
`CONFIRMED_STATIC` = unambiguous code, `.sav` bytes trivial/absent; `HYPOTHESIS` =
inferred layout/semantics; `UNKNOWN` = cannot be determined from the workspace.
"RAM Mirror Addr" is `—` throughout: every traced buffer is a stack buffer and every
`_DAT_` pointer value is unresolved, so no `0x02xxxxxx`/`0x03xxxxxx` mirror can be
honestly named (see §3.3). Writers/Readers use the addresses from §3.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` (A+0x00) | 8 | ascii, NUL-terminated | — (stack `auStack_6c`/`auStack_70`) | `0x080a142c` (strcpy `_DAT_080a14f4`), flushed by `0x080a13f0`→`0x080a12a0` | `0x080a1370` via `0x08012cdc` strcmp; then `0x080a0fe8`, `0x080a2f50` | `41 47 42 2d 46 45 37 00` = `AGB-FE7\0`, both files | CONFIRMED_VERIFIED | Creator writes fixed string once at creation; never updated by traced code; validator rejects block (→ recreate) on mismatch |
| `0x0008` (A+0x08) | 4 | u32_le | — | `0x080a142c`: `uStack_64 = _DAT_080a14f8` | `0x080a1370` (`*(int*)(+8)==_DAT_080a13dc`); `0x080a0fe8` formats it with `0x080a0f9c`; `0x080a01f0` branches on it (5 values, untraced callees) | `0x00030115`, both files, never changes | CONFIRMED_VERIFIED (field/compare); HYPOTHESIS (meaning: fixed ID/version, not a counter — constant across samples and compared to a ROM constant) | Set once from a ROM constant at creation; used as block identity/version gate |
| `0x000C` (A+0x0C) | 2 | u16_le | — | `0x080a142c`: `uStack_60 = (undefined2)_DAT_080a14fc` | `0x080a1370` (`*(ushort*)(+0xC)==_DAT_080a13e0`) | `0x200A`, both files | CONFIRMED_VERIFIED (field/compare); UNKNOWN (meaning) | Set once from a ROM constant at creation; identity gate like `+0x08` |
| `0x000E` (A+0x0E) | 2 | bytes (2×u8) | — | `0x080a142c`: `uStack_5e=0; uStack_5d=0` | none traced (covered by checksum range `[0,0x50)`) | `00 00`, both files | CONFIRMED_STATIC | Zeroed at creation; semantics unknown (padding or two flag bytes) |
| `0x0010` (A+0x10) | 4 | u32_le / bitflags | — | `0x080a142c`: `uStack_5c &= 0xffffff00; uStack_5c &= _DAT_080a1500 & 0xe0ffffff;` | none traced (in checksum range) | `0xE0000000`, both files | CONFIRMED_STATIC (masked construction matches observed top byte `0xE0`); UNKNOWN (bit meanings) | Built by masking at creation — the `0xe0ffffff` mask proves only the top byte's low 3 bits may be set; no traced updater |
| `0x0014` (A+0x14) | 12 | bytes (12×u8 array) | — | `0x080a142c` zero-loop over 12 B; **no traced non-zero writer** | `0x080a2f34` counts non-zero entries (via `0x080a2f50` ← `0x08012438`); in checksum range | all `0x00` (12 B), both files → count 0 | CONFIRMED_STATIC (size/counting reader); UNKNOWN (entry semantics) | Zeroed at creation; counted as boolean-per-byte by the rank computation in Chain 3; what sets an entry is untraced |
| `0x0020` (A+0x20) | 32 | bytes | — | `0x080a142c` zero-loop over 32 B | none traced (in checksum range `[0,0x50)`) | all `0x00`, both files | CONFIRMED_STATIC | Zeroed at creation; no traced reader/writer beyond that |
| `0x0040` (A+0x40) | 16 | bytes | — | `0x080a142c` zero-loop (first half of its 32 B `+0x40` loop) | none traced; bytes `+0x40..+0x4F` in checksum range, `+0x50..` not (next row) | all `0x00`, both files | CONFIRMED_STATIC | Zeroed at creation |
| `0x0050` (A+0x50) | 16 | bytes | — | `0x080a142c` zero-loop (second half of `+0x40` loop) | none traced; **outside** checksum range (`0x50` length) but inside the 100 B write | all `0x00`, both files | CONFIRMED_STATIC | Zeroed at creation; deliberately(?) unchecksummed tail of the payload — mutating it should NOT trigger recreation (fuzz target, §6) |
| `0x0060` (A+0x60) | 2 | u16_le checksum | — | `0x080a13f0`: `*(u16*)(+0x60)=FUN_080a1344(buf,0x50)` on every write | `0x080a1370` compares `*(short*)(+0x60)` | `0xA990`, both files; computed `0xA990` — match | CONFIRMED_VERIFIED | Recomputed and stored by the writer before every flush; see §4 |
| `0x0062` (A+0x62) | 2 | bytes | — | `0x080a142c`: `uStack_9=0; uStack_a=0` (tail bytes after checksum) | none traced; outside checksum range | `00 00`, both files | CONFIRMED_STATIC | Zeroed at creation; unchecksummed tail padding (fuzz target) |
| `0x0064` | 28,628 | bytes (erased) | — | `0x080a1308` erase *may* span part of this range (base/count UNKNOWN); candidate site of `0x080a1558` records at `+100+idx*16` (base UNKNOWN) | `0x080a1558` would read 16 B records at file `0x64+idx*16` **iff** its base is the SRAM base (HYPOTHESIS); ID check `u16@+4` fails on `0xFFFF` | all `0xFF`, both files | UNKNOWN | Never written in these samples; if records live here they are absent/invalid in this cohort |
| `0x7038` (B+0x00) | 96 | bytes (payload of 100 B block B) | — (stack `auStack_6c` in `0x080a1fb4`) | `0x080a1fb4` zero-fill → `0x080a1f84` (checksum+write); no traced post-creation writer | `0x080a1f28` (checksum over `[0,0x60)` stored at `+0x60`) | all `0x00` (with next rows, the 136 B span) | HYPOTHESIS (file offset/order vs C); CONFIRMED_STATIC (block shape) | Created zeroed at boot if invalid; no traced updater |
| `0x7098` (B+0x60) | 2 | u16_le checksum | — | `0x080a1f84`: `*(u16*)(+0x60)=FUN_080a1344(buf,0x60)` | `0x080a1f28` | `0x0000`; computed `0x0000` — match (trivial) | CONFIRMED_STATIC | As block A checksum |
| `0x709A` (B+0x62) | 2 | bytes (tail) | — | part of 100 B write by `0x080a1f84` | none; outside checksum | `00 00` | HYPOTHESIS (goes with B offset) | Unchecksummed tail |
| `0x709C` (C+0x00) | 34 | bytes (payload of 36 B block C) | — (stack `auStack_2c` in `0x080a1508`) | `0x080a1508` zero-fill → `0x080a1ea8`; no traced post-creation writer | `0x080a1e50` | all `0x00` | HYPOTHESIS (file offset/order vs B); CONFIRMED_STATIC (block shape) | Created zeroed at boot if invalid |
| `0x70BE` (C+0x22) | 2 | u16_le checksum | — | `0x080a1ea8`: `*(u16*)(+0x22)=FUN_080a1344(buf,0x24)`† | `0x080a1e50` compares at `+0x22` | `0x0000`; computed `0x0000` over `0x20/0x22/0x24` — match (trivial) | CONFIRMED_STATIC; HYPOTHESIS († length anomaly, §4) | Stored by writer before flush; true covered length unresolved |
| `0x70C0` | 56 | bytes (erased gap) | — | — | — | all `0xFF`, both files | UNKNOWN | Gap between the 136 B and 40 B spans; no traced block maps here |
| `0x70F8` (D/E+0x00) | 16 | bitflags (4×u32_le = 128 bits) | — (stack buffer in `0x080a24b8` when called with NULL) | `0x080a24b8`: '*(u32*)(buf+(idx>>5)*4) | = 1<<(idx&0x1F)` → `0x080a2454` or `0x080a2578' (which 20 B writer owns this offset: UNKNOWN) | owning validator (`0x080a23fc` or `0x080a2520`); bits read by untraced consumers of the bit array | cap-00: all zero. cap-01: `u32[2]=0x04000000` → **bit 90 set**, i.e. byte `+0x0B = 0x04` | CONFIRMED_VERIFIED (bitfield + writer mechanism, via the sample diff); HYPOTHESIS (D-vs-E identity) · Set-one-bit-then-rewrite-whole-block: `FUN_08003e04` (idx<0x80) → `FUN_080a24b8` sets the bit in RAM, writer restamps checksum and flushes 20 B. Chain 4, §3.3 |
| `0x7108` (D/E+0x10) | 2 | u16_le checksum | — | owning writer (`0x080a2454`/`0x080a2578`): `*(u16*)(+0x10)=FUN_080a1344(buf,0x10)` | owning validator | cap-00 `0x0000`; cap-01 `0x0800`; computed matches both | CONFIRMED_VERIFIED | See §4; the cap-01 move `0x0000→0x0800` is exactly `(0x0400 sum + 0x0400 xor)` for the single set word |
| `0x710A` (D/E+0x12) | 2 | bytes (tail) | — | part of 20 B write | none; outside checksum | `00 00`, both files | CONFIRMED_STATIC | Unchecksummed tail |
| `0x710C` (E/D+0x00) | 16 | bitflags (128 bits) | — | the other of `0x080a2454`/`0x080a2578` (+ creator `0x080a23d0`/`0x080a24f4`) | the other validator | all `0x00`, both files; no bits set | HYPOTHESIS (offset/D-vs-E); CONFIRMED_STATIC (shape) | Same set-bit mechanism available via `FUN_080a24b8` only for the `0x080a23fc`-family block in traced code; second block has no traced bit-setter |
| `0x711C` (E/D+0x10) | 2 | u16_le checksum | — | owning writer as above | owning validator | `0x0000`; computed `0x0000` — match (trivial) | CONFIRMED_STATIC | As above |
| `0x711E` (E/D+0x12) | 2 | bytes (tail) | — | part of 20 B write | none | `00 00` | CONFIRMED_STATIC | Unchecksummed tail |
| `0x7120` | 3,808 | bytes (erased) | — | — | — | all `0xFF`, both files | UNKNOWN | Never written in these samples |

Sub-record map for `FUN_080a1558` (cannot be placed in the file; recorded separately):
record size 16 B at `base + 100 + idx*16`, `idx = 0..6`; `+0x00` u32 (formatted by
`FUN_080a0f9c` in `FUN_080a0fe8`, and record bytes `auStack_5c`/`cStack_4e` feed
`FUN_080123e8`'s max-scan over a derived `+0x52` byte via untraced `func_0x080a34d0`);
`+0x04` u16 ID compared to `_DAT_080a159c`; `+0x06..+0x0F` UNKNOWN. All confidence
UNKNOWN except the code shape (CONFIRMED_STATIC).

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states exist in this workspace (`states/` is empty, per `PACKET.md`),
so every prediction below is stated for the next capture run: apply the byte edit to a
copy of the `.sav`, boot the ROM with that image, and observe (a) the `.sav` bytes after
boot, (b) the boot/status behaviour attributable to Chains 1–5, (c) where a debugger is
available, the stack buffers of the named validators. Checksum repair, where required,
always means: recompute `FUN_080a1344` over the block's covered range (after the edit,
with the stored word at its pre-repair value excluded for A/B/D/E — for block C see
target 6) and store the result `u16_le` at the block's stored offset, using:

```python
import struct
def repair(buf, covered_len, stored_off):
    s = x = 0
    for i in range(0, covered_len, 2):
        w = struct.unpack_from('<H', buf, i)[0]
        s = (s + w) & 0xffff; x ^= w
    struct.pack_into('<H', buf, stored_off, (s + x) & 0xffff)
# A: repair(buf,0x50,0x60)  B: repair(buf,0x60,0x60)  D/E: repair(buf,0x10,0x10)
```

| # | Offset (size) | Mutation | Checksum repair? | Predicted observable effect |
|---|---|---|---|---|
| 1 | `0x7103` (1 B) — the probed byte | `0x04→0x00` in cap-01, no repair | No (deliberately broken) | Boot validator for this block (`FUN_080a23fc`/`2520`) computes `0x0000 ≠ 0x0800` → Chain 1 recreates the block: after boot the whole 20 B at `0x70F8` is `0x00` and bit 90's gameplay effect (Chain 4's unlock/flag) is gone. Directly reproduces `PACKET.md`'s probe (`save_rewritten_after_mutation`). If instead the block survives, the `0x70F8` assignment is wrong. |
| 2 | `0x7103` (1 B) + `0x7108` (2 B) | Clear bit 90 **with** repair (`repair(block,0x10,0x10)` → stored `0x0000`) | Yes | Block validates; no rewrite occurs (post-boot `.sav` byte-identical to the edited input). The flag-90 effect is absent while all other state persists — isolates bit 90's semantics from the checksum machinery. |
| 3 | `0x70F8` (16 B) | Set a different single bit, e.g. bit 0 (byte '0x70F8 | = 0x01'), with repair | Yes · Block validates and persists. Comparing which UI/gameplay flag changed vs bit 90 maps the bit array's indexing (`idx = word*32 + bit`, per `FUN_080a24b8`). Bits `0x5a/0x5c/0x5f` are predicted special (Chain 4's `FUN_08003e88` side path) — test bit 91/92 as controls. |
| 4 | `0x0000` (8 B) | Corrupt one magic byte (`A→B` at `0x0000`), no repair needed (magic precedes checksum) | No | `FUN_080a1370` strcmp fails → `FUN_080a142c` recreates the header: after boot, `0x0000..0x0063` equals the current sample's header again (template values `0x00030115/0x200A/0xE0000000`, checksum `0xA990`), **and** `FUN_080a1308`'s erase runs first — watch whether any `0xFF`-erased span grows (measures the erase range, currently UNKNOWN). Other blocks untouched. |
| 5 | `0x0014` (12 B) | Set `0x0014 = 0x01` (first counted-array entry), with A repair | Yes | Header validates and persists; `FUN_080a2f50` now returns ≥1, so `FUN_08012438`'s rank moves from the `iVar1==0` branch to the `iVar1==1` branch (rank +5 band for the same `FUN_080123e8` value). Observable as a rank/grade change wherever Chain 3's result is displayed; setting all 12 entries predicts rank 10 (`iVar1 ≥ 2` branch). |
| 6 | `0x709C` block (36 B) — resolves the §4 anomaly | Set byte `0x709C = 0x01`, then repair **as if** length were `0x22` (store `FUN_080a1344(buf,0x22)` at `+0x22`). Boot. Then repeat on a fresh copy repairing with length `0x24` semantics (solve/store so validator's `0x24` computation matches, if achievable) | Yes (two variants) | If the `0x22`-repaired copy validates (block persists unchanged after boot) and the `0x24` copy is recreated to zeros, the decompiled `0x24` constant is a recovery artefact and the true cover is `0x22`. If the reverse, the anomaly is a real (if odd) algorithm. If both are recreated, this block is not at `0x709C` (B/C order swap) — repeat at `0x7038` with the 36 B shape. |
| 7 | `0x7038` vs `0x709C` order (B/C) | Corrupt one byte in the first 36 B of the span (e.g. `0x7038 = 0x01`) without repair; boot; note **which size** of block is rewritten (20/36/100 B of zeros) and at which offset. Repeat corrupting at `0x709C` | No | The recreated block's offset+size identify whether the span is [100 B at `0x7038` + 36 B at `0x709C`] or [36 B + 100 B]. Because recreation writes zeros over zeros, observe via a debugger watchpoint on `FUN_080a12a0` args (`param_2` SRAM address, `param_3` length) or by first planting non-zero payloads with repair (targets 3/6 method) so recreation visibly clears them. |
| 8 | `0x0050` (16 B) and `0x0062` (2 B) — unchecksummed A tail | Fill `0x0050..0x005F` with `0xAA`, no repair | No | Prediction from §3.2: header still validates (covered range is `[0,0x50)`), bytes persist after boot, no gameplay change — **unless** an untraced reader consumes them. Persistence + a visible change would reveal an untraced semantic field; recreation of A would falsify the `0x50` covered length in favour of `0x60` (the one alternative the zero payload could not exclude, §4). |
| 9 | `0x710A` (2 B) / `0x711E` (2 B) — unchecksummed bits20 tails | Set `0x710A = 0xFF 0xFF`, no repair | No | Block validates (tail outside `[0,0x10)`), persists. Any behaviour change implicates an untraced reader of the tail; none is expected. Control for target 8. |
| 10 | `0x0064 + idx*16 + 4` (2 B), idx 0..6 — hunt for `FUN_080a1558` records | For each idx, write a candidate record: zeros except a guessed ID at `+4`; no valid ID is known, so instead use a debugger watchpoint on `func_0x080c11a4` calls from `FUN_080a1558` during a boot that reaches Chain 2/5, and log its first argument | n/a (discovery, not a mutation) | The logged SRAM address directly gives the record base (`addr − 100 − idx*16`), settling whether records live at file `0x64`, inside another block, or outside the `.sav` image entirely. Without a debugger: brute-forcing the `u16` ID at `+4` (65,536 × 7 boots) is possible but not recommended as a first step. |
| 11 | Whole-image counterfactual | Boot with an all-`0xFF` 32,768 B image | n/a | Chain 1 prediction: SRAM probe (`FUN_080a121c`) succeeds (media is writable), all five validators fail, all five creators run — the result should be byte-identical to the observed layout (header template at `0x0`, zero blocks, `0xFF` elsewhere, checksum `0xA990` at `0x60`). Any extra non-`0xFF`/non-zero region reveals a block the traced set missed; a blank/unwritten image would falsify the boot chain. |
| 12 | `0x0008` (4 B) — A's identity field | Change `0x00030115 → 0x00030116` **with** A checksum repair | Yes | `FUN_080a1370` still rejects (the `+8` compare is independent of the checksum) → header recreated to the original template. Proves the `+8` field is an identity gate, not data; the recreated bytes also confirm the ROM template values without reading `_DAT_`s. Same method for `0x000C` (`u16`). |

General reload protocol for all targets: keep one pristine copy of each sample; apply
exactly one target per boot; dump the `.sav` immediately after boot and diff against
both the input image and the pristine sample — Chain 1 rewrites are the primary signal
(recreated blocks return to creator defaults, so a diff that *removes* a planted
non-zero payload localises the owning block and its true offset/length in a single
boot). Where a debugger is available, breakpoints at `FUN_08000a20` (which creator
fires), `FUN_080a12a0` (SRAM address + length arguments resolve every `_DAT_`-based
offset at runtime), and `FUN_080a1344` entry (buffer pointer + length) convert every
remaining `HYPOTHESIS`/`UNKNOWN` in §5 into observed fact.

---

*Deliverable B (`save-format.json`, schema `gbakit-save-research/1`) contains the same
findings in machine-readable form; confidence labels there use the same four values as
this report. Verification code and outputs quoted in §4 were run against the files in
`saves/` in this workspace.*
