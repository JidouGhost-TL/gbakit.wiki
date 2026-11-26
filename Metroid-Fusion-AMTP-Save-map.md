> **[← Back to Metroid Fusion](Metroid-Fusion-AMTP)** · **[Save Data Index](Save-Data)** · Release Key: `AMTP-r0-a024ef6fa8ff1944` · Confidence: `LOW`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/metroid-fusion-amtp/metroid-fusion-amtp.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/metroid-fusion-amtp/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report — Metroid Fusion (Europe) (En,Fr,De,Es,It)

- **Release key:** `AMTP-r0-a024ef6fa8ff1944`
- **Game code / header family:** `AMTP` / `AMT`
- **ROM SHA-256:** `a024ef6fa8ff19444bc6c31a714eb6cab44464b39227fcd434e409fca1cd8198`
- **Engine / SDK community:** `comm-047`
- **Save media:** SRAM 256K (32,768 bytes), fill byte `0xFF`
- **Samples analyzed:** `saves/cap-00-future-0.sav` (sha256 `517a9f04…9aa8e`), `saves/cap-01-future-1.sav` (sha256 `c16519af…10248`) — a sequential pair of checkpoint captures from the same cartridge instance.

All findings below are derived **only** from these `.sav` bytes, `ghidra/decompiled.c`, `ghidra/callgraph.json`, `ghidra/save_related_functions.c`, and standard GBA hardware facts (SRAM/Flash `0x0E000000`, EEPROM `0x0D000000` via DMA3 `0x040000D4`, EWRAM `0x02000000`, IWRAM `0x03000000`, WAITCNT `0x04000204`). No third-party game-specific documentation was consulted.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM-LOW.**

What is proven (CONFIRMED_VERIFIED, matched against both static code *and* real `.sav` bytes):

- The cartridge uses battery-backed **SRAM, 32,768 bytes**, accessed by raw byte-copy (no Flash sector-erase commands, no EEPROM DMA3 serial bitstream observed anywhere in the traced functions — consistent with plain SRAM, not Flash/EEPROM).
- A 32-byte **header/version block** is present **twice**, byte-identical, at offset `0x0000` and offset `0x7100`, in *both* samples. It decodes to a 4-byte opaque constant, an ASCII tag `VF01`, two flag/version bytes, and a 20-byte ASCII build string `AGBMetroid_USVerE004`.
- A 128-byte block at `0x7040–0x70BF`, sandwiched between the two header copies, is **blank (all `0x00`)** in the first capture and **populated** in the second capture with a literal ASCII tag-delimited record: `...STARTKEYLANGUAGE` + 1 payload byte (`0x02`) + `ENDKEY_LANGUAGE_` + zero padding. This is the *only* region that differs between the two samples (39 bytes changed, all inside `0x7040–0x7066`).
- The GBA hardware-level SRAM write driver cluster (`FUN_08004bf0`/`FUN_08004c54`/`FUN_08004cc4`/`FUN_08004d28`) is identified and traced: raw byte-copy to/from `0x0E000000`, wrapped in a write-then-read-back-verify retry loop (3 attempts).

What remains open (HYPOTHESIS / UNKNOWN):

