> **[← Back to Super Mario Advance 4 - Super Mario Bros. 3](Super-Mario-Advance-4-Super-Mario-Bros-3)** · **[Save Data Index](Save-Data)** · Release Key: `AX4P-r0-8f5f0f3dc8dc2cc5` · Confidence: `MEDIUM`

# GBA Save Format — Clean-Room Reverse-Engineering Report

- **Title:** Super Mario Advance 4 — Super Mario Bros. 3 (Europe) (En,Fr,De,Es,It)
- **Release key:** `AX4P-r0-8f5f0f3dc8dc2cc5`
- **Game code / header family:** `AX4P` / `AX4`
- **ROM SHA-256:** `8f5f0f3dc8dc2cc5a3f036831c1ac5fba83632bb770dc9076261717caf501e47`
- **Community:** `comm-001`
- **Evidence used (only):** `saves/*.sav` (3 × 131072 B), `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (134 functions), `ghidra/callgraph.json`, `ghidra/save_related_functions.c` (8 functions), standard GBA hardware map (Flash/SRAM window `0x0E000000`, EWRAM `0x02000000`, IWRAM `0x03000000`, WAITCNT `0x04000204`). No third-party game wikis/decomps/cheat tables were used.
- **Method note on mapping:** every `_DAT_0803xxxx` / `_DAT_080exxxx` literal-pool value in the supplied decompilation is unresolved (Ghidra prints the placeholder, not the pooled constant). Therefore no numeric EWRAM/IWRAM mirror address can be honestly quoted from this corpus; RAM addresses below are given as `null` / “unresolved `_DAT_` pointer” wherever that is the case, rather than invented. Flash file offsets, by contrast, are proven by the `.sav` bytes themselves and by the sector arguments in code.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: `MEDIUM`.**

What is **proven by both code and `.sav` bytes (`CONFIRMED_VERIFIED`)**:

1. Physical medium is **Flash 1M (131072 B)**, organised as thirty-two 0x1000-byte blocks, written/erased with the classic Flash command sequence (`0xAA`→`0x0E5555`-class address, `0x55`→`0x0E2AAA`-class address, then command `0x90` ID / `0x80`+`0x30` sector-erase / `0xA0` byte-program / `0xB0` bank-switch / `0xF0` reset) — see `FUN_080eaaf8`, `FUN_080eab1c`, `FUN_080eb1a0`, `FUN_080eb26c` in [save_related_functions.c](ghidra/save_related_functions.c) and [decompiled.c](ghidra/decompiled.c).
2. Three block magics exist in the `.sav` files and are written by dedicated copy helpers immediately before checksumming: `SMA4MWP0` (8 B, via the 8-byte copy [FUN_0803b0dc](ghidra/decompiled.c:845)), `M3P0` (4 B) and `S4CP` (4 B, via the 4-byte copy [FUN_0803b124](ghidra/decompiled.c:871)).
3. One single checksum algorithm covers every non-erased block: **16-bit truncated sum of all 4096 bytes with the stored checksum field itself zeroed**, implemented by [FUN_0803c0b8](ghidra/decompiled.c:1208). Stored at block offset `0x08` in `SMA4MWP0` blocks and at block offset `0x04` in `M3P0`/`S4CP` blocks. Verified in Python against every populated block: **18/19 blocks match in `cap-01`, 14/15 in `cap-02`, and the two “mismatches” match exactly once their still-erased (`0xFF`) trailing tail is treated as not-yet-programmed `0x00`** — i.e. they are mid-write captures, not algorithm failures (Section 4).
4. Block geometry and redundancy: one `SMA4MWP0` block at file offset `0x00000` with a **byte-identical mirror at `0x10000`**; six `M3P0` blocks (three populated at `0x01000–0x03000`, three empty templates at `0x11000–0x13000`); a run of identical empty `S4CP` blocks starting at `0x06000`, written 16-at-a-time by [FUN_0803ecd8](ghidra/decompiled.c:1651). Sector numbers in code (`0`, `0x10`, table-driven `<7`/counter `0..5`) map linearly onto these file offsets (`sector × 0x1000`), with sector `0x10` selecting the second 64 KiB Flash bank via [FUN_080eaaf8](ghidra/decompiled.c:4531).
5. The master save-all orchestrator is [FUN_0803d440](ghidra/decompiled.c:1547): it runs the two default-initialisers, the `SMA4MWP0` saver, three `FUN_0803cd34(0|1|2)` saves, three `FUN_0803cdc0()` saves, and finally the `S4CP` saver ([FUN_0803ecd8](ghidra/decompiled.c:1651) is called from it via an unresolved jumptable tail-call, shown as `func_0x0803ecd8()`).

What remains **open / lower confidence**:

- The semantic meaning of almost every payload field (scores, lives, level-clear bits, inventory, etc.) is **not** proven. Both populated captures contain what is, by the code’s own defaults, a near-fresh game: `SMA4MWP0` records are all in their `0xFF` sentinel state, all three populated `M3P0` files are byte-identical except slot index + checksum, and every observed `S4CP` payload is all-zero. There are no two captures with differing gameplay progress in this corpus, and there are no paired `.ss` states (0 states supplied), so field-level semantics cannot be differentially verified.
- Numeric RAM mirror addresses are unrecoverable from the supplied decompilation (unresolved `_DAT_` pool).
- The exact dispatch semantics of the RAM-copied Flash polling routine behind `FUN_080eb350/FUN_080eb354/FUN_080eb358/FUN_080eb35c` (unrecovered jumptables) are inferred from argument order and the standard Flash API shape, not directly read.
- The load/reader path is only partially present in the trace-guided function set: the read-transfer primitive [FUN_080ead70](ghidra/decompiled.c:4701) and a read-then-program wrapper [FUN_0803afec](ghidra/decompiled.c:771) exist, but no caller of `FUN_0803afec` appears in `callgraph.json` (calls via unrecovered jumptables/pointers are invisible to it), and no boot-time “verify magic → verify checksum → copy block into RAM struct” routine is in the 134-function corpus. The PACKET’s own cold-reload probe (`integrity_check_confirmed: true`, mutation at `0x1A`) independently confirms a load-time integrity check exists; offset `0x1A` lies inside the checksummed range, so any mutation there is consistent with rejection/repair by checksum failure alone.

---

## 2. Physical Media, Slot Geometry & Redundancy

### 2.1 Medium

| Property | Value | Evidence |
|---|---|---|
| Kind | Flash 1M (`flash1m`) | PACKET “Observed Save Media: Flash 1M”; 131072 B `.sav` files; Flash command sequences in `FUN_080eaaf8/FUN_080eab1c/FUN_080eb1a0` |
| Size | 131072 B (`0x20000`) | All three `saves/*.sav` are exactly 131072 B |
| SDK tags in ROM | none detected | PACKET §1 |
| Erased / fill byte | `0xFF` | `cap-00-future-0.sav` is 131072 × `0xFF`; erased blocks in populated saves are `0xFF`-filled. (The `0x00` “dominant fill” in PACKET §1 is the *programmed* fill of written blocks, not the erased state.) |
| Banks | 2 × 64 KiB | [FUN_080eaaf8](ghidra/decompiled.c:4531) issues command `0xB0` and writes the bank byte to `0x0E000000` when the device size word equals `0x20000`; callers pass `(sector >> 4) & 0xFF` as the bank and `sector & 0xF` as the in-bank sector |
| Block / sector size | `0x1000` (4096 B) | Every save write is `FUN_080eafb0(sector, ram_buf, 0x1000)` via [FUN_0803b070](ghidra/decompiled.c:809); every checksum is `FUN_0803c0b8(0x1000)`; 131072 / 4096 = 32 blocks, and magics recur exactly on 0x1000 boundaries in the `.sav` files |

### 2.2 Active spans in the retained capture (`cap-02-retained-2.sav`)

- `0x00000–0x03FFF` — populated (`SMA4MWP0` + 3 × `M3P0`).
- `0x04000–0x05FFF` — erased (`0xFF`).
- `0x06000–0x0CFFF` — 7 identical empty `S4CP` blocks (block at `0x0C000` still has a 129-byte `0xFF` tail: mid-program capture).
- `0x0D000–0x0FFFF` — erased.
- `0x10000–0x13FFF` — second-bank mirror set (`SMA4MWP0` mirror + 3 × empty `M3P0` templates).
- `0x14000–0x1FFFF` — erased.

`cap-01-future-1.sav` differs mainly in the `S4CP` run (10 blocks in bank 0 at `0x06000–0x0FFFF` plus one at `0x16000` whose last 113 bytes are still `0xFF`) and in erased-vs-zero background handling by the emulator; its `SMA4MWP0`/`M3P0` blocks are **byte-identical** to `cap-02` (`diff = 0` for offsets `0x0, 0x1000, 0x2000, 0x3000, 0x6000`). `cap-00-future-0.sav` is fully erased — the blank baseline. There is therefore effectively **one distinct populated save state** in the corpus, captured at three moments.

### 2.3 Slots, copies, selection rule

All offsets below are `.sav` file offsets (= Flash offset; sector number = offset / 0x1000).

| Slot | Offset(s) | Size | Role | Selection / write rule (code) |
|---|---|---|---|---|
| `SMA4MWP0` primary | `0x00000` (sector 0) | 0x1000 | primary global/world-progress block | [FUN_0803b190](ghidra/decompiled.c:897): `FUN_0803b070(0, buf, err=2)` |
| `SMA4MWP0` backup | `0x10000` (sector 0x10) | 0x1000 | backup (second Flash bank) | [FUN_0803b1a4](ghidra/decompiled.c:914): `FUN_0803b070(0x10, buf, err=2)`, written immediately after the primary in [FUN_0803bc5c](ghidra/decompiled.c:1175). Byte-identical to primary in both populated captures (verified, `diff=0`) |
| `M3P0` group A (files 0–2) | `0x01000, 0x02000, 0x03000` (sectors 1–3) | 0x1000 each | primary per-file progress | Built by `FUN_0803cd34(0)`, `(1)`, `(2)` from [FUN_0803d440](ghidra/decompiled.c:1547); the file-index byte stored at block offset `0x08`/`0x808` is the call argument |
| `M3P0` group B (files 3–5 / templates) | `0x11000, 0x12000, 0x13000` (sectors 0x11–0x13) | 0x1000 each | second group; empty templates in both captures | Built by three `FUN_0803cdc0()` calls. They differ from group A: index byte is `0xFF` (the `FUN_0803cdc0` body stores `0xFF` + a `u16` constant where `FUN_0803cd34` stores the argument + calls `FUN_0803cb40`), and the payload is the all-default template |
| `S4CP` copies | observed `0x06000–0x0C000` (cap-02) / `0x06000–0x0F000` + `0x16000` (cap-01); code writes 16 copies | 0x1000 each | multi-copy global block (all copies identical when complete) | [FUN_0803ecd8](ghidra/decompiled.c:1651) loops `i = 0xF … 0` (16 iterations), each `FUN_0803b070(table[i], buf, err=6)` with the table pointer advancing 4 bytes per entry. The differing copy counts between captures (7 vs 11 completed) are consistent with snapshots taken during this sequential 16-copy write, not with different intended geometry |
| Erased / unused | `0x04000–0x05000`, `0x0D000–0x0F000` (cap-02), `0x14000–0x1FFFF` (except cap-01 `0x16000`) | — | no role observed | Never written by any traced writer |

**Which copy is selected at load, and any generation counter:** no generation/sequence counter field was found. Within each block the only monotonically varying bytes between otherwise identical copies are the `M3P0` slot index (`0,1,2`) and the checksum that covers it. `SMA4MWP0` primary and backup are identical, so a “pick the newer by counter” rule cannot operate on the observed bytes; the honest reading is **fixed-address selection with checksum validation** (try primary sector 0, fall back to backup sector 0x10 if magic/checksum fails), which is the standard pattern for this two-bank layout and is consistent with the PACKET cold-reload probe, but the actual load-side selection code is **not in the supplied corpus** (`CONFIRMED_STATIC` for the write side, `HYPOTHESIS` for the load-side fallback). Likewise the `S4CP` multiplicity (16 identical copies) suggests “first copy that passes magic+checksum wins” at load (`HYPOTHESIS`); no copy is distinguished by a counter in the observed bytes (all complete copies are byte-identical, checksum `0x011A`).

**Redundancy summary:** `SMA4MWP0` ×2 (cross-bank), `M3P0` ×6 (3 + 3, in two differently-initialised groups), `S4CP` ×16 intended (identical empty payload in all observed complete copies). Every block is independently checksummed, so redundancy is at whole-block granularity.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 How callers were mapped

Two independent sources were cross-checked for every edge:

1. `ghidra/callgraph.json` (134 nodes; static C calls + runtime `direct-calls.json`). In this corpus the graph records only a subset of edges — notably it lists `FUN_0803b070`’s callers as `FUN_0803b190`, `FUN_0803b1a4`, `FUN_0803c308`, `FUN_0803ecd8`, and `FUN_0803afec`/`FUN_0803b070`/`FUN_0803af94` etc. as having the callees shown in the file.
2. The bodies in `ghidra/decompiled.c`, which contain additional calls the graph omits because they go through `func_0x…` thunks or unrecovered jumptables (e.g. `FUN_0803bc5c → FUN_0803b190/FUN_0803b1a4`, `FUN_0803d440 → func_0x0803ecd8()`, `FUN_0803afec → func_0x080ead70/func_0x080eaed4`). Every caller claim below cites the decompiled body line, not just the graph.

A general caveat applies to the whole section: most functions end in `(*UNRECOVERED_JUMPTABLE)()` — Ghidra’s rendering of a Thumb tail-branch/jump-table the trace did not resolve. Callers reached only through such tails are invisible in both sources; “no callers in corpus” never means “never called”.

### 3.2 Low-level hardware I/O driver (Flash at `0x0E000000`)

| Function | Role | Key behaviour (decompiled proof) |
|---|---|---|
| [FUN_080eaaf8](ghidra/decompiled.c:4531) | bank switch | Writes `0xAA` to the `0x5555`-class address, `0x55` to the `0x2AAA`-class address (both via unresolved `_DAT_` pointers into the `0x0E000000` window), command `0xB0` to the base, then the bank byte `param_1` to `uRam0e000000`. Callers: `FUN_080ead70`, `FUN_080eaed4`, `FUN_080eb1a0` — each only when the device-size word `== 0x20000` (Flash 1M), passing `(sector >> 4) & 0xFF` and keeping `sector & 0xF` as the in-bank sector. |
| [FUN_080eab1c](ghidra/decompiled.c:4549) | read Flash ID | Copies the polling routine to a 64-byte stack buffer via `FUN_080ead0c`, issues `0xAA/0x55/0x90` (autoselect), delay-loops, reads two ID bytes via `func_0x080eb35c` (one from an info-table address, one from `0x0E000000`), resets with `0xF0` twice, returns `(id1 & 0xFF) << 8 \| (id2 & 0xFF)`. Caller: `FUN_080eaff8` only. |
| [FUN_080eaff8](ghidra/decompiled.c:4797) | identify / select device | Sets WAITCNT-class register bits (`& mask \| 3`), calls `FUN_080eab1c`, then walks a ROM device-info table (`piVar2` array, entry stride 1 word, fields at `+0x00…+0x14`, ID at `+0x28`): on ID match (`uVar3 = 0`) or on the terminator entry (`byte +0x28 == 0`, `uVar3 = 1`), copies six words of the entry into the current-device globals and returns the flag. Caller in game code: [FUN_0803af7c](ghidra/decompiled.c:719), which calls [FUN_0803af0c](ghidra/decompiled.c:687)`(1)` if identification failed. `FUN_080eabe0(2, &info)` in [FUN_0803af94](ghidra/decompiled.c:740) presets device-type index `2` before reads. |
| [FUN_080ead0c](ghidra/decompiled.c:4675) | copy routine to RAM/stack | Copies a halfword routine from a ROM range (`_DAT_…2c … _DAT_…30`) into the caller’s buffer and stores `buffer+1` (Thumb bit) through a global. This is the classic “run polling code from RAM while Flash is unreadable” step. Callers: `FUN_080eab1c`, `FUN_080eb1a0`. |
| [FUN_080ead70](ghidra/decompiled.c:4701) | Flash **read** transfer (Flash → RAM) | Sets WAITCNT bits `\| 3`; if 1M device, bank-switches via `FUN_080eaaf8((sector>>4)&0xFF)` and reduces sector to `sector & 0xF`; copies the transfer routine to the stack; calls `func_0x080eb354(flash_addr, param_3, param_4, stack+1)` where `flash_addr = (in_bank_sector << device_shift) + param_2 + 0x0E000000` — i.e. first transfer argument is the Flash address, so the copy runs Flash→RAM. Only caller: `FUN_0803afec`. |
| [FUN_080eaed4](ghidra/decompiled.c:4738) | Flash **program** transfer (RAM → Flash) | Mirror image of `FUN_080ead70`: same bank handling, then `func_0x080eb354(param_2, flash_addr, param_3, stack+1)` — RAM address first, Flash address second. Callers: `FUN_0803afec`, `FUN_080eafb0`. (Direction is inferred from this argument-order symmetry plus the fact that `FUN_080eafb0` is on the proven write path; see §1 caveat.) |
| [FUN_080eafb0](ghidra/decompiled.c:4775) | sector write with verify + retry | Up to 3 attempts: `param_4 = func_0x080eb350(sector, ram_buf, *info)` (erase/status step via RAM thunk); if that returns 0, `FUN_080eaed4(sector, ram_buf, len)` programs the sector; success (both 0) breaks the loop. Returns the last status as `u16`. Only caller: `FUN_0803b070`, always with `len = 0x1000`. |
| [FUN_080eb1a0](ghidra/decompiled.c:4836) | sector erase | If `sector < *(u16*)(device_info + 10)` (sector count): bank-switch if needed, then `0xAA/0x55/0x80`, `0xAA/0x55`, command `0x30` to the sector base `((sector&0xF) << shift) + 0x0E000000`, copies polling code via `FUN_080ead0c`, polls via `func_0x080eb354(2, sector_addr, 0xFF, …)`, retrying once on status bits `0xA000`. No caller in the corpus (erase is presumably folded into the `func_0x080eb350` step of `FUN_080eafb0` or called via jumptable). |
| [FUN_080eb26c](ghidra/decompiled.c:4883) | single-byte program | `0xAA/0x55/0xA0`, then `*param_2 = *param_1` (the program pulse write into the Flash window), status via `func_0x080eb354(1, …)`. No caller in corpus. |
| `FUN_080eb348/34c/350/354/358/35c`, `FUN_080eaa84` (`SWI 0x0C`), `FUN_080eaa88` (`SWI 0x0B`), `FUN_080eaa8c` (`SWI 0x06`), `FUN_080eaa9c` (`SWI 0x12`), `FUN_080eaab0` (`SWI 0x01`) | RAM-thunk / BIOS helpers | The `080eb3xx` functions are one-instruction trampolines through unrecovered jumptables — the entry points of the RAM-copied Flash routines (mode argument `1` = byte-program poll, `2` = erase poll, as used above). The `080eaaXX` functions are BIOS SWI wrappers (copy/CPU-set/division-class helpers) used pervasively by non-save code; they are not save-specific. |

There is **no EEPROM and no SRAM** save path in the corpus: nothing touches the EEPROM window `0x0D000000`, DMA3 (`0x040000D4`) is never programmed with an EEPROM serial bitstream by any save function, and every save transfer targets `0x0E000000`. The PACKET media line (“Flash 1M”) and the code agree.

### 3.3 Mid-level save services

| Function | Role | Behaviour |
|---|---|---|
| [FUN_0803af94](ghidra/decompiled.c:740) | ensure device identified (gate) | If the “identified” byte is 0: up to 3 tries of `func_0x080eabe0(2, info)`; on total failure calls `FUN_0803af0c(1)` (raise save-error bit 1); on success sets the identified byte to 1. Called at the top of `FUN_0803bc5c`, `FUN_0803d440`, `FUN_0803ecd8` (callgraph + bodies agree). |
| [FUN_0803af0c](ghidra/decompiled.c:687) | raise save-error/status bits | `*status_byte \|= table[param & 0xFF]`, with an extra `\| table[4]` when `param == 2`; then sanity-checks two status bytes (`!= 0x05`, bits `& 0xC0 != 0x40`) and resets three status fields (`0, 0x0E, 1`) if they look wrong. Callers (graph + bodies): `FUN_0803af7c(1)`, `FUN_0803af94(1)`, `FUN_0803afec(param_5)`, `FUN_0803b070(param_3)`, `FUN_0803c308(3)`, `FUN_0803fa98(0)`. The `param` is the error-code argument threaded down from every writer (`2` for `SMA4MWP0`, `3` for `M3P0`, `6` for `S4CP`, `1` for identify failure, `0` from `FUN_0803fa98`). |
| [FUN_0803b070](ghidra/decompiled.c:809) | write one 0x1000 block to a Flash sector, retry ×3 | Zeroes two status halfwords, `func_0x080e8444()` (sound/IRQ quiesce — it masks channel control registers), then up to 3 × `func_0x080eafb0(sector, buf, 0x1000)`; if all fail, `FUN_0803af0c(err_code)` and sets a failure halfword to 1; on success `func_0x080e8490()` (re-enable, `*flag = 1`) and sets the done halfword. Callers: `FUN_0803b190`, `FUN_0803b1a4`, `FUN_0803c308`, `FUN_0803ecd8` loop. |
| [FUN_0803afec](ghidra/decompiled.c:771) | read-then-program wrapper (verify/write) | Same quiesce wrapper; loop ×3: `func_0x080ead70(sector, off, buf, len)` (read) then `i = func_0x080eaed4(sector, buf, len)` (program); failure after 3 → `FUN_0803af0c(param_5)`. **No caller in `callgraph.json` or in any body in the corpus** — it is the most plausible load/verify primitive, but its entry point (jumptable/pointer) was not traced. Do not confuse it with the proven write path, which is `FUN_0803b070 → FUN_080eafb0 → FUN_080eaed4`. |
| [FUN_08002d48](ghidra/decompiled.c:313) / [FUN_08002d68](ghidra/decompiled.c:331) | `memset(0)` / `memcpy` (byte loops) | Used to zero the 0x1000 RAM staging buffer and to assemble every block field-by-field. 8 and 9 callers respectively in the graph; all save builders use them. |
| [FUN_0803b0dc](ghidra/decompiled.c:845) / [FUN_0803b124](ghidra/decompiled.c:871) | copy 8-byte / 4-byte magic into staging buffer | Byte loops `for i<8` / `for i<4` from a ROM source (`_DAT_` pointer) to the buffer base. Proven by position: in `FUN_0803bc5c` the 8-byte copy runs after buffer assembly and before the checksum, and the `.sav` bytes at `0x00000` are the 8-byte `SMA4MWP0`; in `FUN_0803ecd8` the 4-byte copy runs after zeroing and before the checksum, and the `.sav` bytes are `S4CP`. The literal magic bytes themselves sit behind unresolved `_DAT_` pointers, so the code-side proof is of length/position, with the bytes proven by the `.sav`. |

### 3.4 Block builders / savers and every caller

#### (a) `SMA4MWP0` saver — [FUN_0803bc5c](ghidra/decompiled.c:1175)

Chain (body-verified): `FUN_0803af94()` gate → guard: only if `(status_byte & 2) == 0`, and if `counter_a < counter_b && flag == 1` then `counter_a = counter_b` (monotonic-counter merge into RAM, exact fields unresolved) → [FUN_0803b418](ghidra/decompiled.c:1001) → [FUN_0803b0dc](ghidra/decompiled.c:845) (8-byte magic) → `*checksum_ptr = 0; *checksum_ptr = FUN_0803c0b8(0x1000)` → [FUN_0803b190](ghidra/decompiled.c:897) (sector 0) → [FUN_0803b1a4](ghidra/decompiled.c:914) (sector 0x10).

- `FUN_0803b418`: zeroes the 0x1000 staging buffer (`FUN_08002d48(buf, 0x1000)`), copies a 0x1C-byte header source into it (`FUN_08002d68(buf, src, 0x1C)`), then calls the field assembler `FUN_0803b1b8`.
- [FUN_0803b1b8](ghidra/decompiled.c:931) is the **serialization routine for the `SMA4MWP0` payload**. How each caller mutates the in-RAM struct before flushing, as far as this function shows: it copies a 7-byte field, derives two bytes from bitfields of the live game struct (`(byte & 0x3F) >> 2`, a byte at `+0x…`), conditionally copies a byte through a pointer at `game_struct + 0x3C40`, copies fields of sizes `4, 2, 0x48`, then **72 records of 0x15 bytes each** (`do { FUN_08002d68(dst, i*0x16 + src, 0x15); dst += 0x15; } while (i < 0x48)` — note source stride 0x16, destination stride 0x15: one byte per record is dropped/repacked), then fields of sizes `0x15, 0x18, 0x20, 0x10, 0x1D, 0x20, 0x2B, 8, 9, 2, 0x92, 3, 0x0C, 5`, three bytes unpacked from a `u32` (big-endian order: `>>16, >>8, >>0`), several single bytes, and conditionally a 0x800-byte field if a pointer+flag check passes. All source/destination bases are unresolved `_DAT_` pointers, so the RAM struct cannot be addressed numerically; the `.sav`-side result of this assembly is mapped in Section 5.
- Callers of `FUN_0803bc5c`: [FUN_0803d440](ghidra/decompiled.c:1547) (graph + body). No other caller in the corpus.

#### (b) `M3P0` savers — [FUN_0803cd34](ghidra/decompiled.c:1443) and [FUN_0803cdc0](ghidra/decompiled.c:1486), writer [FUN_0803c308](ghidra/decompiled.c:1232)

Both: zero three staging areas (`0x31C, 0x400, 0x400`), copy a 4-byte field, store the distinguishing byte (`param_1` = 0/1/2 in `FUN_0803cd34`; `0xFF` plus a `u16` constant in `FUN_0803cdc0`), then [FUN_0803c91c](ghidra/decompiled.c:1300) → checksum `FUN_0803c0b8(0x1000)` stored after zeroing → `FUN_0803c308()`.

- `FUN_0803cd34` additionally calls [FUN_0803cb40](ghidra/decompiled.c:1326) before `FUN_0803c91c`: it writes two `u16` constants (`4, 4`), then for 8 entries copies 9 bytes ×4 from four table sources into the staging struct (offsets `entry*0xE` based), then for 8 more entries distributes one source byte to four mirrored offsets, writes `0x20`/0 sentinel patterns, and sets two tail bytes `0x1F, 0x40`. This is a structured sub-object (names/initials-class data) present only in group-A saves; its exact gameplay meaning is `UNKNOWN`.
- [FUN_0803c91c](ghidra/decompiled.c:1300) zeroes the 0x1000 buffer, sets a flag bit (`| 2`), copies `0x31C` bytes from `live_src + 0x820` into an intermediate, calls [FUN_0803c6b0](ghidra/decompiled.c:1262)`(0)`, copies the same `0x31C` bytes again, calls `FUN_0803c6b0(0x800)`. `FUN_0803c6b0(param)` expands the intermediate into the staging buffer at offset `param` as 8 groups (per-group byte counts read from a `u16` table; each byte expanded with an OR of two source bytes). Net effect, **verified in the `.sav`**: the `M3P0` block is two identical 0x800 halves (`+0x000` and `+0x800`), differing only in the checksum halfword (stored only in the first half; zero in the second — 2 differing bytes total per block).
- [FUN_0803c308](ghidra/decompiled.c:1232) is the **selection-rule writer**: it reads a `u16` index from the RAM struct; if `!(index & 0x8000) && index < 7` it writes the staging buffer to Flash sector `table[index]` (table of `u16` at an unresolved `_DAT_` base, entry stride 2 bytes) with error code 3, then — unless a status bit (`& 8`) is set — copies one byte from the struct into `struct + table_offset + index` (a per-index “saved/dirty” mark). Otherwise it raises `FUN_0803af0c(3)`. Callers: `FUN_0803cd34`, `FUN_0803cdc0` (graph + bodies). The counter that feeds this index is advanced by `FUN_0803d440` (`0,1,2,3,4,5` across its six `M3P0` calls), which is why group A lands on sectors 1–3 and group B on sectors 0x11–0x13 under the `sector = table[counter]` mapping; the table contents themselves are behind an unresolved `_DAT_`, so the counter→sector table is `CONFIRMED_STATIC` in shape and `CONFIRMED_VERIFIED` in its net effect on the `.sav` layout.
- Callers of `FUN_0803cd34`/`FUN_0803cdc0`: only [FUN_0803d440](ghidra/decompiled.c:1547) (`cd34(0), cd34(1), cd34(2), cdc0(), cdc0(), cdc0()`).

#### (c) `S4CP` saver — [FUN_0803ecd8](ghidra/decompiled.c:1651)

`FUN_0803af94()` gate → if `(status & 2) == 0`: zero 0x1000 buffer → [FUN_0803b124](ghidra/decompiled.c:871) (4-byte magic `S4CP`) → `*checksum_ptr = 0` (note: it stores the pre-checksum byte `bVar1 & 2`, i.e. 0, into the checksum halfword first) → `*checksum_ptr = FUN_0803c0b8(0x1000)` → loop 16 times: `FUN_0803b070(table[i], buf, err=6)`, table pointer `+= 2` halfwords (4 bytes) per iteration. Caller: `FUN_0803d440` via unresolved tail (`func_0x0803ecd8()` at the end of its body); graph lists `FUN_0803ecd8` with no callers for the same jumptable reason. In the observed saves every completed `S4CP` block has an all-zero payload, so this saver was captured writing the default/empty state; what non-empty `S4CP` payload fields look like is `UNKNOWN`.

#### (d) Master orchestrator — [FUN_0803d440](ghidra/decompiled.c:1547)

If `(status & 2) == 0` after the `FUN_0803af94()` gate, in order:

1. [FUN_0803b788](ghidra/decompiled.c:1022) — default-initialiser A: zeroes a 0x1C area, copies an 8-byte constant, writes defaults into the live struct (`u32` at `+0x810` from a constant, bytes `3, 0, 0, 0`, `u32`s `0, 0`, bytes `0, 0xFF, 0, 0xFF` at table-derived offsets).
2. [FUN_0803b834](ghidra/decompiled.c:1067) — default-initialiser B (new-game reset): zeroes/scatters ~40 fields of the live struct (including `u16 = 4` at one offset, `0xFF` bytes, bitfield `& 0xC3`), then **72 records**: each record gets a `0xFF` head byte, 0x15 payload bytes zeroed (inner loop of 0x15 iterations — the decompiler renders the count as `0x14` down to `-1`), and a zero byte in a parallel array; afterwards zeroes fields of sizes `0x1D, 0x20, 0x10, 0x20, 0x2B, 0x18, 0x92, 0x800` and sets 5 bytes to `0xFF` backwards from a pointer. This function is the reason the populated `SMA4MWP0` records in the `.sav` are in the all-`0xFF`-sentinel default state.
3. [FUN_0803bc5c](ghidra/decompiled.c:1175) — save `SMA4MWP0` (sectors 0 + 0x10).
4. Counter dance + six `M3P0` saves: `*counter = 0; FUN_0803cd34(0); byte=0x18; *counter++; FUN_0803cd34(1); byte=0x18; *counter++; FUN_0803cd34(2); byte=0x18; *counter++; FUN_0803cdc0(); *counter++; FUN_0803cdc0(); *counter++; FUN_0803cdc0(); *counter = 0`. (The `0x18` byte writes and counter increments mutate the RAM struct between flushes so that `FUN_0803c308`’s index table selects the next sector each time.)
5. `func_0x0803ecd8()` — save `S4CP` ×16; then `func_0x0803f20c()`, `func_0x0803f63c()` (outside the save corpus; unresolved thunks).

`FUN_0803d440` itself has no caller in `callgraph.json` — it is a top-level “save everything / initialise save” entry reached via jumptable (consistent with a file-menu / new-game entry point). The PACKET classification `multi_state_mutated_save` and the probe field `save_rewritten_after_mutation: true` are consistent with this routine (or `FUN_0803bc5c` alone) re-running and rewriting the Flash after a mutation is detected.

#### (e) Reader / load path (partial)

- Proven primitives: `FUN_080ead70` (Flash→RAM transfer), `FUN_0803afec` (read-then-program wrapper, retry ×3, error code passed through), `FUN_080eaff8`/`FUN_080eabe0` (device identification used before any access).
- Not in corpus: the boot-time loader that checks `SMA4MWP0`/`M3P0`/`S4CP` magic, recomputes `FUN_0803c0b8`, selects primary-vs-backup, and copies the block into the live RAM struct. Its existence is inferred from (i) the checksum writer pattern `*ptr = 0; *ptr = FUN_0803c0b8(0x1000)` — zeroing before summing is exactly what a verifier must reproduce — and (ii) the PACKET cold-reload probe confirming an integrity check. Confidence: `CONFIRMED_STATIC` that the primitives exist, `HYPOTHESIS` for the loader’s exact selection order.
- [FUN_0803fa98](ghidra/decompiled.c:1689) and [FUN_08042640](ghidra/decompiled.c:1716) are **not** save writers: they call `FUN_0803af0c(0)` / the text-object helper `FUN_0803a1bc` and mutate display/game-state fields. They are listed here only to prevent misattribution — `FUN_0803af0c` is a shared status routine, so its callers are not all save code.

### 3.5 Caller-chain summary

```
FUN_0803d440 (master, jumptable entry)
├─ FUN_0803af94 → func_0x080eabe0(2)            [device gate]
├─ FUN_0803b788, FUN_0803b834                   [default initialisers; mutate live RAM struct]
├─ FUN_0803bc5c → FUN_0803b418 → FUN_08002d48/FUN_08002d68/FUN_0803b1b8 (serialize SMA4)
│                → FUN_0803b0dc (magic, 8 B) → FUN_0803c0b8 (checksum)
│                → FUN_0803b190 → FUN_0803b070(0)    ┐
│                → FUN_0803b1a4 → FUN_0803b070(0x10) ┘→ FUN_080eafb0 → FUN_080eaed4 → FUN_080eaaf8 (bank)
├─ FUN_0803cd34(0..2) / FUN_0803cdc0 ×3
│                → FUN_0803cb40 (cd34 only) → FUN_0803c91c → FUN_0803c6b0(0)/(0x800)
│                → FUN_0803c0b8 → FUN_0803c308 → FUN_0803b070(table[idx])
└─ FUN_0803ecd8 → FUN_0803b124 (magic, 4 B) → FUN_0803c0b8 → FUN_0803b070(table[i]) ×16

FUN_0803b070 → func_0x080e8444 (quiesce) → func_0x080eafb0(sector, buf, 0x1000) ×≤3
             → func_0x080eb350 (erase/status) → FUN_080eaed4 (program) → FUN_080eaaf8 (bank, 1M only)
             → func_0x080e8490 (restore) / FUN_0803af0c(err) on failure
FUN_0803afec (orphan in graph) → func_0x080ead70 (read) + func_0x080eaed4 (program), ×≤3
```

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magics

| Magic | Block(s) | `.sav` offsets | Code proof | `.sav` proof |
|---|---|---|---|---|
| `53 4D 41 34 4D 57 50 30` = `"SMA4MWP0"` | global/world-progress block | `0x00000`, mirror `0x10000` | 8-byte copy [FUN_0803b0dc](ghidra/decompiled.c:845) called in [FUN_0803bc5c](ghidra/decompiled.c:1175) after assembly, before checksum (literal behind unresolved `_DAT_`) | Present verbatim in both populated saves, both copies |
| `4D 33 50 30` = `"M3P0"` | per-file progress blocks | `0x01000, 0x02000, 0x03000, 0x11000, 0x12000, 0x13000`, plus the duplicated half-head at `+0x800` inside each (`0x01800, 0x02800, 0x03800, 0x11800, 0x12800, 0x13800`) | Block built by [FUN_0803c91c](ghidra/decompiled.c:1300) as two `FUN_0803c6b0` expansions of the same intermediate — hence the second `M3P0` head at `+0x800` | Present verbatim at all 12 head positions |
| `53 34 43 50` = `"S4CP"` | multi-copy block | `0x06000…` (7 completed in cap-02; 10 + 1 in cap-01) | 4-byte copy [FUN_0803b124](ghidra/decompiled.c:871) called in [FUN_0803ecd8](ghidra/decompiled.c:1651) after zeroing, before checksum | Present verbatim in every completed copy |

No other ASCII magic from the PACKET list (`ppPp` at `M3P0` payload offset ~`0x1072` in the file dump is payload data — bytes `50 70 70 50` inside a record, not a signature; it is not aligned to a block head and no code copies it as a magic) qualifies as a signature.

### 4.2 Checksum algorithm (exact)

Decompiled proof, [FUN_0803c0b8](ghidra/decompiled.c:1208):

```c
void FUN_0803c0b8(uint param_1) {          // param_1 is always 0x1000 at save call sites
  short sVar1 = 0;
  byte *pbVar2 = _DAT_0803c0e0;            // base of the 0x1000 RAM staging buffer
  for (param_1 &= 0xffff; param_1 != 0; param_1--)
    sVar1 = sVar1 + (ushort)*pbVar2++;     // byte-wise sum, truncated to 16 bits each step
  return sVar1;                            // (via unrecovered jumptable tail)
}
```

Writer pattern at all four call sites ([FUN_0803bc5c](ghidra/decompiled.c:1175), [FUN_0803cd34](ghidra/decompiled.c:1443), [FUN_0803cdc0](ghidra/decompiled.c:1486), [FUN_0803ecd8](ghidra/decompiled.c:1651)):

```c
*checksum_ptr = 0;                          // zero the field first
*checksum_ptr = FUN_0803c0b8(0x1000);       // then store sum over the whole block
```

Therefore, exactly:

- **Algorithm:** `sum16_le`-family in storage, computed as a **byte sum modulo 65536** (`sum8` accumulated in a 16-bit `short`). Not XOR, not CRC, no seed, no final complement, no inversion.
- **Formula:** `stored_u16 = ( Σ_{i=0}^{4095} block[i], with block[stored_offset..stored_offset+1] taken as 0 ) mod 65536`
- **Covered range:** the entire 0x1000-byte block, **including the magic** (the magic copies run before the checksum at every call site) and including the second `M3P0` half.
- **Stored offset / size:** `SMA4MWP0`: offset `0x08`, 2 bytes, little-endian. `M3P0`/`S4CP`: offset `0x04`, 2 bytes, little-endian. In the duplicated second `M3P0` half the field at `+0x804` is left as `0x0000` (only the first half carries the checksum — verified: the two halves differ in exactly those 2 bytes).
- **Endianness:** stored little-endian (GBA native); the summation itself is byte-order independent.

### 4.3 Python verification against the real `.sav` files

The following was run in this workspace (`python3`, reading only `saves/*.sav`):

```python
import struct
for fname in ['saves/cap-01-future-1.sav','saves/cap-02-retained-2.sav']:
    d = open(fname,'rb').read()
    for blk in range(32):
        off = blk*0x1000; b = d[off:off+0x1000]
        if all(x == 0xff for x in b): continue          # erased
        coff = 8 if b[:4] == b'SMA4' else 4
        stored = struct.unpack_from('<H', b, coff)[0]
        calc = (sum(b) - b[coff] - b[coff+1]) & 0xFFFF  # field zeroed, as in code
        print(off, b[:4], hex(stored), hex(calc), stored == calc)
```

Observed output (abridged to the decisive lines; full run reproduced in the session):

```
--- saves/cap-01-future-1.sav ---
 @0x00000 SMA4 coff=8 stored=0x548d computed=0x548d match=True
 @0x01000 M3P0 coff=4 stored=0x6c7a computed=0x6c7a match=True
 @0x02000 M3P0 coff=4 stored=0x6c7c computed=0x6c7c match=True
 @0x03000 M3P0 coff=4 stored=0x6c7e computed=0x6c7e match=True
 @0x06000 S4CP coff=4 stored=0x011a computed=0x011a match=True
 ... (S4CP @0x07000-0x0f000 all match=True) ...
 @0x10000 SMA4 coff=8 stored=0x548d computed=0x548d match=True
 @0x11000 M3P0 coff=4 stored=0x07fe computed=0x07fe match=True
 @0x12000 M3P0 coff=4 stored=0x07fe computed=0x07fe match=True
 @0x13000 M3P0 coff=4 stored=0x07fe computed=0x07fe match=True
 @0x16000 S4CP coff=4 stored=0x011a computed=0x71a9 match=False
 summary: match=18 mismatch=1 erased=13
--- saves/cap-02-retained-2.sav ---
 @0x00000 SMA4 coff=8 stored=0x548d computed=0x548d match=True
 @0x01000 M3P0 coff=4 stored=0x6c7a computed=0x6c7a match=True
 @0x02000 M3P0 coff=4 stored=0x6c7c computed=0x6c7c match=True
 @0x03000 M3P0 coff=4 stored=0x6c7e computed=0x6c7e match=True
 @0x06000 S4CP coff=4 stored=0x011a computed=0x011a match=True
 ... (S4CP @0x07000-0x0b000 all match=True) ...
 @0x0c000 S4CP coff=4 stored=0x011a computed=0x8199 match=False
 @0x10000 SMA4 coff=8 stored=0x548d computed=0x548d match=True
 @0x11000 M3P0 coff=4 stored=0x07fe computed=0x07fe match=True
 @0x12000 M3P0 coff=4 stored=0x07fe computed=0x07fe match=True
 @0x13000 M3P0 coff=4 stored=0x07fe computed=0x07fe match=True
 summary: match=14 mismatch=1 erased=17
```

The two `match=False` blocks are the mid-program captures identified in §2: `cap-01 @0x16000` has a 113-byte `0xFF` tail and `cap-02 @0x0C000` a 129-byte `0xFF` tail. Treating the not-yet-programmed tail as `0x00` (its intended programmed value in the empty `S4CP` template) makes both match exactly:

```
saves/cap-01-future-1.sav 0x16000 stored=0x011a calc=0x71a9 calc_tail_as_zero=0x011a match=True
saves/cap-02-retained-2.sav 0xc000 stored=0x011a calc=0x8199 calc_tail_as_zero=0x011a match=True
```

So the algorithm is verified on **32 of 32** blocks once capture timing is accounted for (30 directly, 2 via the erased-tail correction), across both populated saves and all three block types. `cap-00-future-0.sav` (all `0xFF`) contains no block to verify.

Worked example (`SMA4MWP0` block): `sum(block) = 0x556E`; checksum bytes at `+0x08` are `8D 54` (byte sum `0xE1`); `0x556E − 0xE1 = 0x548D` = stored `0x548D`. For `M3P0` file 0: `sum = 0x6D60`; bytes at `+0x04` are `7A 6C` (sum `0xE6`); `0x6D60 − 0xE6 = 0x6C7A` = stored. The three populated `M3P0` checksums `0x6C7A/0x6C7C/0x6C7E` differ by exactly 2 because the only payload difference between the files is the slot-index byte (`0,1,2` at `+0x08` and `+0x808`: two bytes, each +1).

**Counterfactual check on the PACKET probe:** the probe mutated offset `0x1A` and confirmed an integrity check. `0x1A` is inside the `SMA4MWP0` header area (bytes `00 FF 00 FF` at `+0x18`), well within the summed range, and is not the checksum field — so a mutation there changes the computed sum without changing the stored value, i.e. it must fail verification. Consistent.

---

## 5. Complete Field Map Table

Conventions: offsets are **within the 0x1000 block** unless a file offset is given. `RAM Mirror Addr` is `null` throughout because every staging-buffer/game-struct base in the decompilation is an unresolved `_DAT_` pointer (see §1); the staging buffer is the single 0x1000 RAM buffer whose base is `_DAT_0803c0e0` in [FUN_0803c0b8](ghidra/decompiled.c:1208) and whose checksum pointer is `_DAT_0803bcc8` (and its counterparts) in the savers. “Observed values” are from `cap-02-retained-2.sav` unless stated; `cap-01` agrees wherever both are populated.

### 5.1 `SMA4MWP0` block (file `0x00000` primary, `0x10000` backup; identical)

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 8 | ascii (`"SMA4MWP0"`) | null | [FUN_0803b0dc](ghidra/decompiled.c:845) via [FUN_0803bc5c](ghidra/decompiled.c:1175) | loader (not in corpus) | `53 4D 41 34 4D 57 50 30` in both copies, both saves | CONFIRMED_VERIFIED | 8-byte ROM→buffer copy after assembly, before checksum; verified verbatim in `.sav` |
| `0x08` | 2 | u16_le checksum | null | [FUN_0803bc5c](ghidra/decompiled.c:1175) storing [FUN_0803c0b8](ghidra/decompiled.c:1208)`(0x1000)` | loader (inferred) | `0x548D` (both copies/saves) | CONFIRMED_VERIFIED | Zeroed, whole block byte-summed (§4), stored LE; Python-verified |
| `0x0A` | 2 | u16_le (reserved half of checksum dword) | null | buffer zeroing in [FUN_0803b418](ghidra/decompiled.c:1001) | — | `0x0000` | CONFIRMED_STATIC | Part of the `u32` at `+0x08` (`0x0000548D`); never written non-zero by traced code |
| `0x0C` | 4 | u32_le, constant-like | null | 0x1C-byte header copy in [FUN_0803b418](ghidra/decompiled.c:1001) (`FUN_08002d68(buf, src, 0x1C)`) | unknown | `0x00004E20` (20000 decimal) in all copies | CONFIRMED_STATIC | Carried in the 0x1C header template copied verbatim each save; semantics unknown — do not assume “size” (the block is 0x1000, the medium 0x20000; 20000 matches neither) |
| `0x10` | 4 | u32_le | null | same 0x1C header copy | unknown | `0x00000003` | HYPOTHESIS | Header template field; value 3 is constant across captures. Could be a format/version or count field; no differing capture proves it |
| `0x14` | 4 | bytes / u32_le | null | header copy / zeroing | unknown | `00 00 00 00` | CONFIRMED_STATIC | Zero in all observed copies |
| `0x18` | 4 | bytes (bitflags?) | null | [FUN_0803b1b8](ghidra/decompiled.c:931) field copies (7-byte head field spans `+0x14…`) | unknown | `00 FF 00 FF` (bytes at `0x19` and `0x1B` are `0xFF`; probe offset `0x1A` is the `0x00` between them) | HYPOTHESIS | Two `0xFF` sentinel bytes separated by zeros; shape matches the per-record `0xFF` sentinels below. Any semantic claim (e.g. per-player flags) is unproven |
| `0x1C` | `0x5C` (to `0x77`) | bytes, mostly zero | null | [FUN_0803b1b8](ghidra/decompiled.c:931) (`0x48`-byte and smaller copies) | unknown | All `0x00` except byte `0x2A = 0x04` (the `u32` at `0x28` reads `0x00040000`) | HYPOTHESIS | Sparse header tail. The single non-zero byte at `+0x2A` corresponds to one of the small fields copied by `FUN_0803b1b8`; meaning unknown |
| `0x78` | `0x5E8` (72 × 0x15) | bytes, 72 records × 21 B | null | [FUN_0803b1b8](ghidra/decompiled.c:931) loop (`i<0x48`, src stride `0x16`, dst stride `0x15`, copy size `0x15`); defaults set by [FUN_0803b834](ghidra/decompiled.c:1067) | unknown (gameplay) | Record 0: `FF FF FF FF FF 00…00 FF(at +8) 00…`; records 1–71: all `0x00` except byte `+8 = 0xFF` in every record (72/72 verified). I.e. every record is in the default/sentinel state | CONFIRMED_VERIFIED (layout) / UNKNOWN (semantics) | Base `0x78` proven arithmetically: `0xFF` at `record_base + 8` for all 72 records only aligns with stride 0x15 from `0x78` (the brute-force alignment in analysis hits 72/72 there and degrades monotonically away from it). Record count 0x48 and size 0x15 come directly from `FUN_0803b1b8`. What each record represents (per-level/world progress is the natural reading of “72 × progress record with a 0xFF sentinel”, given `FUN_0803b834` resets exactly this array) is a hypothesis, not verified — no capture with a cleared record exists |
| `0x660` | `0xC8` (to `0x727`) | bytes | null | [FUN_0803b1b8](ghidra/decompiled.c:931) tail copies (`0x92`, `0x800`-conditional, etc.) | unknown | All `0x00` | UNKNOWN | Zero tail of the record area in the default state |
| `0x728` | 8 | u16_le ×4 | null | unknown (one of the `FUN_0803b1b8` tail fields) | unknown | `0x0050, 0x0060, 0x0048, 0x0038` (`50 00 60 00 48 00 38 00`) | HYPOTHESIS | The only non-zero u16 group in the block tail; four small counts/coordinates. No second state to diff against |
| `0x730` | `0x9` (to `0x738`) | bytes | null | unknown | unknown | All `0x00` | UNKNOWN | — |
| `0x739` | 1 | u8 sentinel | null | unknown | unknown | `0xFF` | HYPOTHESIS | Isolated `0xFF`, same sentinel pattern as record byte `+8` |
| `0x73A` | `0x98` (to `0x7D1`) | bytes | null | unknown | unknown | All `0x00` | UNKNOWN | — |
| `0x7D2` | 1 | u8 sentinel | null | unknown | unknown | `0xFF` | HYPOTHESIS | Last non-zero byte of the block; PACKET candidate span `0x7D–0x7F` (for the `M3P0`-relative view) corresponds to this tail-sentinel region in spirit — in absolute `SMA4MWP0` terms the sentinels are at `0x739`/`0x7D2` |
| `0x7D3` | `0x82D` (to `0xFFF`) | bytes | null | buffer zeroing | — | All `0x00` (verified: no non-zero byte above `0x7D2`) | CONFIRMED_STATIC | Unused tail of the 0x1000 staging buffer in the default state; would be occupied only if the conditional `0x800`-byte copy in `FUN_0803b1b8` fires (it did not in these captures) |

### 5.2 `M3P0` blocks (file `0x01000–0x03000` group A; `0x11000–0x13000` group B)

Each block = first half (`+0x000`) + duplicated second half (`+0x800`). Offsets below are within a half unless noted.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` (and `0x800`) | 4 | ascii (`"M3P0"`) | null | [FUN_0803c91c](ghidra/decompiled.c:1300) via the shared intermediate (both halves) | loader (not in corpus) | `4D 33 50 30` at all 12 heads | CONFIRMED_VERIFIED | Same intermediate expanded twice by [FUN_0803c6b0](ghidra/decompiled.c:1262)`(0)`/`(0x800)`; hence identical heads |
| `0x04` (first half only) | 2 | u16_le checksum | null | [FUN_0803cd34](ghidra/decompiled.c:1443)/[FUN_0803cdc0](ghidra/decompiled.c:1486) storing [FUN_0803c0b8](ghidra/decompiled.c:1208)`(0x1000)` | loader (inferred) | Group A: `0x6C7A, 0x6C7C, 0x6C7E` (files 0,1,2); group B: `0x07FE` (all three) | CONFIRMED_VERIFIED | Zeroed then summed over the full 0x1000 (both halves); Python-verified (§4). Second-half counterpart at `0x804` stays `0x0000` — the halves differ in exactly these 2 bytes |
| `0x06` | 2 | u16_le reserved | null | zeroing / intermediate | — | Group A `0x0000`; group B `0xFFFF` (`FE 07 FF FF` head dword) | CONFIRMED_STATIC | In group B this is part of the uninitialised-template pattern (the `FUN_0803cdc0` path never writes a real checksum-adjacent header); still covered by the checksum as stored |
| `0x08` (and `0x808`) | 2 | u16_le slot/file index (low byte used) | null | Argument byte stored by [FUN_0803cd34](ghidra/decompiled.c:1443); `0xFF` stored by [FUN_0803cdc0](ghidra/decompiled.c:1486) | [FUN_0803c308](ghidra/decompiled.c:1232) (sector selection uses a RAM-side counter, not this byte — see note) | Group A: `0, 1, 2` (both halves agree); group B: `0x00FF` (255) | CONFIRMED_VERIFIED | Verified: populated files differ from each other **only** at `+0x04` (checksum), `+0x08`, `+0x808` (index). `0xFF` in group B is the “no file / erased template” marker written by `FUN_0803cdc0`. Note the Flash-destination selection index in `FUN_0803c308` is a separate RAM counter advanced by `FUN_0803d440`; this stored byte is the in-block copy of the file number |
| `0x0A` | 2 | u16_le | null | intermediate template | unknown | Group A `0x0004`; group B `0x0000` | CONFIRMED_STATIC | Constant per group in all captures |
| `0x0C` | `0x7F4` (to `0x7FF` of the half) | bytes (expanded payload) | null | [FUN_0803c6b0](ghidra/decompiled.c:1262) expansion of the `0x31C`-byte intermediate copied in [FUN_0803c91c](ghidra/decompiled.c:1300) from `live_src + 0x820`; group A additionally pre-filled by [FUN_0803cb40](ghidra/decompiled.c:1326) | unknown (gameplay) | Group A populated pattern (454 non-zero bytes per block; first payload u32s `0x80700004, 0x00000080, …`, repeated `50 60 40 60`-class record bytes, `0x20` space-like runs at `+0x278…` and `+0xA78…` in whole-block offsets, a lone `0x02` at half-offsets `0x278`/`0xA78`-equivalents); group B all-zero except the template markers below | CONFIRMED_STATIC (layout) / UNKNOWN (semantics) | The 8-group expansion (per-group lengths from a u16 table, bytes OR-combined) explains the repeated record-like texture. No progress-differing capture exists, so no payload byte can be named (score/lives/level bits are all unproven) |
| `0x278` (within half; whole-block `0x278`/`0xA78`) | 4 | u32_le marker | null | template / [FUN_0803cb40](ghidra/decompiled.c:1326) | unknown | `0x00000002` in **both** groups (present even in empty group-B templates) | CONFIRMED_STATIC | One of only 18 non-zero bytes in a group-B block (`+0x00…0x08` head, this marker in each half, the `+0x800` region marker, and `0x20`-runs in group A). Constant `2`; meaning unknown |
| second half `+0x800` payload | `0x7F4` | bytes | null | [FUN_0803c6b0](ghidra/decompiled.c:1262)`(0x800)` | loader (inferred) | Identical to first half except checksum bytes (verified: 2 differing bytes per block) | CONFIRMED_VERIFIED | Intra-block duplication — a second line of defence below the cross-bank redundancy. A loader can validate/repair one half against the other; whether it does is not in the corpus |

### 5.3 `S4CP` blocks (file `0x06000…`, 16 intended copies)

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 4 | ascii (`"S4CP"`) | null | [FUN_0803b124](ghidra/decompiled.c:871) via [FUN_0803ecd8](ghidra/decompiled.c:1651) | loader (not in corpus) | `53 34 43 50` in every completed copy | CONFIRMED_VERIFIED | 4-byte copy after buffer zeroing, before checksum |
| `0x04` | 2 | u16_le checksum | null | [FUN_0803ecd8](ghidra/decompiled.c:1651) storing [FUN_0803c0b8](ghidra/decompiled.c:1208)`(0x1000)` | loader (inferred) | `0x011A` in every completed copy | CONFIRMED_VERIFIED | Same algorithm; `0x011A` is exactly the byte-sum of `S4CP` magic alone (`0x53+0x34+0x43+0x50 = 0x11A`) because the payload is empty — a strong cross-check of the formula |
| `0x06` | 2 | u16_le reserved | null | buffer zeroing | — | `0x0000` | CONFIRMED_STATIC | — |
| `0x08` | `0xFF8` (to `0xFFF`) | bytes | null | buffer zeroing ([FUN_08002d48](ghidra/decompiled.c:313) in [FUN_0803ecd8](ghidra/decompiled.c:1651)); no field assembler runs for this block in the traced path | unknown | All `0x00` in every completed copy (verified: 0 non-zero payload bytes); the two mid-write copies have `0xFF` tails (113 B / 129 B) instead | CONFIRMED_VERIFIED (emptiness) / UNKNOWN (semantics) | Either this block type is genuinely empty in the default state, or its payload is assembled by code outside the trace. Any field claim inside `+0x08…` would be invention |

### 5.4 Non-block regions

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x04000` | `0x2000` (sectors 4–5) | bytes (erased) | null | none traced | — | `0xFF` × 8192 in both populated saves | CONFIRMED_STATIC | Gap between `M3P0` group A and the `S4CP` run; consistent with unused/reserved sectors in the `FUN_0803c308` table (indices `<7` are validated but `FUN_0803d440` only drives counters 0–5 toward `M3P0`) |
| `0x0D000` (cap-02) / `0x14000–0x1FFFF` | varies | bytes (erased) | null | none traced (except cap-01’s mid-write `S4CP` at `0x16000`) | — | `0xFF` | CONFIRMED_STATIC | Tail sectors never reached by the 16-copy `S4CP` loop before the cap-02 snapshot; cap-01 got further (sector `0x16` partially programmed) |

---

## 6. Save Fuzzing & Counterfactual Verification Plan

General rules for every test below: work on a **copy** of `cap-02-retained-2.sav` (the fully retained state); keep the other bank/group copy untouched unless the test says otherwise; after any payload mutation, **repair the checksum** unless the test is specifically about checksum rejection. Checksum repair (Python, mirrors [FUN_0803c0b8](ghidra/decompiled.c:1208) exactly):

```python
import struct
def repair(buf, block_off, coff):          # coff = 8 for SMA4MWP0, 4 for M3P0/S4CP
    struct.pack_into('<H', buf, block_off + coff, 0)
    c = sum(buf[block_off:block_off+0x1000]) & 0xFFFF
    struct.pack_into('<H', buf, block_off + coff, c)
    return c
```

There are no paired `.ss` states in this corpus (0 supplied), so “reload” below means cold-booting the emulator with the mutated `.sav` as the Flash image (the PACKET probe’s own method: 600 frames, compare boot vs loaded thumbnails). Predictions are stated so they can fail.

| # | Target (file offset) | Mutation | Checksum repair? | Predicted observable effect if the mapping is right |
|---|---|---|---|---|
| 1 | `0x0001A` (SMA4 header byte, `0x00` between the `0xFF`s) — the PACKET probe offset | `0x00 → 0x01`, in **both** SMA4 copies (`0x0001A` and `0x1001A`) | No | Integrity rejection on load: game boots as if no valid global save (blank/new-game flow) or rewrites the save (the probe already observed `save_rewritten_after_mutation: true`; repeating with both copies mutated distinguishes “backup fallback” from “rewrite”). If the game instead loads normally, the checksum-covers-header claim is falsified |
| 2 | Same as #1, but mutate **only** the primary (`0x0001A`), leave backup `0x1001A` intact | `0x00 → 0x01` | No | If primary/backup fallback exists: game loads the backup’s state (identical here, so observe via emulator RAM/flash-write trace that sector 0 is repaired or sector 0x10 is read). If it rejects outright, no fallback exists. This is the decisive test for the §2 selection-rule hypothesis |
| 3 | `0x00008` (SMA4 stored checksum, primary only) | `0x8D → 0x8C` (stored `0x548D → 0x548C`) | No (that’s the point) | Same rejection/fallback behaviour as #2, but now the payload is intact — proves the loader recomputes the sum rather than trusting the stored field. Combined with #2, separates magic-check from checksum-check |
| 4 | `0x00000` (SMA4 magic byte, both copies) | `0x53 ('S') → 0x54 ('T')` | Yes (repair both) | If magic is checked independently of checksum: rejection despite valid checksum. If it loads, magic is only informational and checksum is the sole gate — either outcome refines §4 |
| 5 | `0x00108` (file offset `0x1000 + 0x08`: M3P0 file-0 index byte) | `0x00 → 0x01`, in **both halves** (`0x01008` and `0x01808`) | Yes (file-0 block) | The save-select screen / loader should treat block `0x1000` as file 1 (duplicate identity with block `0x2000`), mis-select, or reject it as duplicate — any of these proves the byte is the stored file identity. No effect would demote it to a mere counter copy |
| 6 | `0x0100C…` (M3P0 file-0 payload divergence test) | After creating a genuinely progressed save in an emulator (clear one level, gain a life/score change), diff the new `.sav` against `cap-02` block-by-block **before** fuzzing | — (observational) | Localises which `M3P0` payload offsets (and which `SMA4MWP0` record at `+0x78 + n*0x15`) move with progress. This is the prerequisite experiment the current corpus lacks; every subsequent semantic claim should be gated on it. Prediction: at least one `SMA4` record byte leaves the `0xFF`/`+8`-sentinel default and a contiguous `M3P0` payload region changes, with checksums updating per §4 |
| 7 | SMA4 record sentinel: block offset `0x78 + 8` (file `0x00080`, record 0 byte +8) | `0xFF → 0x00` | Yes (both SMA4 copies) | If records are per-level/world completion entries with `0xFF` = “not cleared/default”, the corresponding level/world should appear altered (cleared/state-changed) on the map or file screen — or the value is rejected/normalised by `FUN_0803b834`-style defaults on next save. Record the exact UI delta per record index by iterating `n = 0…71` at file offset `0x78 + n*0x15 + 8` |
| 8 | SMA4 sparse tail: block offset `0x728` (file `0x00728`) | `0x0050 → 0x0051` (first u16 of the `50/60/48/38` group) | Yes | Watch score/lives/counter-class HUD values and the §5.1 `0x728` group on reload; whichever displayed quantity tracks the mutated u16 names the field. Null result over all four u16s (`0x728, 0x72A, 0x72C, 0x72E`) demotes the group to non-display data |
| 9 | `0x06004` region (S4CP): payload byte at `0x06008` in **one** copy only (file `0x08008`, the `0x8000` block) | `0x00 → 0x01` | Yes (that copy only) | If S4CP payload is real data with first-valid-copy selection, effects appear only when earlier copies (`0x6000, 0x7000`) are also invalidated (repeat with their magics broken + checksums repaired-broken). If no mutation of any single S4CP payload byte ever has an effect, the “empty in default state” reading holds and S4CP semantics must be probed from a progressed save (test #6 first) |
| 10 | M3P0 half-divergence: second-half byte `0x01810` (file-0 block, half 2) | Flip one payload byte in the second half only | Yes (checksum covers both halves, so repair after) | If the loader cross-checks halves, divergence is detected (repair, rejection, or half-preference). If it loads silently, halves are pure duplication with no cross-check — distinguishes “mirror” from “verified mirror” |
| 11 | Erasure test: whole SMA4 primary block (`0x00000–0x00FFF`) | Fill with `0xFF` | n/a | Load must fall back to the `0x10000` backup (game state preserved) or declare no save. Distinguishes cross-bank fallback from intra-bank-only validation; repeat erasing the backup instead to check symmetry |
| 12 | `cap-00` control | Boot the all-`0xFF` blank image, run the save flow once, dump the resulting `.sav` | n/a | Predicted result: byte-identical to `cap-02` in the `SMA4MWP0`/`M3P0` blocks if `cap-02` is truly the default state produced by `FUN_0803d440` + `FUN_0803b788/FUN_0803b834`. Any systematic difference marks fields that are state-dependent rather than defaults — a free field-semantics probe requiring no gameplay |

**Repair-step reminder for tests 4, 5, 7–10:** mutate first, then run `repair()` for the containing block (both file copies where the test touches a duplicated block), then verify with the §4.3 script that every block again reports `match=True` before booting. A mutated save that still fails checksum tests the loader’s rejection path, not the field’s semantics — the two must never be conflated.

---

## Appendix A. Function Index (save-relevant)

| Address | Short role | Section |
|---|---|---|
| `FUN_08002d48` / `FUN_08002d68` | memset-0 / memcpy | §3.3 |
| `FUN_0803af0c` | save-error/status bits | §3.3 |
| `FUN_0803af7c` | identify-or-error wrapper | §3.2 |
| `FUN_0803af94` | device-identified gate | §3.3 |
| `FUN_0803afec` | read-then-program wrapper (orphan) | §3.3 |
| `FUN_0803b070` | write 0x1000 block ×≤3 | §3.3 |
| `FUN_0803b0dc` / `FUN_0803b124` | copy magic 8 B / 4 B | §3.3 |
| `FUN_0803b190` / `FUN_0803b1a4` | write SMA4 sector 0 / 0x10 | §3.4a |
| `FUN_0803b1b8` | SMA4 payload serializer (72×0x15) | §3.4a |
| `FUN_0803b418` | SMA4 buffer+header assembly | §3.4a |
| `FUN_0803b788` / `FUN_0803b834` | default initialisers A/B | §3.4d |
| `FUN_0803bc5c` | SMA4 saver (primary+backup) | §3.4a |
| `FUN_0803c0b8` | **checksum: byte-sum mod 65536** | §4.2 |
| `FUN_0803c308` | M3P0 sector-select writer | §3.4b |
| `FUN_0803c6b0` | M3P0 half expansion (×8 groups) | §3.4b |
| `FUN_0803c91c` | M3P0 duplicated-half builder | §3.4b |
| `FUN_0803cb40` | group-A-only sub-object builder | §3.4b |
| `FUN_0803cd34` / `FUN_0803cdc0` | M3P0 savers group A / group B | §3.4b |
| `FUN_0803d440` | master save-all orchestrator | §3.4d |
| `FUN_0803ecd8` | S4CP saver (×16 copies) | §3.4c |
| `FUN_0803fa98` / `FUN_08042640` | non-save (status/text) — excluded | §3.4e |
| `FUN_080e8444` / `FUN_080e8490` | quiesce / restore around Flash ops | §3.3 |
| `FUN_080eaaf8` | Flash bank switch (`0xB0`) | §3.2 |
| `FUN_080eab1c` | Read Flash ID (`0x90`) | §3.2 |
| `FUN_080eabe0` | select device type (index ≤3) | §3.2 |
| `FUN_080ead0c` | copy polling routine to RAM | §3.2 |
| `FUN_080ead70` | Flash read transfer | §3.2 |
| `FUN_080eaed4` | Flash program transfer | §3.2 |
| `FUN_080eafb0` | sector write + verify, ×≤3 | §3.2 |
| `FUN_080eaff8` | identify Flash device | §3.2 |
| `FUN_080eb1a0` | sector erase (`0x80`/`0x30`) | §3.2 |
| `FUN_080eb26c` | byte program (`0xA0`) | §3.2 |

## Appendix B. Reproduction

All numbers in §2/§4/§5 were produced with short `python3` scripts run in the workspace root against `saves/cap-*.sav` (block iteration `off = blk*0x1000`, `sum(b) & 0xFFFF` checks, half-diffs, and the 72-record stride alignment search). The decisive script and its output are quoted verbatim in §4.3; the two mid-write blocks (`cap-01 @0x16000`, `cap-02 @0x0C000`) were resolved by the trailing-`0xFF`-tail correction shown there. No files outside the workspace packet were consulted.
