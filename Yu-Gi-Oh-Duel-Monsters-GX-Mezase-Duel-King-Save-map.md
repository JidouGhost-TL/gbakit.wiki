> **[← Back to Yu-Gi-Oh! Duel Monsters GX - Mezase Duel King!](Yu-Gi-Oh-Duel-Monsters-GX-Mezase-Duel-King)** · **[Save Data Index](Save-Data)** · Release Key: `BYGJ-r0-6475f01cdc5618d0` · Confidence: `LOW`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/yu-gi-oh-duel-monsters-gx-mezase-duel-king/yu-gi-oh-duel-monsters-gx-mezase-duel-king.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yu-gi-oh-duel-monsters-gx-mezase-duel-king/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — Yu-Gi-Oh! Duel Monsters GX - Mezase Duel King! (Japan) (BYGJ)

Clean-room analysis derived only from `PACKET.md`, `saves/*.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c`, `ghidra/save_related_functions.c`, and `ghidra/callgraph.json` in this workspace, plus standard GBA hardware addresses given in the packet. No third-party game-specific source was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: LOW** (structural/architectural confidence is MEDIUM; integrity-algorithm and field-semantics confidence is LOW).

Proven by both code and `.sav` bytes (VERIFIED):

- The cartridge save medium exercised by the traced code is byte-wide SRAM at `0x0E000000`. The only traced SRAM flush call site passes that literal address: `FUN_080e69bc` calls `func_0x080f1e1c(_DAT_080e69d8, 0xe000000, _DAT_080e69dc)`.
- The on-disk image is exactly 32,768 bytes (SRAM 256K) in both samples. `cap-00-future-0.sav` is uniformly `0xFF` (erased/blank). `cap-01-future-1.sav` is a populated image whose non-`0xFF` written region ends at `0x6187`; bytes `0x6188..0x7FFF` are an untouched `0xFF` tail (7,800 bytes).
- The ASCII byte sequence `YUGIOHGX` occurs exactly once in the populated save, at file offset `0x384E`.
- Two distinct 16-bit checksum-like accumulators exist in code (`FUN_080e68bc`, `FUN_080e68f4`), each with a validator (`FUN_080e692c`, `FUN_080e6954`) and an updater (`FUN_080e697c`, `FUN_080e699c`). The flush path updates checksum #2 immediately before writing SRAM.
- An 8-byte compare (`FUN_080e0eb8`, length 8) and an 8-byte copy (`FUN_080e0f10`, 8 iterations) exist and are wired into the checksum-validate/update path.

Not proven / open (see §4 and §6):

- The exact checksum seed, XOR constant, covered byte ranges, and stored offsets are **not** recoverable from the supplied decompilation: every relevant operand is an unresolved literal-pool symbol (`_DAT_080e68e4`, `_DAT_080e68e8`, `_DAT_080e68ec`, `_DAT_080e68f0`, `_DAT_080e691c`, `_DAT_080e6920`, `_DAT_080e6924`, `_DAT_080e6928`, and the base+offset pairs in the validators/updaters). The ROM itself is not in the workspace, so those literal values cannot be read.
- Consequently **no checksum was verified against a sample**. All concrete candidate formulas tested in Python (plain sum16, XOR16, CRC-16/CCITT, CRC-32 over the plausible ranges, and the decompiled recurrence with seed 0 brute-forced over all 65,536 XOR constants for the deck-like region) **failed to match** any plausible stored value. This is reported as a negative result, not papered over.
- Whether `YUGIOHGX` at `0x384E` is a save magic or a deck/player name is unresolved. Its context (preceded by `u16 0x001A`, followed by a candidate checksum `0x6CFD`, a count `40`, and 40 `u16` values in a card-ID-like range) looks at least as much like a named deck record as like a file header. It is **not** at offset 0, so it is not a conventional whole-file magic.
- No backup/mirror slot, generation counter, or slot-selection rule was found. Only one written copy is evidenced.
- Almost all gameplay field semantics are UNKNOWN. The field map in §5 is structural (offsets, strides, observed values), not semantic.

Sample inventory (verified with Python `hashlib`):

| File | Size | SHA-256 | Content |
|---|---|---|---|
| `cap-00-future-0.sav` | 32768 | `2d864c0b789a43214eee8524d3182075125e5ca2cd527f3582ec87ffd94076bc` | all `0xFF` |
| `cap-01-future-1.sav` | 32768 | `9ba82c49119d2c5384b7ed3ced474bde1520ad9e26510832cd8ea505c25d6da7` | populated; 23,100 `0x00`, 8,142 `0xFF`, rest sparse data |

Note: `PACKET.md` §1 mentions 6 total `.sav` files and 2 distinct hashes in its profile summary, but the workspace actually contains only the 2 files above. All conclusions here rest on those 2 files (one blank, one populated), which severely limits differential analysis: with a single populated sample, no field can be tracked across gameplay mutations.

## 2. Physical Media, Slot Geometry & Redundancy