- The **exact meaning** of the `0x02` byte sandwiched inside the `STARTKEYLANGUAGE…ENDKEY_LANGUAGE_` tag (plausibly a language-selection index, given the title region `En,Fr,De,Es,It`) is a **hypothesis only** — we have a single non-blank sample, so we cannot cross-validate the value against a different language selection.
- The decompiled self-validating checksum writer/reader pair (`FUN_0807eebc` / `FUN_0807f078`) does **not** match the byte layout actually observed at `0x7040` in `cap-01-future-1.sav` (proven below in §4 by a failed invariant check). So the true checksum/integrity mechanism protecting the observed `STARTKEYLANGUAGE` block, if any, is **UNKNOWN**.
- The opaque 4-byte constant at the start of each header copy (`BE D7 A9 B9`) is static across both samples; its purpose (fixed build-time magic vs. some other constant) is **UNKNOWN**.
- Whether the 32KB SRAM image holds additional slots/fields that simply weren't touched by these two early checkpoints is **UNKNOWN** — only 3 of 32,768 bytes-worth of ranges are non-blank in either sample.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media type | SRAM, mapped at `0x0E000000` | No Flash command sequences (`0x5555`/`0x2AAA` bank-select writes) or EEPROM DMA3 (`0x040000D4`) bitstream code found anywhere in the 88 traced functions; all save I/O is plain pointer/byte-copy loops (`FUN_08004c54`, `FUN_08004cc4`) targeting `0xe000000` literal immediates. |
| Total size | 32,768 bytes (`0x8000`) | `.sav` file size; also the literal size constant `0x8000` passed to `FUN_08004c54(uVar1, 0xe000000, 0x8000)` inside `FUN_08000c60`. |
| SDK save tag | none detected | No `AGB_SRAM`/known linker-symbol strings found; decompiled functions are address-only (`FUN_0xxxxxxxx`), candidate-only Ghidra output. |
| Active (non-`0xFF`) ranges | `0x0000–0x001F` (32B), `0x7040–0x70BF` (128B), `0x7100–0x711F` (32B) | `saves/hexdump_and_diffs.txt`, confirmed independently via Python (§4). |
| Header redundancy | 2 byte-identical 32-byte copies, at `0x0000` and `0x7100` | Verified in Python: `data[0:0x20] == data[0x7100:0x7120]` is `True` for both samples. |
| Mutable record geometry | One 128-byte block (`0x7040–0x70BF`) physically located **between** the two header copies | Observed directly; not asserted from code, since no traced writer could be matched to this exact offset (see §3–4). |
| Generation / sequence counters | None observed | The only non-blank, non-header bytes found are the ASCII tag block; no monotonic counter field identified in either sample. |
| Selection rule | Unknown | No boot-time code in the traced set reads offset `0x0000` vs `0x7100` and chooses between them; `FUN_0807ef28` validates **three** 128-byte candidate slots via 'FUN_0807f078(0 · 1 · 2)`, but none of those candidate slot base addresses could be statically resolved to `0x7040`/`0x0000`/`0x7100' (see §3). |

**Working geometry hypothesis (not proven):** the two identical 32-byte blocks at `0x0000` and `0x7100` behave as a start/end "bracket" pair framing one logical ~28.4 KB record (common anti-corruption idiom: either copy can be used to locate/validate the record even if the payload between them is damaged). This is **consistent with**, but not proven by, the evidence — we have no code that reads both copies and compares them.

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses are ROM addresses (`0x08xxxxxx`); all are flagged `mode=thumb candidate only` by Ghidra and contain `UNRECOVERED_JUMPTABLE` tail-call warnings, meaning the **end of every function's control flow (and sometimes its true callers) is not fully statically recoverable**. This caveat applies to every claim in this section.

### 3.1 Low-level hardware I/O driver cluster (confirmed via `ghidra/decompiled.c`)

| Addr | Role | Decompiled behavior | Called by |
|---|---|---|---|
| `0x08004bf0` | SRAM-adjacent wait-state setup + dispatch | `*_DAT_08004c1c = *_DAT_08004c1c & mask \| 3;` — a read-modify-write of a hardware control register with the low 2 bits forced to `3` (the canonical "set wait-state field to its maximum/slowest value" bit pattern used for `WAITCNT`-class registers at `0x04000204`), followed by a 16-bit copy loop and a tail-call into an unresolved `func_0x080a3a94`. | `FUN_0807fae0` |
| `0x08004c54` | **Raw byte-copy driver (write path)** | `for (n = param_3; n != 0; n--) *param_2++ = *param_1++;` after the same `& mask \| 3` register fixup. Called as `FUN_08004c54(src, 0xe000000, 0x8000)` — i.e. copies a full 32KB RAM mirror into SRAM at `0x0E000000`. | `FUN_08004d28` (and directly by `FUN_08000c60` for the full-save flush) |
| `0x08004cc4` | **Raw byte-copy driver (verify/read-back path)** | Structurally identical shape to `08004c54` (same register fixup + copy pattern) but operating with its own distinct `_DAT_08004cf*` globals and returning a status value used by the caller as a pass/fail flag. | `FUN_08004d28` |
| `0x08004d28` | **Write-then-verify retry wrapper** | `for (i = 0; i < 3; i++) { FUN_08004c54(...); r = FUN_08004cc4(...); if (r == 0) break; }` — classic "write, read back, retry up to 3×" SRAM-robustness pattern. | `FUN_0807fae0`, `0x080045a8`, `0x0807fdb0` (reused generically for non-save DMA buffer copies too — see caveat below) |

