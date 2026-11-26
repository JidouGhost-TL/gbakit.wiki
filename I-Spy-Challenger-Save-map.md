> **[← Back to I Spy Challenger!](I-Spy-Challenger)** · **[Save Data Index](Save-Data)** · Release Key: `A4CE-r0-24c222bb1813f24e` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/i-spy-challenger/i-spy-challenger.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/i-spy-challenger/save-format.json) (`gbakit-save-research/1`).

# I Spy Challenger! (USA) — Clean-Room GBA Save Format Report

Release key: `A4CE-r0-24c222bb1813f24e` · Game code `A4CE` · ROM SHA-256 `24c222bb1813f24eb7ef737b9b43417452b196dcc46293351fd1bc56771936be`

Corpus used (nothing else): `PACKET.md`, `saves/sav-00-f990.sav` (512 B, SHA-256 `f0bd9d7c453b044b25fc1192c0072b70c70223b5e8fefeae12a2f47121ad4c20`), `saves/hexdump_and_diffs.txt`, `states/*.identity.json` (identity metadata only; no state binaries in workspace), `ghidra/decompiled.c` (160 functions), `ghidra/save_related_functions.c` (13 functions), `ghidra/callgraph.json` (160 entries). All findings below are derived only from those files plus standard GBA hardware addresses given in `PACKET.md`. No third-party game-specific source was used.

**Addressing convention used throughout this report.** Two byte domains must not be conflated:

| Domain | Meaning |
|---|---|
| Logical / RAM serialized image | The 424-byte buffer `iVar3` built by the reader at `0x0800a198`. Offsets written `L+0x…`. This is the domain of all decompiled offsets (`iVar3 + 0x1a6`, `uStack_38 * 8 + iVar3`, …). |
| Raw `.sav` file | The 512 bytes on disk. Offset written `F+0x…`. Conversion: for logical offset `x`, raw offset is `(x & ~7) \| (7 - (x & 7))` — i.e. every 8-byte EEPROM block is byte-reversed between disk and RAM (proven in §4). |

Ghidra placeholder names such as `iRam0800a54c` / `puRam08007630` are literal-pool *locations in ROM* (`0x0800xxxx`), not the numeric RAM values stored there. The workspace contains no ROM binary and no value-resolving pass, so absolute EWRAM/IWRAM numeric addresses of the profile globals cannot be recovered from this corpus. Where this report says "RAM mirror", it gives the exact struct offset and the literal-pool site that references the base, and marks the numeric base `UNKNOWN`. That is a corpus limitation, not an omission in the search: every `0x02xxxxxx`/`0x03xxxxxx` candidate was looked for; the decompilation contains none for the save profile array (searching `decompiled.c` for resolved `0x02`/`0x03` data addresses returns only unresolved `iRam0800…`/`puRam0800…` placeholders).

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM** (core format proven; writer body and sub-field semantics partly outside the traced corpus).

Proven by both code and `.sav` bytes (`CONFIRMED_VERIFIED`):

- The save is a single 424-byte serialized image (`0x1A8`) inside a 512-byte EEPROM, read in 53 blocks of 8 bytes by the reader at `0x0800a198`, with each 8-byte block byte-reversed between the raw `.sav` file and the RAM buffer.
- The only checksum in the entire 160-function decompilation is the one in `0x0800a198`: low bytes of the 211 little-endian `u16`s before the checksum slot, summed modulo 256, plus 7. It **verifies exactly** on the real sample: computed `0xA3`, stored `0xA3` (§4, with control experiment).
- Layout arithmetic closes exactly: `4 × 0x44` serialized profile records (`0x000–0x10F`) + `15 × 10` repeated second-section records (`0x110–0x1A5`) + 2-byte checksum slot (`0x1A6–0x1A7`) = `0x1A8`; EEPROM blocks `53–63` (`F+0x1A8–0x1FF`, 88 bytes) are all `0xFF` (never written).
- On checksum failure (or when called with `param_1 != 0`) the reader discards the EEPROM image and copies ROM-resident defaults into the RAM profile globals; on success it calls the external unpacker `0x08009168`. There is no magic signature, no backup copy, no generation counter in the image.

Static-only (`CONFIRMED_STATIC`): the full reader flow and RAM profile struct layout (`0x60` bytes/slot, 4 slots); the name-entry writer trigger at `0x0800f648` calling the external flush `0x08009944`; all caller chains in §3; the fact that the two pre-extracted "save seeds" are **not** save functions at all (generic VRAM/palette DMA, §3.1).

Unknown / hypothesis (`HYPOTHESIS`/`UNKNOWN`): the body of the save writer (`0x08009944`) and unpacker (`0x08009168`) — both are called but not present in the 160 traced functions; the exact pack mapping between the 96-byte RAM profile struct and the 68-byte serialized record; semantics of most individual fields (the single sample is a near-blank/new-profile image with almost all gameplay fields zero); the numeric RAM base addresses (unresolved literal pools, see above); what `FUN_08000a8c`/`FUN_08000ac0` install around the EEPROM read.