- **Media kind:** SRAM, 32 KiB (`SRAM 256K` per packet; consistent with the 32,768-byte files and with the byte-copy SRAM driver in §3). No Flash command sequence (`0x5555`/`0x2AAA`), no EEPROM/DMA3 serial protocol, and no SDK save tag string was found in the traced functions. `media.sdk_tags = []`.
- **Fill/erased byte:** `0xFF`, proven by `cap-00-future-0.sav` (32,768/32,768 bytes `0xFF`) and by the untouched tail of `cap-01-future-1.sav`.
- **Total image size:** 32,768 bytes (`0x0000..0x7FFF`).
- **Written (active) span in the populated sample:** `0x0000..0x6187` (24,968 bytes = `0x6188`). Evidence: the largest `0xFF` run is `0x6188..0x7FFF`; byte `0x6187` is `0x00`. The SRAM write length operand (`_DAT_080e69dc`) is unresolved, so `0x6188` is an inference from the byte pattern, confidence `HYPOTHESIS` for the exact length (the true length could be e.g. `0x6188`, or a slightly larger rounded value whose trailing bytes happened to be written as `0x00` up to `0x6187` — but no, trailing written bytes beyond the data are `0x00` only inside `0x6000..0x6187`; a write extending past `0x6188` with `0xFF` source bytes is indistinguishable. The safe statement: at least `0x6188` bytes are written; `0x6188..0x7FFF` carry no information in this sample).
- **Slots/copies:** Exactly one slot is evidenced: offset `0`, the region above. There is no second copy: the upper half (`0x4000..0x7FFF`) is not a mirror of the lower half (periodicity check: only 44.3% byte equality at lag `0x4000`, explained by shared `0x00`/`0xFF` dominance), and `0x6188..0x7FFF` is erased. No duplicate header, no A/B ping-pong structure.
- **Generation/sequence counters:** None identified. No monotonic counter field could be isolated with a single populated sample. Candidate small scalars at `0x6148` (`0x7B`), `0x617C` (`0x02D3`), `0x6184` (`0x063C`) are uninterpreted (see §5).
- **Selection rule:** Unknown / not applicable beyond "the single copy at SRAM offset 0 is read at boot". The boot-time validator (§3) gates the copy on an 8-byte compare plus checksum #1; failure presumably falls back to blank/default state (the packet's cold-reload probe reports `reverted_to_blank_boot: false` and `save_preserved_on_load: true` for the populated image, consistent with the populated image passing validation, but that probe is packet metadata, not something re-derived here).
- **Redundancy within the copy:** Integrity redundancy only — two 16-bit checksums (§4) and the write-verify-retry loop in the SRAM writer (write, verify, up to 3 attempts, §3). No data redundancy.

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses are ROM addresses (`0x08xxxxxx`) as labelled in `ghidra/decompiled.c`. Two systematic limitations of the supplied decompilation shape everything below and are stated once here:

1. **Unresolved literal pool.** Every `_DAT_080xxxxxx` operand is a literal whose value Ghidra did not recover (the ROM binary is not in the workspace). RAM base addresses, struct offsets, checksum seeds/constants/lengths, and the SRAM write length are therefore unknown numbers, referred to below as "unresolved".
2. **Unrecovered jumptables.** Most functions end in `(*UNRECOVERED_JUMPTABLE)(...)`, i.e. the decompiler could not recover the tail jump/return target. Calls written as `func_0x08...` are direct calls the callgraph sometimes misses; `ghidra/callgraph.json` and the C text disagree in places (noted per function). Caller mapping below was done by (a) taking `callers`/`callees` from `ghidra/callgraph.json`, and (b) grepping `ghidra/decompiled.c` for every `func_0xADDR` / `FUN_ADDR` call site and attributing it to the enclosing `// 080xxxxx` function header. Method (b) found callers that the callgraph omits (e.g. all `FUN_080e697c` callers, since that call is spelled `func_0x080e697c`).

### 3.1 Low-level hardware I/O driver (SRAM)

| Addr | Role | Evidence |
|---|---|---|
| `0x080f1d48` | SRAM byte-write primitive | Sets a wait-state register (`*_DAT_080f1d80 = *_DAT_080f1d80 & (ushort)_DAT_080f1d84 \| 3`, consistent with WAITCNT `0x04000204` SRAM wait bits) then copies byte-by-byte `*param_2 = *param_1` for `param_3` bytes. Byte granularity is characteristic of 8-bit SRAM at `0x0E000000` (only byte accesses are valid there). Callers (callgraph): `0x080f1e1c` only. |
| `0x080f1db8` | SRAM verify | Copies a small routine to a stack buffer (`uStack_d0`, loop over an unresolved code range scaled by `* 0x8000 >> 16`) and invokes it via `func_0x080f1e60(param_1, param_2, param_3, &stack+1)` — the classic execute-from-RAM trampoline used by GBA SRAM libraries because SRAM timing/register setup cannot be done reliably from ROM. Returns the comparison result used by the retry loop. Callers: `0x080f1e1c` only. |
| `0x080f1ce4` | SRAM read (inferred) | Same stack-trampoline shape as `0x080f1db8` (sets the same wait register `\| 3`, copies the same-sized routine to `uStack_90`, calls `func_0x080f1e60`). No callers in the callgraph and no textual call site in `decompiled.c`: it is reached, if at all, through an unrecovered jumptable or from code outside the 152 traced functions. Role "read" is `HYPOTHESIS` from symmetry with the verify routine and from the boot flow (§3.4), not directly observed. |
| `0x080f1e1c` | Write-with-verify, retry ×3 | `for (bVar1 = 0; bVar1 < 3; bVar1++) { FUN_080f1d48(src, dst, len); result = FUN_080f1db8(src, dst, len); if (result == 0) break; }`. This is the top of the driver stack. Callgraph lists no callers (it misses the `func_` spelling); textually its only call site is `FUN_080e69bc` (below). |
| `0x080f1e60` | RAM trampoline target | Body not recovered (immediate unrecovered jumptable call). |
| `0x080f1f28`, `0x080f2070`, `0x080f1e90`, `0x080f1ff8` | **Not** save functions | In `ghidra/save_related_functions.c` these are seeded only because they sit near MMIO-looking constants; their bodies are plainly signed/unsigned division/remainder helpers (shift-and-subtract loops, divide-by-zero trap to `func_0x080f1f24`). They are listed here explicitly to exclude them: they play no role in save I/O. The seed file's third "MMIO seed" `0x080e69bc` is the genuine SRAM entry (it passes `0xe000000`). |

### 3.2 Serialization, checksum and flush orchestration