**Caveat:** `FUN_08004d28`/`FUN_08002fec` are also called from clearly non-save, graphics/OAM-transfer code paths (`FUN_080045a8`, `FUN_0807fb84` with transfer sizes `0x1200` matching tile/OBJ data, not save records). These are **generic DMA/copy utility functions reused by multiple subsystems**, not save-dedicated. Only the specific call sites with destination `0xe000000` are save-relevant.

### 3.2 Save-subsystem wrapper layer

| Addr | Role | Decompiled behavior | Callers (from `ghidra/callgraph.json`) |
|---|---|---|---|
| `0x08000c60` | **Full-save flush** (entire 32KB) | Enqueues a DMA job (`func_0x08002fec(3, src, dst, 0x8000, 0x10)`, unresolved callee) then calls the raw driver `FUN_08004c54(src, 0xe000000, 0x8000)` — copies the *entire* 32,768-byte RAM save mirror to SRAM. Ends in an unrecovered indirect jump. | `0x0807ef28` |
| `0x08000c98` | **128-byte slot I/O** | Two calls to `FUN_08004d28(..., 0x80)` (0x80 = 128 bytes — matches the exact size of the `0x7040–0x70BF` block observed in the `.sav` files), moving data between two small struct pointers before/after. | `0x0807eebc`, `0x0807ef28` |
| `0x08000da8` | **One-time 0x180-byte init read** | Two calls to `FUN_08004bf0`, sizes `0x100` (256B) and `0x80` (128B). Only invoked from `0x0807ef28` when a "first run" flag byte is `0`. | `0x0807ef28` |
| `0x0807eebc` | **Record serialize + self-checksum writer** for one 128-byte slot | Writes header/tag bytes into the slot buffer, copies a 20-byte sub-block from another RAM source, then computes a running 32-bit sum over the *entire* 128-byte buffer (8 iterations × 4 words) and stores `sum` at word 0 / `~sum` at word 1 of the buffer, then calls `FUN_08000c98()` to flush it to SRAM. Full byte-level trace in §4 — **does not match the actual `0x7040` bytes in our samples.** | `0x0807ef28` |
| `0x0807f078(slot)` | **Record validate + self-checksum reader** for slot `{0,1,2}` | Selects one of two 128-byte candidate buffer bases depending on `slot` (`0`/`2` → one base, `1` → `base+0x20`), recomputes the same 32-bit running sum over the whole buffer, and sets 3 independent fail bits: bit0 = computed sum ≠ stored word0, bit1 = a 20-byte sub-region mismatches a reference copy, bit2 = word0 ≠ `~word1`. Returns this 3-bit status. | none found (candidate-only; likely reached via an unresolved jump table) |
| `0x0807ef28` | **Top-level save-slot dispatcher** | Calls `FUN_0807f078(0)`, `(1)`, `(2)` to validate three redundant 128-byte candidate slots, then branches on the 3 resulting status words to decide which slot's data to copy where, finally calling `FUN_08000c60` (full 32KB flush) and `FUN_0807eebc` (re-serialize+write) when any slot was found invalid. No callers found in the traced set (entry point reached via an unrecovered jump table, probably from the title/options/pause-menu handler). | none found |
| `0x0807eea4` | Save subsystem umbrella entry | Calls `0807ef28`, `0807fb84`, `080800f4`, `08080264` in sequence (slot repair, then two unrelated-looking subsystems). | none found |