Sample limitation is material: one `.sav`, taken at frame 990 (`sav-00-f990`), apparently right after profile creation. Fields that are zero here may be counters/scores that only move in gameplay; §6 is designed to resolve them.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM, 512 bytes total ("EEPROM 4K" = 4 Kbit in `PACKET.md` §1) | `PACKET.md`; file is exactly 512 B; access is in 8-byte blocks (below), the GBA EEPROM transfer unit |
| File size | 512 bytes (`0x200`) | `sav-00-f990.sav` length, Python `len()` |
| Used region | Logical `0x000–0x1A7` (424 B = 53 × 8-byte blocks) | Reader loop `for (uStack_38 = 0; uStack_38 < 0x35; …)` (`0x35` = 53), destination `uStack_38 * 8 + iVar3`, allocation `0x1a8` at `0x0800a198` |
| Unused region | `F+0x1A8–0x1FF` (88 B = EEPROM blocks 53–63), all `0xFF` | Python check `all(b == 0xff for b in d[0x1a8:])` → `True` |
| Fill byte | `0xFF` in never-written EEPROM blocks; the used RAM image is mostly `0x00` because the sample's fields are zero, not because of a fill pass | Tail check above; no fill/erase function exists in the corpus (no function writes `0xFF`/erase commands over a save region; the Flash `0x5555/0x2AAA` and SRAM `0x0E000000` patterns are absent from `decompiled.c`) |
| SDK tags | None detected (`PACKET.md` §1); none found in decompilation either | Corpus search: no `EEPROM`/`SRAM`/`FLASH` tag strings are present in the C (the corpus has no ROM strings at all) |
| Slots / copies | **One** serialized image. Inside it: 4 player-profile records (see §5) plus a 15-record second section. No second image, no A/B ping-pong. | Reader reads exactly one 53-block image at block indices `0..52` (`sStack_26` increments 0,1,2,…); no second base is ever read |
| Mirroring / redundancy | None. The 4 profile records are different players, not copies (record 0 differs from 1–3 at `L+0x3D`, §5). The 15 second-section records are byte-identical in this sample, but they are distinct records whose defaults happen to be equal (§5), not a redundancy mechanism: nothing in the reader compares or votes between copies. | Python: second-section records all identical → `True`; profile tails: rec0 distinct, rec1–3 identical → `True` |
| Generation / sequence counters | None found. No monotonically increasing field is read, compared, or stored anywhere in the reader/writer path; no counter exists in the sample (every `u16`/`u32` outside the flag tails is 0). | §3, §5 |
| Selection rule | Single image: if checksum passes **and** `FUN_0800a198` is called with `param_1 == 0`, unpack via `0x08009168`; otherwise load ROM defaults. Callers in the corpus only ever pass `0` (main loop, `0x0800681c`). | `if (((*(ushort *)(iVar3 + 0x1a6) & 0xff) == (ushort)(byte)(cStack_39 + 7U)) && (param_1 == '\0'))` at `0x0800a198` |

Geometry note on the block reversal: GBA EEPROM transfers are serial and the SDK/emulator representation stores each 64-bit block big-endian on disk, while the game builds a little-endian RAM buffer. The corpus itself proves the reversal is real and per-8-bytes, not global: reversing the whole 424 bytes or swapping only `u16`s fails the checksum (control in §4), reversing each 8-byte block passes it exactly, and under that transform the sample becomes structured (4-fold `0x44` periodicity and ASCII-bearing records) instead of noise.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 The pre-extracted seeds are not the save path (negative result, proven)

`ghidra/save_related_functions.c` seeds on MMIO writes to `0x040000D4` (DMA3). Tracing both seeds shows generic graphics DMA, and conflating them with EEPROM would be wrong:

| Function | What it actually does | Proof |
|---|---|---|
| `FUN_080011e4` (`0x080011e4`) | Generic 3-register DMA setup: `uRam040000d4 = param_1; uRam040000d8 = param_2; iRam040000dc = param_3 - 0x7c000000;` (i.e. control = `param_3 \| 0x84000000` for `param_3 = 0x10`). Callers: `0x08003d50`, `0x0800ec30` per `callgraph.json` and header comments. | `ghidra/decompiled.c:270-276` |
| `FUN_08003d50` (`0x08003d50`) | Tile/map loader. On a miss it calls `FUN_080011e4(src = tile_id * 0x40 + map_base, dst = slot * 0x40 + *(param_1 + 0x3c), 0x10)` twice — 64-byte tile copies into a VRAM-side buffer, not EEPROM (`0x0D000000` never appears as a value anywhere in the corpus). | `ghidra/decompiled.c:686-689` |
| `FUN_0800ec30` (`0x0800ec30`) | Screen/title initialiser. Loops `0x243` times calling `FUN_080011e4(iStack_48, iStack_4c, 0x10)`, both pointers advancing `0x40`, destination from `FUN_08000d7c` = `byte * 0x4000 + 0x6000000` — VRAM (`0x06000000`). Also builds a `0x20 × 0x14` tilemap via `FUN_08000d14` (also `0x06000000`-based). It is in the save *file* only because the seed extractor followed DMA3. | `ghidra/decompiled.c:1758-1774`, `FUN_08000d7c` at `:230-234`, `FUN_08000d14` at `:221-225` |
| `FUN_0800681c` (`0x0800681c`) | Game entry / main state machine (no callers; `callgraph.json` root). Its opening DMA writes (`piRam040000d4 = &iStack_34; uRam040000d8 = 0x5000000; uRam040000dc = 0x85000100;`) target `0x05000000` (palette RAM), and it zero-fills `0x6000000…+0x40` (VRAM). It *contains* the save caller chain (§3.3) but is not itself an I/O driver. | `ghidra/decompiled.c:1250-1253, 1267-1270` |
| `FUN_08001db4` (`0x08001db4`) | Empty stub (`return;`) called with printf-style arguments from 9 callers in `callgraph.json` (more textually). It is a compiled-out debug log, not a save routine; every "call" to it in save-adjacent code is a log site (e.g. it logs the computed vs stored checksum at `0x0800a198:1631`). | `ghidra/decompiled.c:423-427` |