| Addr | Role | Body (from `ghidra/decompiled.c`) |
|---|---|---|
| `0x080e68bc` | Checksum #1 compute | `u = _DAT_080e68e4; for (p = _DAT_080e68e8; p != _DAT_080e68e8 + _DAT_080e68ec; p++) u = ((*p + u) * 0x10000 ^ _DAT_080e68f0) >> 16; return u;` over `ushort` elements. See §4 for the algebra. Callers: `0x080e692c`, `0x080e697c`. |
| `0x080e68f4` | Checksum #2 compute | Identical shape with its own seed/start/length/XOR literals (`_DAT_080e691c/6920/6924/6928`). Callers: `0x080e6954`, `0x080e699c`. |
| `0x080e692c` | Checksum #1 validate | Returns `FUN_080e68bc() == *(short *)(_DAT_080e694c + _DAT_080e6950)` (computed vs stored at base+offset). Callers: `0x080e69bc` (callgraph + text). |
| `0x080e6954` | Checksum #2 validate | Returns `FUN_080e68f4() == *(short *)(_DAT_080e6974 + _DAT_080e6978)`. No callers in callgraph or text — reachable only via unrecovered jumptable or untraced code. Its existence still proves checksum #2 is validated somewhere in the full ROM. |
| `0x080e697c` | Checksum #1 update | `FUN_080e0f10(); *(undefined2 *)(_DAT_080e6994 + _DAT_080e6998) = FUN_080e68bc();` — refresh the 8-byte field, recompute checksum #1, store it. This is the workhorse called after in-RAM mutations (callers in §3.3). |
| `0x080e699c` | Checksum #2 update | `FUN_080e0f10(); *(undefined2 *)(_DAT_080e69b4 + _DAT_080e69b8) = FUN_080e68f4();`. Callers: `0x080e69bc` only. |
| `0x080e69bc` | **Flush to SRAM** | `FUN_080e692c(); FUN_080e699c(); func_0x080f1e1c(_DAT_080e69d8, 0xe000000, _DAT_080e69dc);` — validate checksum #1 (result discarded in the decompilation, an artefact of the unrecovered jumptable return convention), refresh checksum #2, then write RAM→SRAM at `0x0E000000` with verify/retry. Only textual caller: `FUN_080e0f70` (boot/init, §3.4). Any other flush callers would be hidden behind unrecovered jumptables. |
| `0x080e0f10` | 8-byte copy | Copies exactly 8 bytes from `_DAT_080e0f28` to `_DAT_080e0f2c` (`iVar1 = 7; do { *dst++ = *src++; } while (--iVar1 != -1)`). Called at the top of both checksum updaters, so the 8-byte field is refreshed immediately before each checksum computation — i.e. the 8-byte field lies **inside** the checksummed region(s) (or is at least maintained alongside them). Whether source is a ROM constant (`YUGIOHGX`?) or another RAM field cannot be determined: both operands are unresolved literals. |
| `0x080e0eb8` | memcmp | Byte compare of two buffers for `param_3` bytes; returns 0 if equal, 1 otherwise (despite the `void` prototype, its result is used). |
| `0x080e0ee0` | Save-validity gate | `FUN_080e0eb8(_DAT_080e0f00, _DAT_080e0f04, 8) == 0 && FUN_080e692c() != 0` → returns 1 only if the 8-byte field matches its reference **and** checksum #1 validates. This is the boot/load acceptance test for the in-RAM save image. No callers in the traced set (jumptable-hidden). |
| `0x080f2130` | memcpy | Word-optimised copy; used by `0x080f17bc`, not save-specific. |
| `0x080e1700` | memcpy16 | Halfword copy used pervasively (VRAM/DMA-style transfers); not save-specific. |

There is no separate "serialization" layer: the in-RAM struct **is** the on-SRAM image. The flush is a verbatim byte copy (`FUN_080f1d48`) of one contiguous RAM block to `0x0E000000`, and the presumed read (`FUN_080f1ce4`) is its mirror. Field packing therefore happens in place by the mutators in §3.3, not at save time.

### 3.3 All traced callers of the checksum updater `FUN_080e697c` (mutation → re-checksum chains)

`FUN_080e697c` is the observable proxy for "this function mutated the checksummed in-RAM save struct". Every textual caller was mapped by locating each `func_0x080e697c();` line in `ghidra/decompiled.c` and attributing it to the enclosing function header; the callgraph lists **none** of these (it does not record `func_`-spelled calls), which is exactly why the packet's instruction to use both sources matters. The RAM mutations each caller makes before re-checksumming:

| Caller | How mapped | RAM mutations before `FUN_080e697c()` | Trigger context (inferred) |
|---|---|---|---|
| `0x080e0f70` | text line 2599; also calls `FUN_080e69bc` at 2600 | Boot/init sequence: `FUN_080e16d8` on a struct, `FUN_080e0f4c`, sets `*pbVar1 & 0x87 \| 0x88`, `pbVar1[1] \|= 1`, calls `FUN_080e5248(0)` (itself a checksum-updating setter), zeroes 4 bytes at base+offset, writes `0x1A` bits into a `u16` field, clears bits, calls `FUN_080bd4a8`, `FUN_080cc9d8` (full reset, below), then `FUN_080e697c()` and flushes via `FUN_080e69bc()`. | Cold boot / first-time initialisation: build default in-RAM state, checksum it, write it to SRAM. Consistent with `cap-00` (blank) → `cap-01` (populated) progression. |
| `0x080cc9d8` | text line 817 (inside its own body it is the final call) | Full struct reset: zeroes 0x20 bytes at base, masks/sets bytes at `+0x20/+0x21`, iterates records at `+0x24` with stride 6 `u16` masking low bits (`& 0xF8`, `\|` constants), zeroes 0x1A `u32`s at stride 4, iterates records at `+0x23C` setting byte patterns (`& 0x83 \| 0x13`, `\| 0xD00`, nibble masks), zeroes 0xC `u16`s, walks bytes at stride 4 (0xC9 iterations) and `u16`s at stride 2 (0x28 iterations) clearing low 3 bits, sets fields `\| 0x50`, `\| 0x58`, `\| 0x2D0`, `\| 0x78`, calls `FUN_080ce2dc()` and `FUN_080e5e40(&stack)`, then re-checksums. | New-game / data-reset constructor for the save struct. The `0x13` byte it stamps into record bytes is plausibly the source of the repeated `13 0D` byte pair seen at stride 8 in the `.sav` (§5), though the stride mismatch (this loop's records vs the file's 8-byte records) keeps that at `HYPOTHESIS`. |
| `0x080ce280` | text line 957 | Computes an index via `FUN_080e60f4` (binary search over the 8-byte record array, §3.5); on success decrements a `short` at record+offset (`*psVar4 = sVar1 - iVar5`), calls `func_0x080e5f40`, then re-checksums. Returns 1 on success, 0 if not found. | Consume/remove-one operation against a searched record (e.g. decrement a count), then re-checksum. |
| `0x080ce2dc` | text lines 1019, 1093, 1350 (three separate re-checksum points in one long function) | A long progression/unlock routine: reads `u16` fields at base+offset (`>> 3`), loops `FUN_080ce1f8` date/time-like computations inserting 8-byte records via `FUN_080e5e40`, writes back `u16` fields (`& 7 \| (value << 3)` at base+offset and at base+`0x6180` — the literal `0x6180` offset is one of the few concrete struct offsets in the whole decompilation and matches the populated file's trailing scalar region at `0x6180`), tests bitflags `FUN_080e6548(0x47..0x4E, 0x32..0x37, …)` and sets them via `FUN_080e64d0` after inserting records, with a re-checksum after each phase. | Main progression tracker: records timestamped/score-like entries, advances two `<<3`-packed counters (one at `+0x6180`), and sets achievement-like bitflags. Each phase boundary re-checksums so the RAM image is always flush-ready. |
| `0x080e5248` | text line 3889 | Single-field setter: `*(undefined4 *)(_DAT_080e525c + _DAT_080e5260) = param_1;` then re-checksum. Called with `0` from `FUN_080e0f70`. | Generic "set one `u32` save field" helper. The field's offset is unresolved; in the file, candidate lone `u32` scalars are listed in §5. |
| `0x080e5e40` | text line 4016 | Sorted insert into an array of 8-byte records (stride 4 `u16`): scans for the insertion point comparing `u16` keys (with a byte-1 tie-break), shifts records up by one slot (8 bytes each), writes the new record from its `ushort*` argument, increments a `u16` count (`& mask`, capped at `0x17F`), then re-checksums on every exit path. | Insert a result/record into a sorted table (max 0x180 = 384 entries — matching the ~316 repeated 8-byte records observed at `0x5124..0x5B03` in the file, §5). This is the strongest code↔file structural correspondence in the analysis. |
| `0x080e64d0` | text line 4132 | Bitflag set: `*(ushort *)((param_1 >> 4) * 2 + _DAT_080e64f4 + _DAT_080e64f8) \|= 1 << (param_1 & 0xF);` then re-checksum. | Set one bit in a bit array indexed by `param_1` (paired reader `FUN_080e6548` tests the same array without re-checksumming). In the file this corresponds to one of the sparse bit-dense regions; exact base unresolved. |

Callers of the other save functions (from both sources, merged):

- `FUN_080e68bc` ← `FUN_080e692c`, `FUN_080e697c` (callgraph agrees).
- `FUN_080e68f4` ← `FUN_080e6954`, `FUN_080e699c` (callgraph agrees).
- `FUN_080e692c` ← `FUN_080e69bc`.
- `FUN_080e699c` ← `FUN_080e69bc`.
- `FUN_080e69bc` ← `FUN_080e0f70` (text only; callgraph shows none).
- `FUN_080e0f10` ← `FUN_080e697c`, `FUN_080e699c`.
- `FUN_080e0ee0` ← none traced (jumptable-hidden; logically the boot/load gate).
- `FUN_080f1e1c` ← `FUN_080e69bc` (text only).
- `FUN_080f1d48`, `FUN_080f1db8` ← `FUN_080f1e1c`.
- `FUN_080f1ce4` (read) ← none traced.

### 3.4 Boot / load chain (reconstructed)

`FUN_080e0f70` is the only traced function that both updates checksum #1 and flushes. The full boot path that reads SRAM into RAM before `FUN_080e0ee0` validates it is **not** in the traced 152 functions except for the orphaned read primitive `FUN_080f1ce4`; the chain `SRAM →(080f1ce4)→ RAM →(080e0ee0: 8-byte compare + checksum #1)→ accept/reject` is therefore `CONFIRMED_STATIC` for its endpoints and `HYPOTHESIS` for the connecting call edges. The packet's cold-reload probe (`save_preserved_on_load: true`, `visual_delta_on_load: true`) is consistent with the populated sample passing this gate.

### 3.5 Readers (in-RAM, post-load)

| Addr | Role | Notes |
|---|---|---|
| `0x080e6548` | Bitflag test | `((0x10000 << (id & 0xF)) >> 0x10) & *(ushort *)((id >> 4) * 2 + base + off) != 0`. Same array `FUN_080e64d0` sets. Called by `FUN_080ce2dc` for ids `0x12,0x1B,0x32–0x37,0x47–0x4E`. |
| `0x080e60f4` | Binary search | Searches the sorted 8-byte record array (key = first `u16` derived from `param_1 - base_field + 0x40`), then linear-scans duplicates matching a byte tag `& 3`. Used by `FUN_080ce280` and `FUN_080ce2dc`. |
| `0x080e692c` / `0x080e6954` | Checksum validators | §3.2. |
| `0x080e0ee0` | Validity gate | §3.2. |

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic / 8-byte signature

- In the `.sav`: `59 55 47 49 4F 48 47 58` = ASCII `YUGIOHGX` at file offset **`0x384E`**, exactly once in `cap-01-future-1.sav`, absent (all-`0xFF`) in `cap-00-future-0.sav`. Verified by Python `re.finditer(rb'YUGIOHGX', data)` → `['0x384e']`.
- In code: an 8-byte field is compared (`FUN_080e0eb8(..., 8)` in `FUN_080e0ee0`) and refreshed (`FUN_080e0f10`, 8-byte copy in both updaters). The **length 8 matches** the string length, and the wiring (compare at validation, copy before checksumming) is exactly the shape of a magic-signature mechanism. However, neither the reference string's bytes nor the field's RAM address is recoverable (unresolved literals; no ROM in workspace), so identity between the code's 8-byte field and the file's `YUGIOHGX` is `CONFIRMED_STATIC` as a mechanism and **unverified** as a byte identity.
- Counter-hypothesis (must be stated): at `0x384E` the string is flanked by `u16 0x001A` (before), `u16 0x6CFD` and `u16 40` (after), then 40 `u16` values in `117..1192` with a trailing `0` — a layout indistinguishable from a *named 40-card deck record* ("name, checksum?, count, cards"). If so, `YUGIOHGX` is a deck name, not a save magic, and the game's real magic (the code's 8-byte field) lives at some other, unidentified offset and was not spotted because a binary magic need not be ASCII. Both readings are carried through §5; the fuzzing plan (§6) discriminates them.