### 3.3 How each caller mutates the in-RAM struct before flushing

Because every one of these functions is `candidate only` with unrecovered jump tables, Ghidra could not resolve the **absolute addresses** of the IWRAM/EWRAM mirror structs (they appear as `_DAT_0807ef1c`, `puRam0807f040`, etc. — globals Ghidra could not bind to a concrete `0x02xxxxxx`/`0x03xxxxxx` address). What *is* visible:

- `FUN_0807eebc` writes into its target buffer **before** checksumming: a byte at `+0x02`, a byte at `+0x09`, a byte at `+0x0A` copied from an external source, a flag byte at `+0x0B`, and a 20-byte block copied into `+0x0C..+0x1F` from a second external source (`_DAT_0807ef24`). These are plausibly: a two-digit text/version field (`0x30`='0', `0x31`='1' literal ASCII digits), a copied status/flag byte, an "is-dirty" flag, and a 20-byte sub-record (player name, timer, or similar) — but none of this maps onto the actual 128-byte block we can see in the `.sav` files (see §4), so these are **HYPOTHESIS**, not verified mutation semantics.
- `FUN_0807ef28` mutates up to three local 3-word staging structures (`puVar1`/`puVar4`) by copying fields out of whichever slot status was good into a "working" struct, before calling `FUN_08000c60` (full flush) and `FUN_0807eebc` (slot re-write). This is consistent with a "repair the save by majority vote across 3 redundant copies" pattern, but the exact in-RAM struct addresses are unresolved.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Header magic (CONFIRMED_VERIFIED)

Both 32-byte header copies (`0x0000` and `0x7100`), identical in both samples:

```
be d7 a9 b9 41 28 56 46 30 31 00 01 41 47 42 4d 65 74 72 6f 69 64 5f 55 53 56 65 72 45 30 30 34
```

| Sub-range | Bytes | Decoding |
|---|---|---|
| `+0x00..+0x03` | `BE D7 A9 B9` | Opaque 4-byte constant, not ASCII. Static across both samples/both copies. Purpose **UNKNOWN**. |
| `+0x04..+0x05` | `41 28` | `A(` — not clearly meaningful ASCII; purpose **UNKNOWN**. |
| `+0x06..+0x09` | `56 46 30 31` | ASCII `"VF01"` — read as a save-format version tag. |
| `+0x0A..+0x0B` | `00 01` | Two flag/version bytes. |
| `+0x0C..+0x1F` | `41 47 42 4D 65 74 72 6F 69 64 5F 55 53 56 65 72 45 30 30 34` | ASCII `"AGBMetroid_USVerE004"` — an AGB-SDK-style build/version string (`AGB` = Game Boy Advance SDK project prefix convention). |

This string is independently corroborated by the packet's own ROM-wide ASCII string scan (`ascii_magic_strings`), so it is present both as a static ROM string **and** verified byte-for-byte in both `.sav` samples at two offsets.

### 4.2 `STARTKEYLANGUAGE` / `ENDKEY_LANGUAGE_` tag block (CONFIRMED_STATIC presence, HYPOTHESIS semantics)

Block at `0x7040–0x70BF` (128 bytes), blank in `cap-00-future-0.sav`, populated in `cap-01-future-1.sav`:

```
1f 01 0a 99 f5 66 53 54 41 52 54 4b 45 59 4c 41 4e 47 55 41 47 45 02 45 4e 44 4b 45 59 5f 4c 41
4e 47 55 41 47 45 5f 00 00 ... (zero-padded to 128 bytes)
```

Decoded: 4 opaque bytes (`1F 01 0A 99`), 1 opaque byte (`F5`), ASCII `"f"`, ASCII `"STARTKEYLANGUAGE"` (16 bytes, abs `0x7046–0x7055`), **one payload byte `0x02`** (abs `0x7056`), ASCII `"ENDKEY_LANGUAGE_"` (16 bytes, abs `0x7057–0x7066`), then zero padding to the end of the 128-byte block.

