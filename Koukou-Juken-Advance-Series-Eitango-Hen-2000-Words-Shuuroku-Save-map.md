> **[← Back to Koukou Juken Advance Series Eitango Hen - 2000 Words Shuuroku](Koukou-Juken-Advance-Series-Eitango-Hen-2000-Words-Shuuroku)** · **[Save Data Index](Save-Data)** · Release Key: `A52J-r0-f6f06dd3e06b749b` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/koukou-juken-advance-series-eitango-hen-2000-words-shuuroku/koukou-juken-advance-series-eitango-hen-2000-words-shuuroku.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/koukou-juken-advance-series-eitango-hen-2000-words-shuuroku/save-format.json) (`gbakit-save-research/1`).

# SAVE-FORMAT-REPORT — Koukou Juken Advance Series Eitango Hen - 2000 Words Shuuroku (Japan)

Release key `A52J-r0-f6f06dd3e06b749b` · Game code `A52J` · ROM SHA-256 `f6f06dd3e06b749b0a3f47334c04e1f87a64b69ecadee8945173fbfb9b9083c4`

Clean-room: every claim below derives only from `saves/`, `ghidra/decompiled.c`, `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, `PACKET.md`, and standard GBA hardware addresses. No third-party game data was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven (code + bytes agreeing):

- Save media is SRAM at `0x0E000000`, 32,768 bytes (256K). Only two functions in the 57-function corpus touch `0x0E000000`: FUN_08000484 writer and FUN_08000584 reader. SDK tag in `PACKET.md`: `SRAM_V112`.
- No Flash command sequence (`0x5555`/`0x2AAA`), no EEPROM/DMA3 (`0x0D000000`, `0x040000D4`) anywhere in the corpus. Search of `ghidra/decompiled.c` returned zero hits for those patterns.
- The writer stamps a constant into dword 0 of the RAM struct before flushing, and the reader compares dword 0 against a constant after loading. The only non-zero dword in the populated save is `e4 2b 51 6e` at offset 0.
- `saves/cap-00-future-0.sav` is fully erased (`0xFF` × 32,768). `saves/cap-01-future-1.sav` differs in exactly one contiguous span `0x0000–0x477F` plus a 12-byte island at `0x4890–0x489B`.

Open / not proven:

- All `_DAT_080005xx`/`_DAT_080006xx` literal-pool values are unresolved symbolic names in the decompilation. The RAM struct base address, the exact copy length, and the exact magic constant were never read as numbers.
- The payload `0x0004–0x477F` is all `0x00` in the only populated sample. Its internal field layout is therefore unmapped.
- No checksum routine was found, and no standard checksum matches the stored bytes. A checksum outside the traced corpus cannot be excluded.
- Neither seed function has any caller in `ghidra/callgraph.json` or `ghidra/decompiled.c`. Trigger context is unknown.
- `states/` is empty. No reload or fuzz prediction has been executed.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media | SRAM 256K, `0x0E000000` | `0xe000000` literal in `FUN_08000484` and `FUN_08000584`; `PACKET.md` §1 |
| Total size | 32,768 bytes | Both `.sav` files are 32,768 bytes |
| Erased fill | `0xFF` | `cap-00` is 100% `0xFF` (Python `Counter`) |
| SDK tag | `SRAM_V112@4385852` | `PACKET.md` §1 |
| Slots / copies | 1 primary at offset 0 | No second populated copy; `0x4780–0x7FFF` is `0xFF` in `cap-01` |
| Inferred image size | `0x4780` (18,304) bytes | Diff boundary below; code reference below |
| Backup / mirror | None found | Upper half entirely `0xFF` |
| Generation / sequence counter | None observed | Only non-zero dword in `cap-01` is offset 0 |
| Selection rule | Read offset 0; check dword 0 | `FUN_08000584` |

Geometry derivation. Python diff of the two real files (script in §4):

```
diff ranges: [('0x0', '0x477f'), ('0x4890', '0x489b')] count 18316
```

The written span ends exactly at `0x4780`. Both seed functions independently reference that offset in the RAM struct: the writer sets `puVar2[1] = puVar1 + 0x11e0` (decompiled.c:34) and the reader sets `puVar4 = (ushort *)(piVar1 + 0x11e0)` (decompiled.c:79). `piVar1`/`puVar1` are `int *`, so `+0x11e0` words is `+0x4780` bytes. That the flush length (`_DAT_08000580` / `_DAT_08000660`) equals `0x4780` is an inference from the byte boundary plus this code reference — labelled `HYPOTHESIS` wherever it matters, because the literal length itself is unresolved.

The 12 zero bytes at `0x4890–0x489B` sit inside otherwise untouched `0xFF` SRAM. No traced function writes there. It is recorded as an anomaly, not as a slot: 12 bytes cannot be a copy of an 18 KB image, and there is no header, magic, or reader reference for it.

Redundancy verdict: single-copy save. If the one copy fails its dword-0 check, the reader initialises defaults in RAM (see §3). There is no fallback copy to select.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 How callers were mapped

Two sources were cross-checked, and they disagree — this is stated plainly:

- `ghidra/callgraph.json` (57 keys) records **no callers and no callees** for either seed: `"0x08000484": {"callers": [], "callees": []}`, same for `0x08000584`. Its only edges are in unrelated clusters (e.g. `0x08012a48 → 0x08010bac/0x08010c3c`, the `0x08014xxx` audio cluster).
- `ghidra/decompiled.c` bodies use Ghidra's unresolved-call spelling `func_0x080xxxxx`, which a regex extraction (`(?:func_|FUN_)(0x080[0-9a-f]+)`) maps to the same addresses as the `FUN_080xxxxx` definitions. All chains below come from the bodies, not the callgraph.

Both seeds end in `(*UNRECOVERED_JUMPTABLE)(...)` — a tail dispatch Ghidra could not recover. They are reached from an unrecovered jump/state table. **No entry caller exists in this corpus for either seed.** Any menu/boot trigger named below is a hypothesis.

The remaining 50 functions were classified to prove they are not save code: `0x080109e4–0x08010d0c` display/OAM setup (`0x06000000`, `0x05000000` writes), `0x08012a48` background setup, `0x08013374–0x08013438` text/script rendering, `0x080138f4–0x08015670` the M4A-style audio cluster (constants `0xB600`, `0x96`, `0x50`-stride channel structs), `0x08015b38` SWI `0x0B` (CpuSet), `0x08015b3c` SWI `0x05` (VBlankIntrWait), `0x08015d14` integer division. None touches `0x0E000000`.

### 3.2 Low-level SRAM drivers

| Function | Role | Proof |
|---|---|---|
| `FUN_08015bcc` | SRAM write byte-copy | Sets `*_DAT_08015c04 & mask \| 3` (WAITCNT `0x04000204` SRAM-wait pattern), then `while (param_3 = param_3 + -1, param_3 != -1) *param_2 = *param_1;` byte loop — mandatory on the 8-bit SRAM bus |
| `FUN_08015b68` | SRAM read | Same WAITCNT prologue, stack buffer, calls `FUN_08015ce4(param_1, param_2, param_3, stack+1)`; direction fixed by its call site `func_0x08015b68(0xe000000, RAM, len)` |
| `FUN_08015c3c` | Verify-after-write | Identical prologue to the reader; called as `func_0x08015c3c(RAM, 0xe000000, len)` and its return value drives the writer's tail dispatch |
| `FUN_08015ce4` | Shared copy/compare core | Unrecovered jump-table stub; called by both read and verify with `(src, dst, len, stack_buf)`. Internals not recoverable here |

These match the Nintendo AGB SRAM SDK shape (`WriteSram` / `ReadSram` / `VerifySram` under `SRAM_V112`), but that naming is an identification by structure — the corpus contains no symbol names.

### 3.3 Writer: FUN_08000484

Chain: `FUN_08000484 → FUN_08014d90 → FUN_08015bcc → FUN_08015c3c → FUN_08014ddc → UNRECOVERED_JUMPTABLE(verify_result)`.

How it mutates the RAM struct before flushing (decompiled.c:15-45):

1. `func_0x08014d90()` — pre-write helper (see §3.5 caveat).
2. `*puVar1 = _DAT_0800057c` — stamps dword 0 of the struct (base `puVar1 = _DAT_08000534`) with a literal-pool constant. This is the magic write.
3. `*(base + _DAT_08000538) = *_DAT_0800053c` and `*(base + _DAT_08000540) = *_DAT_08000544` — two further field stores; numeric offsets unresolved.
4. A series of stores through a second pointer `puVar2 = _DAT_08000548` referencing `base`, `base + _DAT_08000564`, `base + _DAT_08000564 + 0x3c`, and `base + 0x4780` (word `0x11e0`). Whether `puVar2` is part of the save struct or a separate descriptor list cannot be resolved.
5. `func_0x08015bcc(_DAT_08000534, 0xe000000, _DAT_08000580)` — byte-copy RAM → SRAM.
6. `uVar4 = func_0x08015c3c(puVar1, 0xe000000, uVar4)` — verify; result passed to the tail dispatch.
7. `func_0x08014ddc()` — post-write helper.

### 3.4 Reader: FUN_08000584

Chain: `FUN_08000584 → FUN_08015b68 → FUN_08015ce4`, then tail dispatch.

How it mutates the RAM struct after loading (decompiled.c:69-120):

1. `func_0x08015b68(0xe000000, _DAT_0800065c, _DAT_08000660)` — SRAM → RAM.
2. `if (*piVar1 != _DAT_08000664)` — dword-0 validity check. On mismatch (fresh/corrupt): a 68-iteration loop (`iVar6 = 0x43` down to `0`) ORs `_DAT_08000670` into `u16` entries at `RAM+0x4780` and at `RAM+_DAT_08000674` — default flag arrays. Note `0x4780` is exactly the inferred end of the persisted image, so these may be RAM-only state re-derived at load.
3. On either path it then copies fields out: `*_DAT_08000678 = *(base + _DAT_0800067c)`, `*_DAT_08000680 = *(base + _DAT_0800067c - 4)`, and further descriptor stores through `piVar2 = _DAT_08000668` referencing `base+4`, `base+_DAT_08000698`, `base+_DAT_08000698+0x3c`, `base+0x4780`.
4. `(*UNRECOVERED_JUMPTABLE)(0)`.

### 3.5 Shared helpers — honesty caveat

`FUN_08014d90` and `FUN_08014ddc` bracket the writer's SRAM access, but both are also called from the audio cluster (`FUN_08014ca4`, `FUN_08014c00`) and manipulate `0xB600` constants and a ±10 counter. They are **not** proven save logic; they may be sound/system guards quiescing audio around SRAM access, or trace artefacts. They are listed in `save-format.json` with that caveat and no stronger claim.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic

- Offset `0`, size 4, bytes `e4 2b 51 6e`, LE value `0x6E512BE4`. No ASCII content.
- In code: writer stamps `*base = _DAT_0800057c` (decompiled.c:36); reader tests `*base != _DAT_08000664` (decompiled.c:72).
- In bytes: dword 0 is the **only** non-zero dword in `cap-01`.
- Confidence `CONFIRMED_STATIC`: the stamp/check pattern at offset 0 is proven in code and the value is observed in the save, but the two literal-pool constants are unresolved, so their equality with each other and with `0x6E512BE4` is inferred, not read.

### Checksum: none found

No arithmetic loop over the save payload exists in any of the 57 decompiled functions. The only candidate stored value, dword 0, behaves as a constant (stamped from a literal, compared to a literal) — not as a computed value. Python verification against the real file:

```
$ python3 /tmp/verify.py
saves/cap-00-future-0.sav 32768 2d864c0b789a43214eee8524d3182075125e5ca2cd527f3582ec87ffd94076bc [(255, 32768)]
saves/cap-01-future-1.sav 32768 2c34f8b2240f5931f000aa8f81ba8fcae486ed99be3a3eccaa16c9c3704b7377 [(0, 18312), (255, 14452), (228, 1)]
diff ranges: [('0x0', '0x477f'), ('0x4890', '0x489b')] count 18316
dword0 LE=0x6e512be4 BE=0xe42b516e
over 0x04..0x4780: sum16=0x0000 xor8=0x00 crc32=0x8d7fbee4
payload 0x04..0x4780 all zero: True tail 0x4780.. all FF except island: {255}
island 0x4890..0x489c: 000000000000000000000000
```

Full candidate table over `0x04..0x4780` (all-zero, 18,300 bytes): sum8 `0x00`, sum16 `0x0000`, sum32 `0x00000000`, xor8 `0x00`, xor32-LE `0x00000000`, CRC32 `0x8d7fbee4`, Adler-32 `0x477c0001`, CRC16-Modbus `0xc154`, CRC16-CCITT `0x6d25`. None equals stored `0x6e512be4`. Over the whole file and other plausible ranges the result is the same: no match. Because the covered payload is all zero, any unseeded sum/XOR checksum would have to be `0` — dword 0 is not, which independently supports the constant-magic reading.

Verdict: integrity = dword-0 magic check plus the writer's read-back verify (`FUN_08015c3c`). No data checksum is evidenced. Confidence `UNKNOWN` for the negative claim beyond this corpus.

## 5. Complete Field Map Table

RAM Mirror Addr is `null` throughout: the struct base literals `_DAT_08000534` / `_DAT_0800065c` are unresolved, and inventing an `0x02xxxxxx` address would be fabrication.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` | 4 | `u32_le` | null (unresolved `_DAT_08000534`) | `0x08000484` | `0x08000584` | `cap-00`: `FF FF FF FF`; `cap-01`: `E4 2B 51 6E` (`0x6E512BE4`) | `CONFIRMED_STATIC` | Writer: `*puVar1 = _DAT_0800057c` before `FUN_08015bcc` flush. Reader: `if (*piVar1 != _DAT_08000664)` gates default-init. Only non-zero dword in `cap-01` |
| `0x0004` | 18,296 | `bytes` | null | `0x08000484` (bulk) | `0x08000584` (bulk) | `cap-01`: all `0x00`; `cap-00`: all `0xFF` | `UNKNOWN` | Bulk-copied by `FUN_08015bcc`/`FUN_08015b68` as part of the inferred `0x4780` image. No sub-field can be anchored: every byte is `0x00` and all struct offsets in code are unresolved `_DAT_` values |
| `0x4780` | 14,464 | `bytes` | null | none in corpus | none in corpus | `cap-01`: all `0xFF` except `0x4890–0x489B` = `0x00` | `CONFIRMED_VERIFIED` | Never written by the traced writer (stays erased). The 12-byte zero island at `0x4890` is unexplained by any traced function |
| RAM `+0x4780` (file persistence unproven) | 136 (68×`u16`) | `bitflags` | null (base unresolved) | `0x08000584` (RAM-only defaulting) | none | At file `0x4780`: `0xFF` (not written) | `HYPOTHESIS` | Reader on magic mismatch: `puVar4 = (ushort *)(piVar1 + 0x11e0)`, 68 iterations ORing `_DAT_08000670`, paired with a second array at `RAM+_DAT_08000674`. If flush length is `0x4780`, this is RAM-only state just past the image |

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` states exist (`states/` is empty), so each test needs a fresh emulator capture paired with the mutated `.sav`. "Checksum repair" is `none` throughout unless a test proves otherwise — that is itself a testable prediction.

| # | Offset | Mutation | Checksum repair | Predicted observable |
|---|---|---|---|---|
| 1 | `0x0000`, 1 byte | `E4 → E5` in dword 0 of `cap-01` | None | Reload takes the `*base != _DAT_08000664` branch in `FUN_08000584`: defaults initialised (68× `u16` OR at RAM+`0x4780`), progress/settings reset. If it loads normally, the magic model is falsified |
| 2 | `0x0000`, 4 bytes | Zero dword 0 entirely | None | Same default-init prediction as #1, stronger signal; distinguishes "any wrong magic" from "one-bit sensitivity" |
| 3 | `0x0004`, 1 byte | `0x00 → 0x01` | None | Watch RAM struct base+4 and any UI/progress change. Localises the first payload field, or shows the byte is padding/not loaded on this path. Repeat as a sweep `0x0004–0x0010` |
| 4 | `0x477C`, 4 bytes | Write `01 02 03 04` at the top edge of the inferred image | None | If values appear in RAM / affect behaviour, the `0x4780` length is confirmed at its top edge |
| 5 | `0x4780`, 4 bytes | Write `01 02 03 04` just past the inferred image | None | Predicted ignored or overwritten by the reader's default OR-loop. If persisted and effective, the true copy length exceeds `0x4780` and §2/§5 must be revised |
| 6 | `0x4890`, 12 bytes | (a) Restore island to `0xFF`; (b) separately set `0x4890 = 0x01` | None | No change in either direction supports emulator/write artefact. Any change implies a second small SRAM record outside the traced corpus — then hunt its reader outside the 57 functions |
| 7 | whole slot | Boot with all-`0xFF` SRAM (= `cap-00` bytes) | None | Baseline: magic-mismatch branch, fresh defaults. `PACKET.md` cold-reload probe already shows `cap-01` is preserved on load (`save_preserved_on_load: true`, `reverted_to_blank_boot: false`); the blank case is the counterfactual |
| 8 | `0x0000` | Write a random dword, boot, then trigger an in-game save and re-dump SRAM | None | If the game re-stamps offset 0 to `E4 2B 51 6E`, the writer's constant stamp (`*puVar1 = _DAT_0800057c`) is verified end-to-end and the magic value is confirmed, upgrading it to `CONFIRMED_VERIFIED` |

### Open questions

1. Numeric values of every `_DAT_` literal in both seeds: RAM base, copy length, magic constants, OR-default value, second default-array offset. This single gap caps overall confidence at MEDIUM.
2. Internal layout of `0x0004–0x477F`: needs a save with real gameplay progress (non-zero payload).
3. Entry callers / trigger states for `FUN_08000484` and `FUN_08000584` (unrecovered jump tables; zero callers in both graph sources).
4. Existence of any checksum outside the traced 57 functions.
5. Origin of the 12 zero bytes at `0x4890–0x489B`.
6. True role of `FUN_08014d90`/`FUN_08014ddc` on the save path (shared with the audio cluster).
7. Whether the RAM array at `+0x4780` is persisted or RAM-only.

*Machine-readable companion: `save-format.json` (schema `gbakit-save-research/1`).*