### 4.2 Checksum algorithm — what the code actually computes

Both checksum functions have the identical decompiled shape (`FUN_080e68bc` shown; `FUN_080e68f4` differs only in literals):

```c
uVar1 = _DAT_080e68e4;                                   // seed (unresolved)
for (puVar2 = _DAT_080e68e8;                             // start ptr (unresolved)
     puVar2 != (ushort *)((int)_DAT_080e68e8 + _DAT_080e68ec);  // byte length (unresolved)
     puVar2 = puVar2 + 1) {                              // u16 stride
  uVar1 = ((*puVar2 + uVar1) * 0x10000 ^ _DAT_080e68f0) >> 0x10;  // XOR const (unresolved)
}
return uVar1;
```

Algebra (32-bit unsigned arithmetic): let `s_i = (u_i + w_i) mod 2^32`. Then `(s_i << 16) ^ C` shifted right 16 gives `u_{i+1} = (s_i mod 2^16) ^ (C >> 16)`. The low 16 bits of `C` are shifted out and **irrelevant**. So each checksum is exactly:

```
u[0]   = SEED                                   (only its low 16 bits ever matter)
u[i+1] = ((u[i] + w[i]) & 0xFFFF) ^ K           for each little-endian u16 w[i] in the region
result = u[n]                                    (16-bit)
```

where `SEED = _DAT_080e68e4 & 0xFFFF` type literals and `K = _DAT_080e68f0 >> 16` are **unknown** (likewise start/length for both regions, and the stored-field offsets in `FUN_080e692c/6954/697c/699c`, all of the form `*(u16 *)(_DAT_base + _DAT_off)`). Special cases: if `K = 0` this degenerates to plain `sum16` of the region plus seed; the XOR-each-step form means for `K ≠ 0` it is *not* a plain sum and cannot be reduced to one.

Storage/validation wiring (proven statically): updater `FUN_080e697c` stores checksum #1's result to `base+off` after refreshing the 8-byte field; `FUN_080e699c` does the same for #2; validators `FUN_080e692c`/`FUN_080e6954` recompute and compare equality against the stored `u16`. The flush (`FUN_080e69bc`) validates #1, updates #2, then writes — so #2 is always fresh in the written image, while #1 is maintained incrementally by every mutator in §3.3. This two-checksum split suggests (HYPOTHESIS) two covered sub-regions (e.g. main progression data vs. a second block), refreshed by different code paths.

### 4.3 Python verification against the real `.sav` files (negative result, reported honestly)

Script: `/tmp/verify.py` (run in this workspace; output reproduced verbatim in the analysis and summarised here). Candidate stored values tested: `u16@0x0000 = 0x0188`, `u16@0x3856 = 0x6CFD` (the field right after `YUGIOHGX`), `u16@0x6184 = 0x063C`. Candidate ranges: the whole written span and its plausible sub-ranges.

```
range 0x0-0x6188:    sum16=0xe1e1 xor16=0x32c7 crc16ccitt=0x8943 crc32=0x6b5b7535
range 0x0-0x384c:    sum16=0x89cf xor16=0x00e1 crc16ccitt=0xb5a7 crc32=0x18e285b2
range 0x385a-0x38aa: sum16=0x58d8 xor16=0x024c crc16ccitt=0x16fe crc32=0xe00adaf8   (the 40 u16s after YUGIOHGX)
range 0x0-0x4000:    sum16=0x6a5e xor16=0x66c2 crc16ccitt=0xf75f crc32=0x061efffc
range 0x4000-0x6188: sum16=0x7783 xor16=0x5405 crc16ccitt=0x5a97 crc32=0xd77c57b6
recurrence brute K (S=0) 0x385a-0x38aa vs stored 0x6cfd: solutions=[]
recurrence brute K (S=0) 0x384e-0x38aa vs stored 0x6cfd: solutions=[]
```

No computed value equals any candidate stored value (`0x0188`, `0x6CFD`, `0x063C`), and the decompiled recurrence with seed 0 has **no** XOR constant `K` that reproduces `0x6CFD` from the deck-like region. Conclusion: the exact checksum parameters remain `UNKNOWN`. Any report claiming a verified checksum for this title from these inputs alone would be fabricating the literal-pool values. The discriminating experiments that *would* pin them down (two differing populated saves, or the ROM literal pool) are specified in §6.

Other verified byte facts from the same script: `YUGIOHGX` at `0x384E` only; `FF tail starts 0x6188 len 7800`; deck-like `u16`s at `0x385A..0x38A9` = `[318, 482, 483, 483, 485, 892, 892, 1003, 190, 221, 251, 261, 444, 580, 621, 862, 894, 1009, 841, 117, 148, 280, 381, 389, 397, 425, 437, 475, 702, 766, 826, 843, 983, 1065, 368, 380, 402, 956, 1192, 0]`.

## 5. Complete Field Map Table