No function in the corpus touches `0x0D000000` (EEPROM), `0x0E000000` (SRAM/Flash), `0x04000204` (WAITCNT save-timing), or the Flash `0x5555/0x2AAA` command sequence (corpus-wide search for those constants returns only VRAM `0x06000000`, palette `0x05000000`, and IO `0x040000xx` hits). The actual EEPROM bus transactions therefore live inside the external library thunks of §3.2, reached through DMA3 by the SDK-style EEPROM driver that the corpus does not decompile. This also rules out SRAM/Flash: the media is EEPROM exactly as `PACKET.md` states, accessed in 8-byte blocks.

### 3.2 Low-level EEPROM I/O (external thunks; bodies not in corpus)

| Address | Role in this corpus | How identified |
|---|---|---|
| `FUN_08042a94` (`0x08042a94`) | Indirect-jump thunk (`(*pcRam08042a9c)();`, "Could not recover jumptable"). Called once, as `func_0x08042a94(4)`, immediately before the block-read loop in the reader; its return value is only logged. Interpreted as an EEPROM-library entry (e.g. identify/configure, argument `4`) — role `HYPOTHESIS`, existence and call site `CONFIRMED_STATIC`. | `ghidra/decompiled.c:1614`, thunk body `:6854-6863`; in `callgraph.json` with no callers/callees recorded (thunk) |
| `FUN_08042aac` (`0x08042aac`) | Indirect-jump thunk (`(*pcRam08042ab4)();`). Called 53 times as `func_0x08042aac(block_index, buf + block_index * 8)` with `block_index` = 0..52 (`sStack_26` post-incremented in lockstep). This is the per-block EEPROM **read**: each call fills exactly 8 bytes. Its non-zero return is only logged (`FUN_08001db4` stub), not treated as fatal. | `ghidra/decompiled.c:1619-1625`, thunk body `:6866-6875` |
| `FUN_08000a8c` (`0x08000a8c`) | Bracket-open around the read: writes the same literal value to two globals 16 bytes apart (`*puRam08000ab4 = uRam08000ab8; puRam08000ab4[4] = uRam08000ab8;`). Called only by `0x0800a198` (`callgraph.json`). Precise purpose unknown (interrupt/DMA handler install is typical around GBA EEPROM DMA) — `HYPOTHESIS`. | `ghidra/decompiled.c:137-143` |
| `FUN_08000ac0` (`0x08000ac0`) | Bracket-close: same shape, second global gets a *different* value (`puRam08000ae8[4] = uRam08000af0;`). Called only by `0x0800a198`, immediately after the 53-block loop, before checksumming. | `ghidra/decompiled.c:148-154` |
| `0x08009168` (external, no `FUN_` body) | **Deserializer/unpacker**: `func_0x08009168(iVar3)` on checksum success. Moves the 424-byte serialized image into the RAM globals (profile array + second struct). Body not in the 160 functions — field-level unpack mapping is therefore inferred, not read (§5). | `ghidra/decompiled.c:1635` (only call site in corpus) |
| `0x08009944` (external, no `FUN_` body) | **Serializer + EEPROM write flush**: `func_0x08009944()` (no arguments shown) called by the name-entry routine right after it writes a new profile into RAM. By symmetry with the reader it must pack RAM → 424-byte image, recompute the §4 checksum, reverse each 8-byte block, and write 53 EEPROM blocks via a counterpart of `0x08042aac`. None of that body is in the corpus — `CONFIRMED_STATIC` that the call is the flush trigger, `HYPOTHESIS` for its internals. | `ghidra/decompiled.c:2071` (only call site in corpus) |

Mapping-method note (applies to all of §3): a caller was counted only when (a) `callgraph.json` lists the edge, or (b) the callee's address appears textually as `func_0x…`/`FUN_…` in the caller's body in `decompiled.c`. Class (b) matters because the trace-guided callgraph under-records edges to non-`FUN_` externals: e.g. `callgraph.json` gives `0x0800f648` no callers and `0x0800a198` no callers, yet `0x0800681c` textually calls both (`func_0x0800a198(0)` at `decompiled.c:1296`, `func_0x0800f648(iStack_3c, &iStack_5c)` at `:1336`). Every chain below states which class proved each edge.

### 3.3 Reader chain (fully traced)

```
0x0800681c (main, entry; no callers)
  └─ func_0x0800a198(0)                      [textual edge, decompiled.c:1296; executed at the top of every outer main-loop iteration]
       ├─ func_0x08042a94(4)                 [library probe/configure]
       ├─ FUN_08022554(0x1a8) → iVar3        [heap alloc, 424 B; FUN_08022554 is the allocator, decompiled.c:2759]
       ├─ FUN_08000a8c()                     [bracket open; callgraph edge]
       ├─ 53 × func_0x08042aac(i, iVar3 + i*8), i = 0..52   [EEPROM block reads → RAM image]
       ├─ FUN_08000ac0()                     [bracket close; callgraph edge]
       ├─ checksum over iVar3 (see §4)
       ├─ pass && param_1==0 → func_0x08009168(iVar3)      [unpack to RAM globals]
       ├─ fail || param_1!=0 → ROM-default copy (below)    [no EEPROM write-back; image is simply not trusted]
       └─ FUN_080224a8(iVar3)                [free; callgraph/textual]
```