This is a literal `STARTKEY<name>…value…ENDKEY_<name>_` bracket — a pattern consistent with a generic in-house/SDK debug-dump macro that labels a named variable with start/end tags around its value, which this build appears to have left active. It brackets a single byte whose only plausible semantic link (given the title's `En,Fr,De,Es,It` region) is a **language-selection index** — `0x02` would be the third entry if 0-indexed (`En=0, Fr=1, De=2, Es=3, It=4`, i.e. German). **This is a hypothesis**: we have only one non-blank sample, so we cannot confirm the byte tracks the language selector rather than something else incidentally also named "LANGUAGE".

The 4 opaque bytes (`1F 01 0A 99`) and 1 opaque byte (`F5`) preceding the ASCII tag do not correspond to any offset covered by the traced `FUN_0807eebc`/`FUN_0807f078` checksum pair's buffer layout (that pair expects its own checksum words at `+0x00` and `+0x04` of its buffer, and fixed bytes `0x30`/`0x31` at `+0x02`/`+0x09` — none of which appear at these offsets). Their purpose is **UNKNOWN**.

### 4.3 Self-validating checksum pair (`FUN_0807eebc` / `FUN_0807f078`) — verified NOT to match the observed bytes

**Algorithm as decompiled:** for a 128-byte (32×`u32`) little-endian buffer, the writer (`FUN_0807eebc`) zeroes word 0, sets word 1 to `0xFFFFFFFF`, then computes `sum = Σ(all 32 words)` (a plain 32-bit wrapping sum, no carry propagation beyond 32 bits) over the buffer *including* the just-zeroed/filled words 0–1, and finally stores `word0 = sum`, `word1 = ~sum`. Because `x + ~x == 0xFFFFFFFF` exactly for any 32-bit `x`, this creates a **self-checking invariant**: for a valid, unmodified buffer, re-summing *all 32 words as stored* (reader `FUN_0807f078`) must reproduce the stored `word0` value, and separately `word1` must always equal `~word0`.

**Python verification against the actual `.sav` bytes** (`saves/cap-01-future-1.sav`, offset `0x7040`):

```
word0 @ 0x7040 = 0x990a011f
word1 @ 0x7044 = 0x545366f5
~word0         = 0x66f5fee0   (expected to equal word1 if this writer produced this block)
identity holds (word1 == ~word0)?  False
```

**Conclusion: the checksum algorithm traced in `FUN_0807eebc`/`FUN_0807f078` does NOT describe the data actually present at `0x7040` in either sample.** Either:
1. this function pair's three redundant 128-byte candidate slots live at SRAM offsets our two early-game captures never populated (most likely — these are "future-0/1" checkpoint captures, plausibly very early in the game, and the `STARTKEYLANGUAGE` block may simply be a separate, smaller config write that happens before any real slot is ever serialized), or
2. the `0x7040` block was produced by a writer outside the 88-function/5-seed trace set entirely.

No simple checksum (sum8/sum16/sum32 over the tag payload, with or without the 4-byte prefix, in either byte order) reproduces the stored prefix bytes `1F 01 0A 99` either (all combinations tested — see raw session output). **The true integrity mechanism (if any) protecting the `STARTKEYLANGUAGE` block is UNKNOWN.**

## 5. Complete Field Map Table

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000–0x0003` | 4 | bytes, opaque | unresolved | unknown | unknown | `BE D7 A9 B9` (both samples) | CONFIRMED_STATIC | Direct hex inspection; static across both samples and both header copies. No decompiled writer traced. |
| `0x0004–0x0005` | 2 | bytes, opaque | unresolved | unknown | unknown | `41 28` (both samples) | CONFIRMED_STATIC | Direct hex inspection. |
| `0x0006–0x0009` | 4 | ascii | unresolved | unknown | unknown | `"VF01"` (both samples) | CONFIRMED_STATIC | Direct hex inspection; corroborated by ROM-wide ASCII string scan in packet metadata. |
| `0x000A–0x000B` | 2 | bytes | unresolved | unknown | unknown | `00 01` (both samples) | CONFIRMED_STATIC | Direct hex inspection. |
| `0x000C–0x001F` | 20 | ascii | unresolved | unknown | unknown | `"AGBMetroid_USVerE004"` (both samples) | CONFIRMED_STATIC | Direct hex inspection; corroborated by ROM-wide ASCII string scan. |
| `0x0020–0x703F` | 8,224 | bytes, unused | n/a | n/a | n/a | all `0xFF` (both samples) | CONFIRMED_VERIFIED | Direct hex inspection — untouched SRAM fill. |
| `0x7040–0x7043` | 4 | bytes, opaque | unresolved | unknown (not `0807eebc`, per §4.3) | unknown | `00 00 00 00` (cap-00) / `1F 01 0A 99` (cap-01) | HYPOTHESIS | Byte-diff between samples; semantic role (counter/checksum/length) not determined — tested against sum8/16/32 of the tag payload with no match. |
| `0x7044` | 1 | byte, opaque | unresolved | unknown | unknown | `00` (cap-00) / `F5` (cap-01) | UNKNOWN | Byte-diff only. |
| `0x7045` | 1 | ascii | unresolved | unknown | unknown | `00` (cap-00) / `66` (`'f'`) (cap-01) | CONFIRMED_STATIC | Byte-diff; literal ASCII char preceding the tag. |
| `0x7046–0x7055` | 16 | ascii | unresolved | unknown | unknown | all `00` (cap-00) / `"STARTKEYLANGUAGE"` (cap-01) | CONFIRMED_STATIC | Byte-diff + ASCII decode; exact literal string. |
| `0x7056` | 1 | u8 (candidate: language index) | unresolved | unknown | unknown | `00` (cap-00) / `02` (cap-01) | HYPOTHESIS | Byte sandwiched between `STARTKEYLANGUAGE` and `ENDKEY_LANGUAGE_` tags; plausibly the selected language index for this En/Fr/De/Es/It release, unconfirmed with only one non-blank sample. |
| `0x7057–0x7066` | 16 | ascii | unresolved | unknown | unknown | all `00` (cap-00) / `"ENDKEY_LANGUAGE_"` (cap-01) | CONFIRMED_STATIC | Byte-diff + ASCII decode; exact literal string. |
| `0x7067–0x70BF` | 89 | bytes, unused (within the 128-byte candidate slot) | unresolved | — | — | all `00` (cap-01) / all `00` (cap-00) | CONFIRMED_VERIFIED | Direct hex inspection — zero-padding past the written tag, inside the 128-byte block that the 88-function trace associates with a (non-matching) checksum record. |
| `0x70C0–0x70FF` | 64 | bytes, unused | n/a | n/a | n/a | all `0xFF` (both samples) | CONFIRMED_VERIFIED | Direct hex inspection. |
| `0x7100–0x711F` | 32 | identical layout to `0x0000–0x001F` | unresolved | unknown | unknown | byte-identical to `0x0000–0x001F` in both samples | CONFIRMED_VERIFIED | Direct hex inspection + equality check (`data[0:0x20] == data[0x7100:0x7120]` → `True` for both samples). |
| `0x7120–0x7FFF` | 3,808 | bytes, unused | n/a | n/a | n/a | all `0xFF` (both samples) | CONFIRMED_VERIFIED | Direct hex inspection. |

No field in this table reaches `CONFIRMED_VERIFIED` for *semantics* (only for raw byte presence) because every candidate writer traced in code (`FUN_0807eebc`) was proven in §4.3 **not** to match the bytes actually observed.

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states exist in this packet's `states/` directory (0 states shipped — "legacy checkpoint cohort"), so none of the following can be executed yet; this is a **plan for the next capture round**, to be run once paired pre/post `.ss` states are attached to future `.sav` snapshots for this release key.

1. **Language-byte hypothesis test** (`0x7056`).
   - Mutation: flip `0x02` → `0x00`, `0x01`, `0x03`, `0x04` in turn (covering all 5 EFIGS indices).
   - Requires checksum repair: unknown — no verified checksum covers this offset (see §4.3), so no repair step is currently defined. Record whether the game crashes/rejects the save on load, which is itself evidence for or against an unverified integrity check existing over this region.
   - Predicted effect (if hypothesis correct): in-game text language changes to match the new index on next boot/load. If the byte is unrelated, no visible effect, and the tag content may simply be re-written verbatim on next save (compare pre/post `.sav` bytes to see if the engine "heals" the value).
2. **Tag-prefix mutation** (`0x7040–0x7045`, the opaque 4+1+1 bytes before `STARTKEYLANGUAGE`).
   - Mutation: zero all 6 bytes; separately, randomize them.
   - Predicted effect: if these bytes are a length/counter guarding the tag, the game should detect corruption and re-initialize or skip the block on load; if they are inert, no observable effect at all — either outcome is informative about whether an unverified writer actually checks them.
3. **Full-block corruption probe** (`0x7040–0x70BF`, all 128 bytes).
   - Mutation: fill the entire block with `0xFF` (restoring it to the "blank" `cap-00` appearance) on a save captured from a state where the block was previously populated (`cap-01`-like state).
   - Predicted effect: tests whether the game can tolerate loss of this block entirely (e.g. falls back to a default language) or treats it as fatal corruption — this also indirectly tests the "which slot/offset does `FUN_0807ef28`'s 3-way redundant checksum scheme actually protect" open question from §3–4, since if this block *is* one of those 3 candidate slots, the game's slot-repair logic (majority vote across the other 2) should kick in and visibly rewrite this block from a different in-RAM copy on the next save.
4. **Header-mirror divergence probe** (`0x0000–0x001F` vs `0x7100–0x711F`).
   - Mutation: corrupt only one of the two identical 32-byte header copies (e.g. flip the `VF01` tag to `VF00` at `0x0000` only, leaving `0x7100` intact), from a fresh/restore state.
   - Predicted effect: if a selection/fallback rule exists (per the open question in §2), the game should still boot normally using the intact copy, and ideally repair the corrupted one on next save. If no such rule exists, this is the first concrete evidence the two copies are not actually cross-validated at runtime.
5. **Full-save wipe regression control.**
   - Mutation: overwrite the entire 32,768-byte image with `0xFF` (matching the ROM's own fill byte) and boot.
   - Predicted effect: clean "no save data" first-boot state — this is the negative control confirming our fill-byte assumption and confirming none of the above probes accidentally depend on data outside the 3 active ranges identified in §2.

Each mutation above should be run from a matched-duration fresh boot and a matched-duration restore-from-state control, per the standing falsifiable-hypothesis/matched-duration-control requirement, with both pre- and post-mutation `.ss` states retained (bounded to the aggregate screenshot/state caps already in force for this project).

## Appendix: Verification Commands Run

```python
# Header mirror equality (both samples)
data[0:0x20] == data[0x7100:0x7120]   # -> True, True

# Checksum identity test on cap-01 @ 0x7040
word0, word1 = struct.unpack_from('<II', data, 0x7040)
word0            # 0x990a011f
word1            # 0x545366f5
(~word0) & 0xffffffff   # 0x66f5fee0
word1 == (~word0 & 0xffffffff)   # False  <-- disproves the FUN_0807eebc/FUN_0807f078 model for this block

# Tag framing
blk.find(b'STARTKEYLANGUAGE')   # block-relative 0x6  -> absolute 0x7046
blk.find(b'ENDKEY_LANGUAGE_')   # block-relative 0x17 -> absolute 0x7057
data[0x7056:0x7057]             # b'\x02'  <- the single payload byte between the tags
```