Conventions: offsets are file offsets (= SRAM offsets from `0x0E000000`, = RAM offset from the flush source base `_DAT_080e69d8`, whose absolute RAM address is unresolved — hence RAM Mirror Addr is given as `base+offset` where a code reference exists, else `null`). "Writers/Callers" name the functions that mutate the corresponding RAM region before re-checksumming; because literal offsets are unresolved, most region↔function attributions are structural inferences and are graded as such. Confidence grades: `CONFIRMED_VERIFIED` = code + `.sav` bytes agree; `CONFIRMED_STATIC` = code only; `HYPOTHESIS` = byte-pattern inference; `UNKNOWN`.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0x0000 | 0x6188 (24968) | bytes (whole written image) | base+0x0 (`_DAT_080e69d8`, unresolved) | `0x080f1d48` via `0x080f1e1c` via `0x080e69bc` | `0x080f1ce4` (inferred), `0x080f1db8` (verify) | cap-01 populated; cap-00 all `0xFF` | CONFIRMED_VERIFIED | Single verbatim RAM→SRAM copy at `0x0E000000`; length inferred from `0xFF` tail start. No serialisation layer. |
| 0x0000 | 4 | u32_le | null | unknown mutator(s) via `0x080e697c` chain | unknown | `0x00000188` (392) | UNKNOWN | First scalar in image. No code reference resolvable. Fuzz target §6. |
| 0x0004..0x384B | 0x3848 | bytes (sparse record field) | null | `0x080cc9d8` (reset loops: stride-6-u16 records at base+0x24, stride-4 u32s, stride-2 u16s), unknown gameplay mutators | `0x080e60f4`-style searches (unproven for this region) | Mostly `0x00`; 133 aligned `u32` = 10, 67 aligned `u32` = `0xFFFFFFFF`, isolated `u32` = 18 at `0x178`,`0x169C`-area etc.; diffs between the 10/0xFFFFFFFF offsets are multiples of 12 (30× diff 12) | HYPOTHESIS | Stride-12 record array inferred from offset arithmetic of the repeated `10`/`0xFFFFFFFF` dwords (matches the `(id-1)*0xC + base` record stride in `FUN_080e533c`, which packs a count into bits of the `u16` at record+4 and a `u32` at record+8). Semantics (per-card inventory?) unproven — no third-party data used. |
| 0x384C | 2 | u16_le | null | unknown | unknown | `0x001A` (26) | UNKNOWN | Immediately precedes the 8-byte string; could be a record length/type tag. |
| 0x384E | 8 | ascii | candidate for the field copied/compared by `0x080e0f10`/`0x080e0ee0` (address unresolved) | `0x080e0f10` (if identical), deck/name mutators (unknown) | `0x080e0eb8` via `0x080e0ee0` (if identical) | `YUGIOHGX` | HYPOTHESIS (bytes CONFIRMED_VERIFIED; role HYPOTHESIS) | Only ASCII string in the image. Either save magic (8-byte compare/copy mechanism exists in code) or a deck/player name (context supports this). See §4.1. |
| 0x3856 | 2 | u16_le | null | unknown | unknown | `0x6CFD` | UNKNOWN | High-entropy lone `u16` directly after the string; candidate stored checksum for the following record, but §4.3 disproved all tested formulas for it. |
| 0x3858 | 2 | u16_le | null | unknown | unknown | `40` | HYPOTHESIS | Count for the following array (40 entries follow, last is 0). |
| 0x385A..0x38A9 | 80 | u16_le[40] | null | unknown | unknown | `[318, 482, 483, 483, 485, 892, 892, 1003, 190, 221, 251, 261, 444, 580, 621, 862, 894, 1009, 841, 117, 148, 280, 381, 389, 397, 425, 437, 475, 702, 766, 826, 843, 983, 1065, 368, 380, 402, 956, 1192, 0]` | HYPOTHESIS | 39 non-zero small integers + terminator-like 0; card-ID-like range, consistent with a 40-slot deck list. No semantic ID mapping attempted (clean-room). |
| 0x38AA..0x3E11 | 0x568 | u16_le array (sparse) | null | unknown | unknown | Sparse `u16`s incl. runs at `0x391E..0x3A33` and `0x3DC2..0x3E11` (values ~0x100..0x4A0, some `0x0D13`-free) | UNKNOWN | Second ID-like array; boundaries are byte-pattern guesses. |
| 0x3E12..0x44B7 | 0x6A6 | bytes (zero) | null | — | — | all `0x00` (largest zero run) | HYPOTHESIS | Reserved/empty array space within the written image (written as zeros, not erased `0xFF` — proves the flush covers it). |
| 0x44B8..0x4CE7 | 0x830 | bytes | null | unknown | unknown | Sparse data; isolated values at `0x44B8` (`0x013F`), `0x4A22`, `0x4AE8..` (`F2 FD F9 C8 F8 D5` byte runs) | UNKNOWN | Uninterpreted. |
| 0x4CE8..0x4FFF (approx) | ~0x318 | bytes, stride-12 pattern | null | `0x080e533c`-style record mutator (static pattern only) | unknown | Repeating 12-byte cadence with `FF FF` pairs at record+0xA (e.g. `0x4CF0,0x4CFC,0x4D08…` every 12 bytes show `00 00 00 00 00 00 00 00 00 00 FF FF`-like records) | HYPOTHESIS | Cadence measured in Python over `0x4CF0..0x4F00`; aligns with the stride-`0xC` record code in `FUN_080e533c`. |
| 0x5000..0x5123 | 0x124 | bytes, 8-byte records | null (array base unresolved; code base in `0x080e5e40`/`0x080e60f4`) | `0x080e5e40` (sorted insert), `0x080cc9d8` (reset) | `0x080e60f4` (binary search) | Dense 8-byte records, e.g. `07001000ED008E71`, `0600D002ED008D71` repeating with varying IDs | HYPOTHESIS | Head of the sorted record table (populated entries). |
| 0x5124..0x5B03 (approx) | ~0x9E0 | 8-byte records | same array as above | `0x080e5e40`, `0x080cc9d8` | `0x080e60f4` | 316 aligned 8-byte slots from `0x5126`: 315 × `000000000000130D` pattern (as `13 0D 00 00 00 00 00 00` on the `0x5126` alignment) + 1 slot ending `43 00`; i.e. empty slots stamped with bytes `0x13,0x0D` | HYPOTHESIS | Empty-slot marker pattern; `0x13` byte matches the `\| 0x13` stamp in `FUN_080cc9d8`'s record-init loop. Count of slots (~316+) is compatible with the `0x180` (384) cap in `FUN_080e5e40`. Exact array start offset (0x5000 vs 0x5124) unresolved. |
| 0x5B04..0x6147 | 0x644 | bytes | null | unknown | unknown | Tail of record area (`0x5B04: 0x43`, `0x5B0E: 0xD8`, `0x5B10: 0x7F80`…), then sparse/zero | UNKNOWN | Uninterpreted transition zone. |
| 0x6148 | 4 | u32_le | null | unknown | unknown | `0x0000007B` (123) | UNKNOWN | Trailing scalar cluster begins. |
| 0x6164 | 4 | u32_le | null | unknown | unknown | `8` | UNKNOWN | |
| 0x6168 | 4 | u32_le | null | unknown | unknown | `0x50` (80) | UNKNOWN | Compare the `\| 0x50` field set in `FUN_080cc9d8` — coincidence not excluded. |
| 0x6170 | 4 | u32_le | null | unknown | unknown | `8` | UNKNOWN | |
| 0x6174 | 4 | u32_le | null | unknown | unknown | `0x58` (88) | UNKNOWN | |
| 0x6178 | 4 | u32_le | null | unknown | unknown | `1` | UNKNOWN | Candidate flag/counter. |
| 0x617C | 4 | u32_le | null | unknown | unknown | `0x000002D3` (723) | UNKNOWN | |
| 0x6180 | 2 (+2 pad) | u16_le | base+0x6180 (literal offset in `0x080ce2dc`) | `0x080ce2dc` (`& 7 \| (value << 3)`) | `0x080ce2dc` (`>> 3` → 2) | `0x0010` (→ field value 2) | CONFIRMED_STATIC (offset+packing from code; file value observed) | One of only two fields whose struct offset is literally in the code. Packed as `(field & 7) \| (value << 3)`, i.e. a 13-bit-ish counter sharing a `u16` with 3 low bits belonging to something else. In-file `u32` at `0x6180` is `0x00000010`. |
| 0x6184 | 4 | u32_le | null | unknown | unknown | `0x0000063C` (1596) | UNKNOWN | Last non-`0xFF` dword in the image. Candidate counter/checksum — tested and rejected as stored checksum for all §4.3 formulas. |
| 0x6188..0x7FFF | 0x1E78 (7800) | bytes (erased) | — (outside flush, inferred) | none | none | all `0xFF` | CONFIRMED_VERIFIED | Untouched SRAM. Proves no backup slot exists in the upper 24% of the medium in this sample. |
| (unresolved) | 2 | u16_le (stored checksum #1) | base+off (`_DAT_080e6994+_DAT_080e6998`, unresolved) | `0x080e697c` | `0x080e692c`, `0x080e0ee0` | not identifiable in file | CONFIRMED_STATIC (existence); UNKNOWN (offset/value) | See §4.2/§4.3. |
| (unresolved) | 2 | u16_le (stored checksum #2) | base+off (`_DAT_080e69b4+_DAT_080e69b8`, unresolved) | `0x080e699c` (from flush `0x080e69bc`) | `0x080e6954` | not identifiable in file | CONFIRMED_STATIC (existence); UNKNOWN (offset/value) | See §4.2/§4.3. |
| (unresolved) | bit array | bitflags | base+off in `0x080e64d0`/`0x080e6548` | `0x080e64d0` (set, then re-checksum) | `0x080e6548` | not localisable | CONFIRMED_STATIC | Index `id`: word `(id>>4)*2`, bit `id&0xF`. IDs used: `0x12,0x1B,0x32–0x37,0x47–0x4E,…`. |
| (unresolved) | 8-byte records + u16 count | sorted record table | base in `0x080e5e40`/`0x080e60f4` | `0x080e5e40` (insert, count++ capped `0x17F`) | `0x080e60f4` | candidate file region `0x5000..0x5B03` | CONFIRMED_STATIC (code); HYPOTHESIS (file location) | §3.5, §3.3. |

RAM mirror summary: the whole save struct lives in one contiguous RAM block (base unresolved; in the GBA memory map it must be EWRAM `0x02000000` or IWRAM `0x03000000` — the block is ≥ `0x6188` bytes, which fits EWRAM comfortably and IWRAM (32 KiB) only barely; EWRAM is the plausible home, graded `HYPOTHESIS`). The flush copies it verbatim, so every file offset above is also a struct offset. The two literal struct offsets recoverable from code are `+0x6180` (above) and the record-array/counter offsets inside `FUN_080ce2dc` expressed as `base + _DAT` (unresolved).

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states exist in this workspace (`states/` is empty), so every test below is specified as: mutate bytes in a copy of `cap-01-future-1.sav`, load in an emulator with the matching ROM, and observe (a) boot acceptance vs. blank-boot fallback (= `FUN_080e0ee0` gate outcome), (b) title/menu state, (c) the in-RAM struct (watch EWRAM once the base is located by searching RAM for `YUGIOHGX` after load — that search itself is step 0 and also resolves the RAM base address for all other tests).

**Checksum repair procedure (needed by most tests).** The exact repair cannot be written until the checksum parameters are known — determining them is itself the first fuzzing goal:

- *Step A (locate stored checksums):* flip one byte at a time in a data region (e.g. `0x100`), boot, and let the game itself re-save (trigger any §3.3 mutator, e.g. via normal play, then save). Diff the re-saved image against the pre-mutation image: bytes that changed beyond the flipped byte and beyond normal gameplay drift are the stored-checksum fields (and the 8-byte field, if offset ≠ `0x384E`). Repeat with a flip in a second, distant region (e.g. `0x5000`) to separate checksum #1's field from #2's (the flush updates only #2, mutators update only #1 — a flip that is repaired after a mutator-triggered re-checksum but before any flush belongs to #1's coverage).
- *Step B (solve seed/K/ranges):* with the stored offsets known, collect (region, stored) pairs from several self-repaired saves differing in a few known `u16`s. The recurrence `u ← ((u + w) & 0xFFFF) ^ K` can then be solved: brute `K` (65,536) × seed (65,536) is 2^32 in the worst case, but a single-word region perturbation gives `K` directly from the stored delta; verify the solved `(SEED, K, start, length)` by predicting the stored value on a held-out save. Only then is "repair" = recompute both checksums with the solved parameters and patch the two stored `u16`s.
- *Step C (validation-gate probe):* corrupt one byte *without* repair → prediction: `FUN_080e0ee0` fails → game treats save as invalid (blank/new-game boot, packet probe style `reverted_to_blank_boot: true`). Corrupt + repair → prediction: save accepted and the corrupted field's effect (below) is observable. This pair is the counterfactual that proves the checksum model.

Concrete mutation targets:

| # | Offset | Mutation | Checksum repair? | Predicted observable effect |
|---|---|---|---|---|
| 1 | `0x384E..0x3855` | Change one letter of `YUGIOHGX` (e.g. `Y→Z`) | No (first run) | Discriminates §4.1: if the boot gate rejects the save (blank boot), this is (or is inside) the validated 8-byte magic. If the save loads and only a deck/name display changes, it is a name field. |
| 2 | `0x384E..0x3855` | Same as #1 | Yes (after Step B) | If still rejected with valid checksums, the 8-byte compare is against this field with a fixed reference — magic confirmed and its exact expected bytes are the originals. If accepted, magic is elsewhere. |
| 3 | `0x3858` | `40 → 39` / `40 → 41` | Yes | If §5's deck reading is right: deck size changes (one card dropped from menus/duel deck, or an out-of-range read/garbage 41st card). No effect ⇒ count field misidentified. |
| 4 | `0x385A` | First deck `u16` `318 → 319` | Yes | One deck card changes identity in deck-edit/duel screens. No change ⇒ array is not a deck list. |
| 5 | `0x3856` | `0x6CFD → 0x6CFE` | No | If this is a stored checksum for the deck record: deck (or save) invalidated on load. If nothing happens, it is data, not integrity. |
| 6 | `0x0000` | `0x188 → 0x189` | No, then Yes | Unrepaired: expect gate rejection (proves offset 0 is inside a checksummed region). Repaired: watch which UI counter/record count moves by one. |
| 7 | `0x6180` | `0x10 → 0x18` (field `2 → 3` under `<<3` packing) | Yes | `FUN_080ce2dc` progression counter advances: expect the associated progression/date-like display or unlock state to step. Corrupting the low 3 bits (`0x10 → 0x11`) instead should affect a *different* packed field — the pair discriminates the packing. |
| 8 | `0x6184` | `0x63C → 0x63D` | No | If gate rejects: `0x6184` is inside checksum coverage (near-certain) — a negative control. Use its *repaired* variant to test whether it is itself a counter (some counter increments) vs. a stored checksum (Step A diff already answers this). |
| 9 | `0x5126+6` (one empty record) | `13 0D → 00 00` in a single empty 8-byte slot | Yes | If empty slots are stamped markers: slot becomes "occupied-by-null" — expect a phantom/blank entry in the corresponding list UI, or a search (`FUN_080e60f4`) anomaly. No effect ⇒ the `13 0D` pattern is inert default data. |
| 10 | `0x5000..0x5123` | Swap two adjacent 8-byte records (break sortedness) | Yes | `FUN_080e60f4` binary search should miss/mis-find a record that linear scan would find: an existing entry becomes unfindable in UI while its data is present. Confirms sorted-table + binary-search reading. |
| 11 | Bit array (locate via Step A / RAM search first) | Set one clear bit corresponding to `FUN_080e6548` ids `0x47..0x4E` | Yes | The associated unlock/achievement-like flag in `FUN_080ce2dc` reads as already-earned: its record-insert branch is skipped. |
| 12 | `0x6188` (first erased byte) | `FF → 00` | No | Prediction: **no effect at all** (outside the written image). Any effect falsifies the `0x6188` written-length inference. Negative control for slot geometry. |
| 13 | Whole image | Use `cap-00` (all `FF`) but write `YUGIOHGX` at `0x384E` only | No | Prediction: still blank boot (8-byte field alone insufficient; checksum #1 over an `0xFF` region will not match). If it *does* boot as valid, both the magic identity and the checksum model are wrong — highest-information single test. |

Every prediction above is falsifiable against boot/UI/RAM observation, and tests 1, 12, 13 require no knowledge of the checksum at all — they should be run first.

## Appendix: Methods & Reproducibility

- Byte analysis: Python (`pathlib`, `struct`, `hashlib`, `re`, `zlib`) over `saves/*.sav`; scripts `/tmp/analyze.py` and `/tmp/verify.py` (kept outside the deliverables). Key outputs are quoted in §1, §4.3, §5.
- Caller mapping: `ghidra/callgraph.json` (152-function graph) merged with a textual scan of `ghidra/decompiled.c` for `func_0x…`/`FUN_…` call sites attributed to enclosing `// 080xxxxx` headers. The two sources disagree for `FUN_080e697c` (callgraph: no callers; text: 7 call sites) and `FUN_080f1e1c` (callgraph: no callers; text: 1 call site in `FUN_080e69bc`); the text was trusted for direct calls because the callgraph demonstrably omits `func_`-spelled calls, and both readings are reported in §3.3.
- Confidence discipline: anything resting on an unresolved `_DAT_` literal is graded at most `CONFIRMED_STATIC`; anything resting on byte patterns alone is at most `HYPOTHESIS`; the checksum's numeric parameters and all gameplay semantics are `UNKNOWN` until the §6 experiments are run.