Default-copy branch (the "factory reset" path, `decompiled.c:1639-1678`): for each of 4 slots at `slot * 0x60` in the RAM profile array it copies `u16 @+0x00`; `12 × u32 @+0x04…`; `12 × u16 @+0x34…`; `u16 @+0x4C, +0x4E, +0x50, +0x52`; `u8 @+0x54`; `7 × u8 @+0x56…+0x5C` (name). Then for 5 entries at stride `0xC` in a second RAM struct it copies three `u32`-sized fields at `+8…` and three 7-byte arrays. Source pointers are ROM-side literal-pool references (suffix `…a550`/`…a860`/`…a868`… vs destination `…a54c`/`…a85c`/`…a864`… in Ghidra's naming — distinct literal slots, consistent with ROM→RAM copy). This branch is also the ground truth for the RAM struct layout used in §5.

Other callers of the reader's callees (so they are not mistaken for save code): `FUN_08000a8c`/`FUN_08000ac0` have no other callers in `callgraph.json`. `FUN_08022554`/`FUN_080224a8` are the general heap allocator/free used all over the game (e.g. `0x0800322c`, `0x08003488`, title code).

### 3.4 Writer chain (trigger traced; flush body external)

```
0x0800681c (main)
  ├─ func_0x0800ec30(screen)                 [textual, decompiled.c:1334; title/name-entry screen setup — its DMA is VRAM, §3.1]
  ├─ FUN_0800ec1c(screen)                    [no-op stub in corpus]
  └─ func_0x0800f648(screen, &slot_index)    [textual, decompiled.c:1336; callgraph lists no callers — see mapping note]
       │   keyboard/name-entry loop: edits abStack_44[0..6] (character codes, 0x41 = first glyph,
       │   0x00/0x01 = special keys — see FUN_0800efac/FUN_0800f454 glyph logic), confirm with 0x08010490/0x080105d0 polls
       └─ on confirm (iStack_34 == 1 path), writes the RAM profile for slot *piStack_30:
             name bytes → profile +0x56.. (7 B, from abStack_44), +0x55 = 0
             u16 +0x00 = 0;  u16 +0x4C = 1, +0x4E = 1, +0x50 = 1;  u16 +0x52 = 0;  u8 +0x54 = 1
             12 × (u16 +0x34.., u32 +0x04..) = 0
           then func_0x08009944()            [decompiled.c:2056-2071 — the save flush]
```

`FUN_0800f648`'s recorded callees (`callgraph.json`): `FUN_080010e0` (frame wait), `FUN_080014a4` (palette fade — VRAM), `FUN_0800322c`/`FUN_08003488` (allocation-stack push/pop pair used by every screen), `FUN_08005788` (timer/sound struct), `FUN_0800efac`/`FUN_0800f454` (glyph rendering into VRAM via `FUN_08000d14`). None of them touches the save image; the only save-relevant statement in the function is the profile write + `0x08009944` above.

Is `0x08009944` called anywhere else? Corpus-wide textual search: exactly one call site (`decompiled.c:2071`). Therefore, in this corpus, **creating/confirming a profile is the only proven EEPROM write trigger**. Gameplay progress (§3.5) mutates RAM profiles, but no further `0x08009944` call is visible — either the external session functions of §3.5 call it themselves (their bodies are outside the corpus), or progress is flushed at a point the trace did not reach. This is stated as an open question in §6/`save-format.json`, not assumed.

### 3.5 Gameplay caller chains that mutate the in-RAM profile struct

The RAM profile pointer handed to gameplay is `profile_base + slot * 0x60`, where `slot` (`iStack_5c`) is the count of profiles whose name byte `+0x56` is non-zero, computed in `FUN_0800681c` (`while ((iStack_5c < 4 && (*(char *)(… + iStack_5c * 0x60 + 0x56) != '\0')))`). All edges below are textual in `FUN_0800681c` (the external callees have no `FUN_` bodies, so `callgraph.json` cannot contain them). "How mapped" = the exact statement(s) in `FUN_0800681c` that pass or write `slot * 0x60`-relative fields.

| Entry caller (all inside `FUN_0800681c`) | Chain | Trigger context | RAM fields updated (how mapped) |
|---|---|---|---|
| Profile-count / slot select | `FUN_0800681c` → `FUN_08006568` (callgraph edge) → `FUN_08006004`, `FUN_08006308`, `FUN_08000254`/`FUN_08000324` (RNG reseed), `FUN_080014a4` | Title/profile-select screen; loops slots 0–3 test `*(char *)(base + i * 0x60 + 0x56) != 0` (`decompiled.c:1116`) to decide "has profile" | Reads `+0x56` (name[0]/occupied flag) for all 4 slots; writes screen state `param_1 + 0x14`; does not write profile fields |
| Direct progression write-back | `FUN_0800681c` self (no callee) | After a session returns 1 or 3 in the `iStack_58 == 2` branch | `*(short *)(base + slot*0x60 + 0x34 + cur*2) = level` (wraps 0–2), `*(u32 *)(base + slot*0x60 + 4 + cur*4) = 0`, `*(short *)(base + slot*0x60 + 0x52) = cur` (cur wraps 0–11) — `decompiled.c:1470-1490, 806-820 in save_related copy`. This is direct proof that RAM `+0x34` array, `+0x04` array, and `+0x52` are gameplay progression state |
| Session A (puzzle) | 'func_0x0800a9a8(obj, 0 | 1)` → `func_0x0800ad40(obj, &cur, profile_ptr)` → `func_0x0800e25c(obj)' | `iStack_58 == 2` mode; also pre-loop warm-up with `(…, 1)` and a stack buffer instead of the profile · Receives `slot*0x60 + base` as 3rd arg (`decompiled.c:1461`); internal mutations not in corpus (`UNKNOWN`) |
| Session B | `func_0x08029ea8` → `func_0x0802a050` → `func_0x0802affc` → `func_0x0802c4d8(obj, profile_ptr)` | `iStack_58 == 1` mode, loops until `-1` | Receives profile pointer (`decompiled.c:1509`); internal mutations `UNKNOWN` |
| Session C | `func_0x080234f8` → `func_0x08023ba0` → `func_0x08026d3c` → `func_0x08026d9c(obj, profile_ptr)` | `iStack_58 == 0` mode, loops until `-1` | Receives profile pointer (`decompiled.c:1532`); internal mutations `UNKNOWN` |
| Session D | `func_0x08014d88` → `func_0x08015c50` → `func_0x080175a0` → `func_0x0801528c(obj, profile_ptr)` (return becomes next sub-state) | `iStack_58 == 3` mode | Receives profile pointer (`decompiled.c:1557`); internal mutations `UNKNOWN` |
| Mode select | `func_0x08011308` → `func_0x08011420` → `func_0x08012544(obj, &iStack_58)`; and `func_0x08012d7c` → `func_0x08012e98`/`func_0x08012e84` → `func_0x08013770(obj, &slot)` | Chooses `iStack_58` (0–4) and may decrement/reassign `slot` before the session loops | Reads profile fields via globals set from `+0x4C/+0x4E/+0x50/+0x52` and the `+0x34` array copied to `asStack_7c[0..11]` (`decompiled.c:1403-1422`); Session E (`iStack_58 == 4`, `func_0x0802e3dc/0x0802e498/0x0802e9ac`) takes no profile pointer |
| Name entry (writer trigger) | §3.4 | New-profile creation when fewer than 4 profiles have `+0x56 != 0` | See §3.4 field list |

Serialization/deserialization summary: deserialize = `0x0800a198` (read+verify) → `0x08009168` (unpack, external). Serialize+write = `0x08009944` (external), triggered from `0x0800f648`. Checksum compute/verify = inline in `0x0800a198` (verify side proven; the writer must run the identical formula before writing — `HYPOTHESIS` only because its body is absent, but any writer that didn't would produce images its own reader rejects, and the sample verifies).

## 4. Magic Signatures & Checksum / Integrity Algorithm

**Magic signatures: none.** No constant byte string is compared anywhere in the reader (its only validation is the checksum below), and no ASCII/header string exists in the used image: logical `0x000–0x10F` is binary profile data, and the repeated `20 49 50 53 00 59 00 00 00 00` records at `L+0x110…` (§5) are *data defaults* (identical in all 15 records, never tested by code), not a signature. Reporting them as "magic" would be fabrication; `save-format.json` therefore has an empty `magic_signatures` list.

**Checksum — exact algorithm (from `ghidra/decompiled.c:1627-1632`):**

```c
cStack_39 = '\0';
for (uStack_40 = 0; uStack_40 < 0xd3; uStack_40 = uStack_40 + 1) {
  cStack_39 = cStack_39 + *(char *)(uStack_40 * 2 + iVar3);
}
FUN_08001db4(uRam0800a540, cStack_39 + 7U, *(ushort *)(iVar3 + 0x1a6) & 0xff);   // log site
if (((*(ushort *)(iVar3 + 0x1a6) & 0xff) == (ushort)(byte)(cStack_39 + 7U)) && (param_1 == '\0')) { … }
```

In words: view the logical image as 212 little-endian `u16`s. Sum the **low byte only** of `u16[0..210]` (i.e. logical bytes `0x000, 0x002, …, 0x1A4`) modulo 256 (`char` accumulator), add **7**, truncate to a byte. Compare against the low byte of `u16[211]` at logical `0x1A6` (its high byte at `0x1A7` is ignored by the comparison and is `0x00` in the sample). Covered logical range: even bytes of `0x000–0x1A5`; stored at logical `0x1A6` (= raw file `F+0x1A1` after block reversal). No seed other than the `+7`, no complement, no CRC, no XOR — a plain `sum8 + 7`. (`char` signedness is irrelevant modulo 256.)

**Python verification against the real sample** (run in this workspace; logical image = raw file with each 8-byte block reversed):

```text
file=sav-00-f990.sav size=512
RAM image (per-8B reversal) len=424
computed sum8 low-bytes[0..0xd2 stride2]+7 = 0xa3
stored low byte @RAM 0x1a6 = 0xa3 (u16 LE @0x1a6 = 0x00a3)
match=True
raw .sav bytes containing stored: block 0x1a0-0x1a7 = 00a3000000005900 -> reversed 005900000000a300
unused tail 0x1a8-0x1ff all 0xff: True (88 bytes)
identity (no reversal) computed=4a stored_raw@1a6=59 match=False (control)
```

Reproduction (exact code executed):

```python
d = open('saves/sav-00-f990.sav','rb').read()          # 512 bytes
ram = b''.join(d[i:i+8][::-1] for i in range(0, 424, 8))  # logical image
computed = (sum(ram[i*2] for i in range(0xd3)) + 7) & 0xff
stored = ram[0x1a6]
assert computed == stored == 0xa3
```

The control line is the falsification test: without the per-8-byte reversal the same formula yields `0x4A ≠ 0x59`, so the reversal is not cosmetic — it is the on-disk encoding. Conversely the reversal is independently motivated by the reader's 8-byte block structure (`uStack_38 * 8 + iVar3`, 53 iterations) and by the structured content it reveals (§5). **Confidence: `CONFIRMED_VERIFIED`** (formula read from code *and* matched on bytes, with a failing control).

## 5. Complete Field Map Table

Offsets are logical (RAM serialized image, `L+`); convert any byte to raw `.sav` with `F = (L & ~7) | (7 − (L & 7))`. "RAM mirror" gives the `0x60`-byte RAM profile struct offset (numeric base unrecoverable from this corpus — literal-pool sites are cited instead). Writers/readers use `0x08…` addresses; external bodies are marked (ext).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `L+0x000` (rec0 head) | `0x34` | bytes (contains RAM `+0x00` u16 and `+0x04` 12×u32 in RAM domain; exact pack order unproven) | profile slot 0, struct `+0x00…` (base via literal at `0x0800a54c` in `0x0800a198`) | (ext) `0x08009944` pack; `0x0800f648` zeroes RAM equivalents on profile creation | `0x0800a198`→(ext) `0x08009168` | all `0x00` | `HYPOTHESIS` (pack mapping); observed bytes `CONFIRMED_VERIFIED` | Serialized record size `0x44` proven by `0x44` periodicity of the nonzero tails and `4×0x44=0x110` section closure; internal pack order cannot be read because `0x08009168`/`0x08009944` bodies are absent and every byte here is 0 in the only sample |
| `L+0x034` (rec0 tail) | `0x10` | bytes / subfields unknown (see note) | profile slot 0, near RAM `+0x34…+0x5C` region | (ext) `0x08009944`; RAM-side: `0x0800f648`, `0x0800681c` | `0x0800a198`→(ext) `0x08009168`; `0x0800681c`, `0x08006568` RAM-side | `01 00 01 00 01 00 00 80 00 41 00 00 00 00 00 00` | `CONFIRMED_VERIFIED` (bytes); subfield semantics `UNKNOWN` | Nonzero tail at fixed `+0x34` in every `0x44` record. Contains three `01 00` u16-LE-shaped pairs, a `0x80` at `+0x3B`, and — only in rec0 — `0x41` at `+0x3D`. `0x41` is the first glyph code of the name-entry alphabet (`0x0800f648` initialises its cursor to `0x41`), which makes "name/occupied data in the tail" plausible but **not** proven: do not treat `+0x3D` as a confirmed name offset (see fuzzing plan) |
| `L+0x044` (rec1 head) | `0x34` | bytes | profile slot 1, `+0x00…` | as rec0 | as rec0 | all `0x00` | `HYPOTHESIS` | as rec0 |
| `L+0x078` (rec1 tail) | `0x10` | bytes | profile slot 1 tail region | as rec0 | as rec0 | `01 00 01 00 01 00 00 80 00 00 00 00 00 00 00 00` | `CONFIRMED_VERIFIED` (bytes) | as rec0, without the `0x41` byte |
| `L+0x088` (rec2 head) | `0x34` | bytes | profile slot 2, `+0x00…` | as rec0 | as rec0 | all `0x00` | `HYPOTHESIS` | as rec0 |
| `L+0x0BC` (rec2 tail) | `0x10` | bytes | profile slot 2 tail region | as rec0 | as rec0 | `01 00 01 00 01 00 00 80 00 00 00 00 00 00 00 00` | `CONFIRMED_VERIFIED` (bytes) | as rec1 |
| `L+0x0CC` (rec3 head) | `0x34` | bytes | profile slot 3, `+0x00…` | as rec0 | as rec0 | all `0x00` | `HYPOTHESIS` | as rec0 |
| `L+0x100` (rec3 tail) | `0x10` | bytes | profile slot 3 tail region | as rec0 | as rec0 | `01 00 01 00 01 00 00 80 00 00 00 00 00 00 00 00` | `CONFIRMED_VERIFIED` (bytes) | as rec1. Ends exactly at `L+0x110`, closing the profile section |
| `L+0x110` (second section, 15 records) | `0x96` total (`15 × 0x0A`) | bytes per 10-byte record | second RAM struct: 5 entries × `0xC` stride in RAM (`0x0800a198` default-copy), plausibly serialized as 5 × (3 × 10 B) — groupings are `HYPOTHESIS` | (ext) `0x08009944`; defaults copied from ROM in `0x0800a198` fail-branch | `0x0800a198`→(ext) `0x08009168` | every record identical: `20 49 50 53 00 59 00 00 00 00` (ASCII-ish `" IPS\0Y\0\0\0\0"`) | `CONFIRMED_VERIFIED` (bytes/boundaries); semantics `UNKNOWN` | Start `0x110 = 4×0x44` and end `0x1A6` (checksum slot) are forced by the `0x1A8` total, so the section boundary is exact. The 10-byte period is exact (15/15 records identical, Python-verified). The text resembles a truncated/reordered game-title string; no code in the corpus reads or compares it, so no meaning is assigned |
| `L+0x1A6` | 2 (only low byte compared) | u16_le container, effective u8 checksum | none (computed over RAM image `iVar3`) | (ext) `0x08009944` (must recompute; body absent) | `0x0800a198` (verify, `:1628-1632`) | logical `A3 00` (raw `F+0x1A0` block `00 A3 00 00 00 00 59 00` before reversal) | `CONFIRMED_VERIFIED` | §4. High byte (`L+0x1A7`, raw inside same block) is `0x00` and ignored by the `& 0xff` comparison |
| `L+0x1A8` (= raw `F+0x1A8`) | `0x58` (88) | bytes, EEPROM blocks 53–63 | none | nobody in corpus | nobody in corpus | all `0xFF` | `CONFIRMED_VERIFIED` | Never read (reader stops at block 52) and never written; erased EEPROM state |
| RAM `+0x00` (within `0x60` slot) | 2 | u16_le | profile base (literal `0x0800a54c`) + `slot*0x60 + 0x00` | `0x0800f648` writes 0 on creation; `0x0800a198` default-copy | (ext) sessions via `0x0800681c` chains | serialized counterpart not individually identifiable (all-zero region) | `CONFIRMED_STATIC` | RAM layout read directly from `0x0800a198:1640-1647` and `0x0800f648:2061` |
| RAM `+0x04` | `0x30` (12×4) | u32_le ×12 | `slot*0x60 + 0x04` | `0x0800f648` zeroes; `0x0800681c` writes `= 0` at `+4 + cur*4` on progression (§3.5); `0x0800a198` defaults | `0x0800681c` (copies `+0x4C/+0x4E/+0x50`-adjacent state), sessions (ext) | all zero in sample | `CONFIRMED_STATIC` | `0x0800a198:1642-1644`; progression write `decompiled.c:1477` |
| RAM `+0x34` | `0x18` (12×2) | u16_le ×12 | `slot*0x60 + 0x34` | `0x0800f648` zeroes; `0x0800681c` writes level at `+0x34 + cur*2` (wraps 0–2, cur 0–11) | `0x0800681c` copies all 12 to `asStack_7c[]` at session start (`:1404`) | all zero in sample (serialized form not individually identifiable) | `CONFIRMED_STATIC` | Per-level progression array: 12 entries, values cycling 0→1→2→0 per §3.5 progression write-back |
| RAM `+0x4C`, `+0x4E`, `+0x50` | 2 each | u16_le | `slot*0x60 + 0x4C/4E/50` | `0x0800f648` writes 1,1,1 on creation; `0x0800a198` defaults | `0x0800681c` loads them into globals before sessions (`:1410-1420`) | candidate serialized counterparts are the three `01 00` pairs in each record tail (`L+rec*0x44+0x34…`) — mapping `HYPOTHESIS` | `CONFIRMED_STATIC` (RAM side) | Values (1,1,1) match the sample's tail pattern in count and value, which is suggestive, but the pack offset is unproven because the packer body is absent |
| RAM `+0x52` | 2 | u16_le (index 0–11) | `slot*0x60 + 0x52` | `0x0800f648` writes 0; `0x0800681c` writes current index `cur` (`:1490`); `0x0800a198` defaults | `0x0800681c` reads as `asStack_7c[cur]` selector (`:1406-1407`) | zero in sample | `CONFIRMED_STATIC` | "Current level/category index" into the `+0x34` array |
| RAM `+0x54` | 1 | u8 flag | `slot*0x60 + 0x54` | `0x0800f648` writes 1; `0x0800a198` defaults | unknown reader in corpus | — | `CONFIRMED_STATIC` | Written on profile creation; no traced reader (may be read by ext sessions) |
| RAM `+0x55` | 1 | u8 | `slot*0x60 + 0x55` | `0x0800f648` writes 0 | `0x0800f648` (name-match compare path reads `+0x56…`, not `+0x55`) | — | `CONFIRMED_STATIC` | Likely name-field padding/terminator area; not copied by `0x0800a198` default path (which copies `+0x54` then `+0x56…`), so possibly not persisted — `HYPOTHESIS` |
| RAM `+0x56` | 7 | bytes (custom glyph codes, `0x41` = first letter; `0x00` = empty) | `slot*0x60 + 0x56` | `0x0800f648` (from name-entry `abStack_44`, max 6 glyphs + terminator); `0x0800a198` defaults | `0x0800681c` (profile-exists count, `:1319`), `0x08006568` (has-profile scan, `:1116`), `0x0800f648` (duplicate-name compare vs `+0x56` of other slots, `:2083-2087`) | rec0's `0x41` byte in the serialized tail is a candidate counterpart (`HYPOTHESIS`); RAM-side glyph encoding is `CONFIRMED_STATIC` from `0x0800efac`/`0x0800f648` ranges (`0x41–0x5A` letters via ±9 row steps, `0x00/0x01` special) | `CONFIRMED_STATIC` (RAM); serialized mapping `HYPOTHESIS` | First byte doubles as "slot occupied" flag (zero = empty slot) in two independent readers |

Note on the tail subfields (`L+rec*0x44+0x34…+0x43`): with one near-blank sample, any finer split (e.g. calling `+0x3B`'s `0x80` a flag byte, or `+0x3D` the name) would be guessing from a single data point. They are therefore mapped as one 16-byte tail field here, with the two candidate correspondences (three `01 00` pairs ↔ RAM `+0x4C/+0x4E/+0x50`; `0x41` ↔ glyph-coded name) recorded as hypotheses to be settled by §6, and mirrored that way in `save-format.json`.

## 6. Save Fuzzing & Counterfactual Verification Plan

General rules for every test below. (1) Work in the **logical** domain: decode `ram = per-8-byte-reverse(raw[0:424])`, mutate logical bytes, recompute the checksum, re-encode `raw[0:424] = per-8-byte-reverse(ram)`, keep `raw[424:512] = 0xFF`. (2) Checksum repair is: `ram[0x1A6] = (sum(ram[i*2] for i in range(0xD3)) + 7) & 0xFF` (leave `ram[0x1A7]` at 0). Note the trap: mutating a byte at an **odd** logical offset does *not* change the checksum (only even offsets are summed), so "no repair needed" cases below are real predictions, not sloppiness. (3) Reload procedure: write the mutated `.sav`, cold-boot from `sav-00-pre.ss` (frame 1), let the game pass the frame-990 point matching `sav-00-post.ss`, and compare profile-select screen, RAM profile array (slot `× 0x60` fields known from §5), and whether a subsequent legitimate profile creation rewrites the image (which would expose the writer's byte layout directly). (4) Always run the unmutated verified image as control: it must load (checksum `0xA3`).

| # | Mutation (logical offsets) | Checksum repair | Predicted observable effect | What it proves/refutes |
|---|---|---|---|---|
| 1 | Flip one bit at `L+0x000` (even, covered), no repair | none | Reader must reject: profiles reset to ROM defaults (default names/flags appear, `0x08009168` not called). If it still loads, the checksum domain is wrong | Checksum coverage & the fail-branch (§3.3) |
| 2 | Same flip at `L+0x000`, with repair | recompute & store at `L+0x1A6` | Must load again (control for #1). Any gameplay difference vs control isolates the mutated field (expected: none visible if head fields are scores, check RAM slot0 `+0x00/+0x04…`) | Repair procedure correctness |
| 3 | Flip one bit at `L+0x001` (**odd**, uncovered) | none needed (checksum unchanged — verify in Python first) | Must load exactly as control. If the game instead resets, the "low-byte-only" reading of the checksum loop is wrong | Stride-2/low-byte-only checksum semantics |
| 4 | Set `L+0x1A7` (checksum high byte) to `0xFF` | none (byte ignored by `& 0xFF`) | Must load as control | High byte is truly ignored, stored_size semantics |
| 5 | Zero the tail `01 00` pairs one at a time: `L+0x034`, `L+0x036`, `L+0x038` in rec0 (offsets `+0x44` for rec1, etc.) | repair (all are even offsets) | Watch RAM `+0x4C/+0x4E/+0x50` after load. A 1:1 movement confirms the hypothesized tail→RAM mapping; no movement refutes it | Pack mapping hypothesis (§5) |
| 6 | Clear `L+0x03B` (`0x80`) in rec0; separately set it in an empty-looking tail position of rec1 | repair (even? `0x3B` is odd — **no repair needed**; verify) | If a profile appears/disappears or a mode unlocks on the select screen, `+0x3B` is a flag (candidate: RAM `+0x54`'s serialized form). No effect → it is a bit inside a larger field | Tail flag semantics |
| 7 | Change rec0 `L+0x03D` from `0x41` to `0x42`, then to `0x00` | repair (`0x3D` odd — no repair needed; verify) | If the displayed profile name/glyph changes (`0x42` = next glyph) or the slot becomes "empty" at `0x00`, `+0x3D` is name data (candidate RAM `+0x56`). No change → `0x41` is unrelated (e.g. a counter that happens to be 0x41) | Name location in serialized image — the single most valuable test in this plan |
| 8 | Write glyph codes `0x41 0x42 0x43` over `L+0x03D…` region bytes (and, in a second run, over a shifted window `+0x3C…`/`+0x3E…`) | repair as computed | Name on profile-select reads "ABC"-equivalents only for the correct window/alignment | Exact name offset & glyph encoding in serialized domain |
| 9 | Set one second-section byte, e.g. `L+0x110` (`0x20`→`0x21`), in **one** of the 15 records only | repair (even offset) | If exactly one menu/riddle/title entry changes, records are independent entries; if nothing changes or the image is rejected for non-checksum reasons, the section is decorative/default data | Second-section independence & semantics |
| 10 | Replace all 15 second-section records with `0x00` | repair | Boot behaviour: if the game still loads profiles, the section is non-essential data; if a specific screen breaks/empties, it feeds that screen (then bisect by record, tests #9 per record) | Second-section consumer |
| 11 | Increment the three progression candidates in RAM domain indirectly: mutate serialized bytes that tests #5 identified, set `+0x34`-array candidate values to `1`/`2` | repair | Profile-select/session screens should show level state cycling matching `0x0800681c`'s 0→1→2→0 progression; RAM `+0x52` candidate selects which entry | Progression field semantics |
| 12 | Truncate/corrupt: write `0x00` over raw blocks 53–63 (`F+0x1A8–0x1FF`, currently `0xFF`) | n/a (outside image) | Must load identically to control — proves the region is truly unused | Unused-tail claim (§2) |
| 13 | Byte-swap a whole 8-byte block on disk **without** reversing (simulating a naive editor that edits raw offsets directly) | raw-domain only | Must fail checksum / load defaults — demonstrates why raw-offset editing is invalid and validates the block-reversal model end-to-end | Encoding model (§4 control, at file level) |
| 14 | After any successful mutated load, create a new profile in-game (name entry → `0x08009944`) and dump the resulting `.sav` | n/a (game-generated) | Decode with the §4 transform: the new image must verify under the same checksum, and diffing it against the pre-creation image reveals the writer's exact pack layout (which logical bytes the writer touches for name/flags) | Writer layout — settles every `HYPOTHESIS` pack mapping in §5 without needing the writer's code |

Predictions that would falsify this report's core: test 1 loading normally, test 3 being rejected, or test 14's game-written image failing the §4 formula under the per-8-byte reversal. Any of those would mean the reader analysis is wrong, not merely incomplete.
