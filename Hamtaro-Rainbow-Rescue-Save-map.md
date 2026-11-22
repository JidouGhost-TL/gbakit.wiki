> **[← Back to Hamtaro - Rainbow Rescue](Hamtaro-Rainbow-Rescue)** · **[Save Data Index](Save-Data)** · Release Key: `A84E-r0-2e3a8e3962c9d5fb` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/hamtaro-rainbow-rescue/hamtaro-rainbow-rescue.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hamtaro-rainbow-rescue/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — Hamtaro - Rainbow Rescue (USA) (Proto) (2003-07-29)

Release key `A84E-r0-2e3a8e3962c9d5fb`. Game code `A84E`. ROM SHA-256 `2e3a8e3962c9d5fb0b7df6eff828995c9630a04d659945f797985e1a77fe053f`.

All findings below derive only from the workspace corpus: `saves/sav-00-f990.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (191 functions), `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, plus standard GBA hardware addresses from the packet. No third-party game-specific source was used.

Key evidence files: `PACKET.md`, `sav-00-f990.sav`, `hexdump_and_diffs.txt`, `save_related_functions.c`, `decompiled.c`, `callgraph.json`.

## 1. Executive Summary & Overall Confidence

Overall confidence: **MEDIUM**.

Proven to a high standard (code **and** `.sav` bytes agree):

- The medium is SRAM. The only save I/O in the traced corpus addresses `0x0E000000` (GBA SRAM base) with length `0x4000`. No Flash command sequence (`0x5555`/`0x2AAA`), no EEPROM/DMA3 (`0x0D000000`, `0x040000D4`), and no other save bus appears anywhere in `ghidra/decompiled.c`.
- The `.sav` file is 32768 bytes and consists of two byte-identical `0x4000`-byte (16384-byte) halves. Python `data[:0x4000] == data[0x4000:]` is `True`, with 0 differing bytes.
- A 32-bit little-endian additive checksum is **verified** on both halves. It is the sum, modulo 2^32, of all 4095 u32le words at copy offsets `0x0000..0x3FFB`, stored as u32le at copy offset `0x3FFC`. Computed `0x2FB796B5` equals stored `0x2FB796B5` (`b5 96 b7 2f`) in both copies. See Section 4 for the full verification output and the falsified alternatives.
- A 40-byte (`0x28`) signature region exists in the save and matches the exact length passed to the SRAM verify routine in the loader. It decodes as Shift-JIS title text. See Section 4.
- The traced save architecture is a boot-time validate-or-repair path, not a demonstrated gameplay save path. `FUN_0809dbe4` verifies signature and checksum, and rewrites the entire `0x4000` region from an in-RAM template when validation fails.

What remains open, and why confidence is not HIGH:

- Only one `.sav` sample is available. It is dominated by default/sentinel patterns (999, `0xFFFF`, `0xFF`, `2`, zero). Few, if any, fields can be tied to specific gameplay progress.
- Ghidra did not resolve literal-pool values. Every `_DAT_0809xxxx` / `uRam0809xxxx` operand is a placeholder. The exact RAM mirror base of the save struct (the template source passed to the writer) is therefore **not recoverable** from this corpus.
- Symmetrically, the on-save offset of the signature and of the 4-byte status word read by the loader cannot be proven from code alone. The signature offset is inferred from the unique 40-byte text region in the save (strong, but labelled accordingly).
- No traced function other than the repair path ever flushes the save struct. How gameplay progress would normally be written back is **not in the traced corpus** (191 functions, trace-guided, not the whole ROM). Claiming gameplay writers for individual fields would be fabrication.
- The origin of the second identical half is unexplained by traced code, which only ever addresses SRAM base `0x0E000000` for `0x4000` bytes. Backup copy, emulator/hardware mirroring, and untraced code are all still possible.
- There is no distinguishable generation/sequence counter. Both halves are identical, so no selection rule can be observed.

Static-only sub-confidences: checksum HIGH, signature HIGH-on-bytes/MEDIUM-on-offset, field semantics LOW, slot selection LOW.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM (`sram`) | Sole bus address `0x0E000000`; SDK save tag below |
| SDK tag (from PACKET) | `SRAM_V112@5172640` | Packet §1; the three SRAM primitives sit in the `0x081684xx` library cluster |
| File size | 32768 bytes (`0x8000`), SHA-256 `8bba8b570bb9cce6b6e31cd90d329fc7614fb134d632af4d746a18fc6d06c127` | Python on `saves/sav-00-f990.sav`; also matches the 32768 bytes in `hexdump_and_diffs.txt` |
| Observed background fill | `0x00` (27132 of 32768 bytes) | Python byte histogram: `0x00` ×27132, `0xE7` ×2040, `0x03` ×2040, `0xFF` ×1204 |
| Active (non-zero) span per half | Copy offsets `0x1C00..0x3FFF` (first non-zero byte at relative `0x1C00`) | Python scan; `hexdump_and_diffs.txt` lists the same active ranges starting at `0x1c20` |
| Copy geometry | 2 copies × `0x4000` bytes: copy 0 at file `0x0000`, copy 1 at file `0x4000` | Halves byte-identical (0 diffs) |
| Per-copy layout size | `0x4000` bytes exactly | Writer `FUN_0809e00c(..., 0x0E000000, 0x4000)`; checksum reader loops over `0x4000` bytes |
| Magic/signature | 40-byte Shift-JIS title at copy offset `0x3A04` | Section 4 |
| Checksum | sum32le over copy `0x0000..0x3FFB`, stored u32le at copy `0x3FFC` | Section 4 (verified) |
| Generation/sequence counter | None identified | No word differs between copies; candidates at `0x1C20`=1, `0x2C18`=1, `0x2C1C`=2 are identical in both copies and have no code-side counter behaviour traced |
| Selection rule | **Unknown** | Traced code only ever reads/writes SRAM base. No copy-index comparison, no "newer copy wins" logic exists in the corpus |

Redundancy assessment:

- The duplication is real in the file: two complete, independently checksummed copies (each carries its own valid trailing checksum word, and both checksums pass in isolation).
- Traced code gives no writer for the second copy and no reader that ever touches it. Three hypotheses remain, none proven:
  1. **Backup copy** written by code outside the 191 traced functions.
  2. **Mirroring**: a 16 KiB physical/imaged SRAM mirrored across the 32 KiB window by the cartridge or emulator, so one `0x4000` write appears twice.
  3. **Imaging artefact**: the capture tool duplicated the 16 KiB image into a 32 KiB `.sav` file.
- The fuzzing plan in Section 6 includes a discriminator test (corrupt copy 1 only) for exactly this question.
- Internal to one copy, there is no A/B sub-slotting: the checksum, signature, and all field regions occur exactly once per copy, and the loader validates the single base image as a whole. On failure it does not fall back to a second in-copy image; it rewrites the whole `0x4000` bytes from the RAM template.

Save-state pairing (from `states/*.identity.json`, same ROM SHA-256 throughout): `sav-00-pre.ss` frame 1 (`866f41f758958782…`), `sav-00-post.ss` frame 990 (`53fe992a5ad14dd9…`), `gameplay.ss` frame 990 (identical state hash to `sav-00-post.ss`), `final.ss` frame 2427 (`7df441ebc05507b7…`). The `.sav` snapshot is labelled `f990`, i.e. frame 990, matching `sav-00-post.ss`/`gameplay.ss`.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 How callers were mapped (method)

Two independent routes were used and cross-checked:

1. `ghidra/callgraph.json` `callers`/`callees` arrays (static C + runtime direct calls).
2. Full-text search of `ghidra/decompiled.c` for both spellings of every call, `FUN_0809dea0(...)` and `func_0x0809dea0(...)`.

Route 2 is essential: Ghidra emitted many direct calls as `func_0x…` placeholders, and `callgraph.json` records **no callees** for exactly the save-core functions (`0x0809dbe4`, `0x0809dea0`, `0x0809e00c`, `0x08168490`, `0x081684f4`, `0x08168564` all show empty `callees`/`callers` there). Every caller/callee claim below was confirmed in the decompiled bodies. Literal-pool operands (`_DAT_…`, `uRam…`) are unresolved in this corpus, so no RAM address is invented anywhere below; where an address matters it is marked unresolved.

### 3.2 Low-level hardware I/O drivers (SRAM primitives, `0x081684xx` library cluster)

All three primitives first program a wait-state register with the pattern `*reg = *reg & mask | 3` (SRAM wait bits set to the slowest setting, consistent with byte-wise SRAM access), then execute a small routine copied onto the stack (source copied halfword-by-halfword from a `^ 1` Thumb address) via the trampoline `func_0x0816860c(a, b, len, stack_code + 1)`. Executing the access loop from RAM while wait states change is the classic SRAM-library shape, matching the `SRAM_V112` tag.

- `FUN_08168490` (`0x08168490`) — **SRAM read / generic copy-in**. Signature as used: `(src, dst, len)`. Evidence: in the checksum verifier it is called as `func_0x08168490(0x0E000000 + chunk, buffer, 0x400)`; in the loader as `func_0x08168490(unresolved_addr, &stack_word, 4)`; in the writer as `func_0x08168490(ram_src, buffer, 0x100)`. Callers (textual, exhaustive): `0x0809dbe4`, `0x0809dea0`, `0x0809e00c`. No others in 191 functions.
- `FUN_081684f4` (`0x081684f4`) — **SRAM byte write**. Its body is an explicit byte loop, `while (len-- != -1) *dst++ = *src++;`, after the same wait-state setup. Byte-at-a-time store is mandatory for GBA SRAM. Sole caller: `0x0809e00c`, as `func_0x081684f4(buffer, sram_dst, 0x100)`.
- `FUN_08168564` (`0x08168564`) — **SRAM verify/compare**. Same stub-copy shape as `FUN_08168490` but returns the trampoline result (`int`). Sole caller: `0x0809dbe4`, twice, both times with length `0x28` (40). A zero return is treated as "region matches".

Explicitly excluded drivers (searched across all 191 bodies, zero hits): Flash unlock/command writes (`0x5555`, `0x2AAA`), Flash/EEPROM base `0x0D000000`, DMA3 registers (`0x040000D4`). `FUN_081686d4` (in the pre-extracted seed file) contains the constant `0xE0000000` only as a sign/rotate mask inside a software division routine; it is **not** an SRAM driver and is a false positive of address-pattern seeding. Likewise the `| 3` in `FUN_08090354` modifies a game object's byte field (`param_1 + _DAT_…`), not WAITCNT.

### 3.3 Checksum verifier — `FUN_0809dea0` (`0x0809dea0`)

Role: `read` + `checksum`. Sole caller: `0x0809dbe4` (textual; callgraph lists no callers because the call is a `func_` placeholder).

Behaviour, from the body in `save_related_functions.c`:

1. Allocates a `0x400`-byte scratch buffer via `FUN_08082d74(0x400, 1, …)` (heap allocator wrapper, §3.6).
2. Loops over the SRAM image in 16 chunks of `0x400` bytes: source starts at `0x0E000000`, advances `+0x400`, budget starts at `0x4000` and is decremented by an unresolved literal (consistent with `-0x400`) until zero. Each chunk is read with `FUN_08168490(sram_ptr, buffer, 0x400)`.
3. Accumulates a 32-bit sum (`iVar3 = iVar3 + word`) over the chunk's u32 words. The Ghidra rendering of the unrolled inner loop is partially garbled (a rotating `iVar4` guard on each unrolled lane), but the accumulated quantity is the plain sum of u32le words; this is proven independently by the `.sav` verification in Section 4, which reproduces the stored word exactly. The garbled guard is a decompiler artefact to be aware of, not a different algorithm: any per-lane skipping would not reproduce the stored value.
4. Frees the buffer via `FUN_08082d5c` and reads a stored 4-byte word with `FUN_08168490(unresolved_addr, &stack_word, 4)`. The unresolved address is, by elimination, the trailing word of the image (SRAM base + `0x3FFC`): that is the only word whose value equals the computed sum in the real file.
5. Returns the boolean `computed == stored` (returned through the usual unrecovered-jumptable tail).

### 3.4 Whole-image SRAM writer — `FUN_0809e00c` (`0x0809e00c`)

Role: `write` / `serialize`. Sole caller: `0x0809dbe4`, as `func_0x0809e00c(unresolved_ram_src, 0x0E000000, 0x4000)`.

Behaviour: allocates a `0x100`-byte staging buffer (`FUN_08082d74(0x100, 1, …)`); for each `0x100`-byte page of the `0x4000` length it copies RAM→buffer with `FUN_08168490(src, buffer, 0x100)` then buffer→SRAM with the byte writer `FUN_081684f4(buffer, dst, 0x100)`, advancing both pointers; frees with `FUN_08082d68`. This is a complete-image flush: there is no partial/field-level SRAM write anywhere in the corpus.

### 3.5 Validate-or-repair loader — `FUN_0809dbe4` (`0x0809dbe4`)

Role: `deserialize`-side validation + conditional `serialize`. Sole caller: `0x08112284` (confirmed in both callgraph and body text).

Behaviour:

1. `iVar1 = FUN_08168564(unresolved_a, unresolved_b, 0x28)` — verify a 40-byte region (signature, Section 4).
2. `ok = FUN_0809dea0()` — checksum over the whole `0x4000` image.
3. If the image does not fully validate (`iVar1 != 0` or checksum false), or a separately read 4-byte status word (`FUN_08168490(unresolved, &stack, 4)`) differs from an unresolved RAM-side expected word, it repairs: `FUN_0809e00c(unresolved_ram_template, 0x0E000000, 0x4000)` rewrites the entire image from the in-RAM template struct.
4. After repair it re-verifies the 40-byte region and the checksum, then reads a 4-byte word (`FUN_08168490(unresolved, &stack, 4)`, or an unresolved RAM word on the other branch) and returns that word as its result.
5. On the already-valid path it returns the word read in step 3's comparison without rewriting.

Interpretation limits: because the literal pool is unresolved, the RAM template base, the signature's SRAM offset as seen by code, the status word's offset, and the numeric return values cannot be read off the code. The returned word behaves as a small status/mode value at its sole caller (next section). It is **not** proven to be any specific field in the field map; candidate on-save words are listed in Section 5 with `UNKNOWN` writer attribution.

### 3.6 Sole traced caller — `FUN_08112284` (`0x08112284`), and what it mutates

Callgraph and textual search agree: `FUN_08112284` is the **only** caller of `FUN_0809dbe4`, and nothing in the corpus calls `FUN_08112284` (it is reached through an unrecovered jumptable/function-pointer dispatch, like most scene constructors here).

What it does around the save call (all mutations are to its own heap/scene object at `param_1`, **not** to the save struct):

- Constructs the object: `FUN_08082f74(param_1, param_2)` (list-node init), stores a vtable-like pointer at `param_1 + 0x18`, copies data from `0x06000000` (VRAM) via the SWI wrapper `func_0x08168420`, allocates sub-objects via `FUN_08082d84` + `FUN_0808a138` (stored at `+0x1C`) and `FUN_08082d84` + `FUN_080b716c` (stored at `+0x50`), zeroes fields `+0x28..+0x4C`, stores `param_4` at `+0x74`.
- Calls `uVar5 = FUN_0809dbe4()`.
- Branches on the returned status word against one unresolved constant (`_DAT_08112358`): equal → sets `*(u16*)(param_1+0x78) = 2` and `*(u8*)(param_1+0x7A) = 1`; zero (and not greater than the constant) → sets `*(u16*)(param_1+0x78) = 1` and `*(u8*)(param_1+0x7A) = 0`; anything else → error path: disposes the object (`func_0x081123d8(param_1, 3)`), builds a replacement via `FUN_08082d84(0x30, …)` + `func_0x0809e2bc(...)`, and returns early.
- On success it also zeroes `+0x7B..+0x84`, picks `FUN_080829f8(2, 0x3C, 0)` when `*(int*)(param_1+0x74) == 0xD` else `FUN_080829f8(2, 0x1E, 0)`, then initialises display lists in `FUN_08111f88(param_1)`.

So the loader's result selects between (at least) two operating modes and an error scene. That is consistent with "save absent/fresh" vs "save present" vs "save corrupt", but the exact mapping of return values to modes is **not** provable here (the compared constant and the loader's returned word are both unresolved). This caller does not mutate the in-RAM save struct at all in the traced body; it consumes only the validation result.

### 3.7 Heap helpers on the save path (not save functions)

`FUN_08082d74` and `FUN_08082d84` are wrappers over the allocator `FUN_08082cac`; `FUN_08082d5c` and `FUN_08082d68` are wrappers over the free routine `FUN_08082c10`. `FUN_08082cac` walks a block list, splits blocks, and returns `block + 0x10`; `FUN_08082c10` merges/returns blocks and validates block sizes against `0x80000`. These are generic heap services. They have many callers across the game (e.g. `FUN_08082d74` is called from `0x08090354`, `0x08110bcc`, `0x081111d8`, `0x08111f88`, and many more; `FUN_08082d5c` likewise). Only three uses are on the save path: the `0x400` checksum buffer and the `0x100` writer buffer, plus their frees. The remaining callers (sprite/object/scene constructors such as `FUN_08111f88`, which allocates the `0x1E`-entry tables it fills with constants `0x1000..0x1107` etc.) allocate ordinary game objects and never touch SRAM. Listing them as "save callers" would be wrong; they are included here only to close the seed file's caller lists.

### 3.8 Caller-chain summary

- Load/validate chain (the only entrance): `[scene dispatch] → 0x08112284 → 0x0809dbe4 → {0x08168564 (verify 0x28), 0x0809dea0 (checksum) → 0x08168490 (read) + 0x08082d74/0x08082d5c (alloc/free)}`.
- Repair chain (only writer): `0x0809dbe4 → 0x0809e00c → {0x08168490 (RAM→buffer), 0x081684f4 (buffer→SRAM byte write), 0x08082d74/0x08082d68 (alloc/free)}`, writing all `0x4000` bytes from the unresolved RAM template base to `0x0E000000`.
- No other caller of any SRAM primitive exists in the 191 traced functions. In particular there is **no** traced "gameplay progress → mutate RAM save struct → flush" chain. Either that path lives in untraced code, or progress is only ever persisted via this validate/repair image. The corpus cannot distinguish these; both are stated as open questions.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Checksum (CONFIRMED_VERIFIED)

- Algorithm: `sum32_le` — unsigned 32-bit wrapping sum of little-endian u32 words. No seed, no complement, no final XOR.
- Covered range: copy offsets `0x0000..0x3FFB` inclusive (4095 words). The leading `0x0000..0x1BFF` are all zero in this sample, so the sum also equals the sum over `0x1C00..0x3FFB`; the code-side loop covers the full `0x4000` image in 16 × `0x400`-byte chunks, with the stored word itself excluded from the accumulated quantity (as the match proves).
- Stored: copy offset `0x3FFC`, 4 bytes, little-endian. File offsets `0x3FFC` (copy 0) and `0x7FFC` (copy 1).
- Code proof: `FUN_0809dea0` (§3.3) accumulates `iVar3 += word` over every chunk read from `0x0E000000`, then compares against a 4-byte word read back from the image; `FUN_0809dbe4` treats a false result as "rewrite the image".
- Python verification (run in this workspace against the real file):

```text
file: saves/sav-00-f990.sav  size=32768  sha256=8bba8b570bb9cce6b6e31cd90d329fc7614fb134d632af4d746a18fc6d06c127
copy0 @0x0000: stored_le=0x2fb796b5 (bytes b5 96 b7 2f)
  sum32_le over 0x0000..0x3ffb = 0x2fb796b5  match=True
copy1 @0x4000: stored_le=0x2fb796b5 (bytes b5 96 b7 2f)
  sum32_le over 0x0000..0x3ffb = 0x2fb796b5  match=True
halves byte-identical: True (0 differing bytes)
```

Reproduction snippet:

```python
import struct
data = open('saves/sav-00-f990.sav','rb').read()
for base in (0x0000, 0x4000):
    seg = data[base:base+0x4000]
    stored = struct.unpack_from('<I', seg, 0x3FFC)[0]
    computed = sum(struct.unpack_from('<4095I', seg, 0)) & 0xFFFFFFFF
    print(hex(base), hex(stored), hex(computed), stored == computed)
# -> 0x0 0x2fb796b5 0x2fb796b5 True ; 0x4000 0x2fb796b5 0x2fb796b5 True
```

Falsified alternatives (same file, copy 0): including the stored word in the sum gives `0x5F6F2D6A` (no match); CRC-32 of `0x0000..0x3FFB` gives `0xB7EE5B0A` (no match); XOR of u32le words gives `0x0E06350D`; sum of u16le gives `0x012EC5BD`; byte sum gives `0x00061498`. The additive u32le sum excluding the stored word is the unique match among standard candidates, and the chance of an accidental 32-bit hit in both copies is negligible.

Endianness note: the stored bytes `b5 96 b7 2f` read as big-endian would be `0xB596B72F`, which the sum does not produce; little-endian is correct.

### 4.2 Magic signature (bytes CONFIRMED_VERIFIED, code link CONFIRMED_STATIC)

- Location: copy offset `0x3A04`, length `0x28` (40) bytes. File offsets `0x3A04` (copy 0) and `0x7A04` (copy 1), identical in both.
- Bytes (hex): `82c682c182c682b1836e838091be98598253814682c982b682a282eb91e58d73906982c582bf82e3`
- Decoding (Shift-JIS / CP932): `とっとこハム太郎４：にじいろ大行進でちゅ` — the Japanese title string ("Tottoko Hamtaro 4: Nijiiro Daikoushin Dechu"). It is the only text-like run in the file; an ASCII scan (`[\x20-\x7e]{4,}`) finds nothing.
- Code link: `FUN_0809dbe4` calls the SRAM verify routine `FUN_08168564(a, b, 0x28)` before and after any repair, and a non-zero (mismatch) result triggers the whole-image rewrite. The length `0x28` matches this region exactly, and this is the only 40-byte non-trivial, non-sentinel region in the image, which makes it the overwhelmingly likely verified region. The caveat: the verify operands are unresolved literal-pool placeholders, so the code side cannot be tied to offset `0x3A04` by address. Confidence is therefore `CONFIRMED_STATIC` for the code link (not `CONFIRMED_VERIFIED`), while the bytes themselves and their presence in both copies are verified.
- Either operand order is possible from the corpus (SRAM region vs RAM/ROM expected string, or SRAM vs the RAM template's copy of the same field). Functionally it does not matter: corruption of these 40 bytes in SRAM is exactly what the loader detects and repairs.
- No other magic was found: no ASCII signature, no `0xFF`-framed header magic, and the image start (`0x0000..0x0027`) is all zero, ruling out a header-string check at offset 0.

## 5. Complete Field Map Table

Offsets are **copy-relative** (add `0x4000` for copy 1 at file offset `0x4000`; every value below was observed identically in both copies). The RAM mirror column is `null`/unknown for every field: the template base is an unresolved `_DAT_0809dc7c`-class placeholder, and no field-level RAM access is traced. "Writer" for all payload fields is the whole-image flush `0x0809e00c` via `0x0809dbe4` (template copy); field-specific gameplay writers are **unknown** (§3.8). Readers for all fields are the whole-image validator `0x0809dea0` (checksum) plus the `0x28` verify in `0x0809dbe4` where noted.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` | `0x1C00` (7168) | bytes (zero) | null (unresolved template base +0x0000) | `0x0809E00C` via `0x0809DBE4` (whole-image flush) | `0x0809DEA0` (checksum covers it) | All `0x00` in both copies | CONFIRMED_STATIC | Delimited by first non-zero byte at `0x1C00` in byte scan; part of the `0x4000` image written/read as one unit. Semantics (reserved vs zeroed fields) unknown. |
| `0x1C00` | `0x20` (32) | bytes (zero) | null | as above | as above | All `0x00` | CONFIRMED_STATIC | Preamble of the active region; boundary is structural (scan), not code-derived. |
| `0x1C20` | 4 | u32_le | null | as above; no specific writer traced | `0x0809DEA0` (in checksum range) | `0x00000001` (bytes `01 00 00 00`) | HYPOTHESIS | Only non-zero word in the header area. Candidates: format/version flag, entry count, or the loader's returned status word — the loader reads one standalone u32 (`FUN_08168490(...,4)`) but its offset is unresolved, so this identification is not proven. Updated only via whole-image template flush in traced code. |
| `0x1C24` | `0x40` (64) | bytes (zero) | null | as above | as above | All `0x00` | CONFIRMED_STATIC | Zero gap between the `0x1C20` word and the sentinel array at `0x1C64`. |
| `0x1C64` | `0xFB4` (4020) | bytes; repeating pattern (see note) | null | as above | as above | 34 blocks of 30×u16le `0x03E7` (999), i.e. `e7 03` ×30 = 60 bytes, each followed by 60 zero bytes; blocks at `0x1C64 + i*0x78` for i=0..33; the 34th block's following 60 bytes are the next fields (`0x2C18` onward) | HYPOTHESIS (pattern CONFIRMED_VERIFIED as bytes) | Pattern extracted by exact-match scan for `(e7 03)×30` (34 hits, stride `0x78`=120). Interpretation as 34 records of 120 bytes (60 used + 60 zero) vs interleaved arrays cannot be decided from one default-heavy sample. `999` reads as an "unset" sentinel. Whole-image flush only. |
| `0x2C18` | 4 | u32_le | null | as above | as above | `0x00000001` | HYPOTHESIS | First word after the sentinel array. Small-enum candidate (mode/count/version) or part of the 34th record's tail. Same status-word caveat as `0x1C20`. |
| `0x2C1C` | 4 | u32_le | null | as above | as above | `0x00000002` | HYPOTHESIS | Second small word after the array. Pair `1, 2` with `0x2C18` suggests enum/count fields; semantics unknown. |
| `0x2C20` | `0x3B` (59) | bytes (zero) | null | as above | as above | All `0x00` | CONFIRMED_STATIC | Zero gap up to the `0xFF` run starting `0x2C5B` (scan-delimited). |
| `0x2C5B` | 451 | bytes (`0xFF` sentinel run) | null | as above | as above | All `0xFF`, `0x2C5B..0x2E1D` inclusive | HYPOTHESIS (bytes CONFIRMED_VERIFIED) | Maximal `0xFF` run measured exactly (start `0x2C5B`, length 451). Odd length suggests byte-sized "empty slot" sentinels (e.g. ID tables) inside the template, not erased SRAM — this image was written by the template flush, whose source contains these `0xFF`s. |
| `0x2E1E` | `0x1C6` (454) | bytes (zero) | null | as above | as above | All `0x00` | CONFIRMED_STATIC | Zero gap between sentinel runs (scan-delimited). |
| `0x2FE4` | `0xC0` (192) | 48 × (u16_le `0xFFFF`, u16_le `0x0000`) | null | as above | as above | `ff ff 00 00` repeated 48 times | HYPOTHESIS (pattern CONFIRMED_VERIFIED) | Parsed as 48 two-halfword entries from `0x2FE4` to `0x30A3`. `0xFFFF` reads as an unset ID paired with a zero value; field semantics unknown. |
| `0x30A4` | `0xE0` (224) | 56 × u32_le `0x000000FF` (byte `0xFF` in 4-byte stride) | null | as above | as above | `ff 00 00 00` repeated 56 times, `0x30A4..0x3183` | HYPOTHESIS (pattern CONFIRMED_VERIFIED) | 4-byte stride is exact over the whole span. Could equally be 56 byte-flags with 3-byte records padding; type is a structural guess. |
| `0x3184` | 4 | u32_le | null | as above | as above | `0x11111111` (bytes `11 11 11 11`) | HYPOTHESIS | Nibble-repeated pattern suggests packed 4-bit fields (eight nibbles of `0x1`) rather than a scalar; no code-side access traced. |
| `0x3188` | 4 | u32_le | null | as above | as above | `0x0000000F` (bytes `0f 00 00 00`) | HYPOTHESIS | Follows the nibble field; could be a 4-bit count/mask (`0xF`) or the low nibble-field's tail. Alignment with `0x3184` as one 8-byte bitfield block is plausible but unproven. |
| `0x318C` | `0x15F` (351) | bytes (zero) | null | as above | as above | All `0x00`, `0x318C..0x32EA` | CONFIRMED_STATIC | Zero gap (scan-delimited). |
| `0x32EB` | 1 | u8 | null | as above | as above | `0x07` | UNKNOWN | Single byte immediately before the record array. Could be a count (=7) for a preceding structure, or the top byte of a u32le at `0x32E8` (`0x07000000`) — alignment is ambiguous and no code resolves it. Do not treat as a proven standalone field. |
| `0x32EC` | `0x5C4` (1476) | 123 × 12-byte records: u32_le `2`, u32_le `0`, u32_le `0` | null | as above | as above | Every record identical: `02 00 00 00 00 00 00 00 00 00 00 00`; records at `0x32EC + i*12`, i=0..122, ending `0x38B0` exclusive | HYPOTHESIS (pattern CONFIRMED_VERIFIED) | Stride-12 parse is exact (123 records, first u32 always 2, rest zero). The leading `2` reads as a default type/state enum per entry. Semantics (items, flags, events) unknown. |
| `0x38B0` | `0x154` (340) | bytes (zero) | null | as above | as above | All `0x00`, up to `0x3A03` | CONFIRMED_STATIC | Zero gap before the signature (scan-delimited). |
| `0x3A04` | `0x28` (40) | bytes (Shift-JIS text) | null | as above | `0x0809DBE4` via `0x08168564` verify (CONFIRMED_STATIC link) + `0x0809DEA0` | `82c682c1…82e3` = `とっとこハム太郎４：にじいろ大行進でちゅ` | CONFIRMED_STATIC (bytes CONFIRMED_VERIFIED) | Section 4.2. The game's integrity signature: mismatch triggers whole-image rewrite. |
| `0x3A2C` | `0x5D0` (1488) | bytes (zero) | null | as above | `0x0809DEA0` (in checksum range) | All `0x00`, up to `0x3FFB` | CONFIRMED_STATIC | Trailing zero space between signature and checksum word (scan-delimited). |
| `0x3FFC` | 4 | u32_le (checksum) | null | Computed/maintained by the save logic; stored word read by `0x0809DEA0` via `FUN_08168490(unresolved, &w, 4)` — that unresolved address is identified as this offset by elimination (only matching word) | `0x0809DEA0`, `0x0809DBE4` | `0x2FB796B5` (bytes `b5 96 b7 2f`); identical at file `0x7FFC` | CONFIRMED_VERIFIED | Section 4.1. Sum (mod 2^32) of 4095 u32le words at `0x0000..0x3FFB`. Any payload edit requires recomputing and rewriting this word (in each copy that should validate). |

Notes on the map:

- Every payload field above is duplicated at `+0x4000` in copy 1 with identical bytes, including its own checksum at `0x7FFC`. The map describes one logical image of `0x4000` bytes.
- Because the single sample is template-dominated, most "fields" are delimited **structurally** (sentinel runs, exact strides, zero gaps), not semantically. A second save with real progress would likely split several `bytes` rows into meaningful sub-fields; conversely some rows above (notably `0x1C64` records and the `0x32EB` byte) may merge into neighbours.
- No field has a proven RAM mirror address, a proven field-specific writer, or proven gameplay semantics in this corpus. Those columns are honestly `null`/unknown rather than guessed.

## 6. Save Fuzzing & Counterfactual Verification Plan

General repair rule for every mutation that must survive loading: after editing payload bytes, recompute the checksum for each affected copy — `stored = sum(u32le words at copy 0x0000..0x3FFB) mod 2^32`, written u32le at copy `0x3FFC` (and `0x7FFC` for copy 1) — **in both copies unless the test deliberately desynchronises them**. Keep the 40-byte signature intact unless the test targets it. Reload protocol: use `states/sav-00-pre.ss` (frame 1) as the cold-boot entry so the loader at `0x08112284`/`0x0809dbe4` actually runs against the mutated `.sav`, and `states/sav-00-post.ss` / `states/gameplay.ss` (frame 990, identical hashes) as the known-good reference behaviour; `states/final.ss` (frame 2427) gives a longer-run observation window. Observe: (a) whether the save survives or is silently reset to template, (b) title/menu/UI differences versus the blank-boot and known-good boots named in the packet's cold-reload probe, (c) any RAM-visible change if the harness exposes memory.

| # | Target (copy-relative) | Mutation | Checksum repair? | Predicted observable effect |
|---|---|---|---|---|
| 1 | `0x3FFC` (copy 0 only) | Flip one byte of the stored checksum; leave payload untouched | No (this is the fault) | Loader's `FUN_0809dea0` comparison fails → `FUN_0809dbe4` rewrites the whole image from the template. Prediction: any prior progress is gone on reload; post-load `.sav` equals the default template and checksum is self-consistent again. Proves the checksum gate and the repair path end-to-end. |
| 2 | `0x3A04..0x3A2B` signature | Change one byte (e.g. `0x3A04`: `0x82`→`0x83`) | Yes (recompute, otherwise test 1's effect masks this one) | Verify `FUN_08168564(...,0x28)` fails even with a valid checksum → same whole-image rewrite as test 1. If the save instead loads, the verified region is **not** at `0x3A04` and the signature hypothesis (Section 4.2) is falsified — move the probe in 4-byte steps across `0x0000..0x4000`. Discriminates the signature offset independently of the checksum. |
| 3 | Copy 1 only (`0x4000..0x7FFF`) | Corrupt copy 1 payload and leave its checksum stale; keep copy 0 pristine | No | If traced code tells the whole story (base-only access), behaviour is **identical to known-good**: copy 1 is never read. If the game instead repairs, falls back, or behaves differently, copy 1 is a real backup read by untraced code. This is the discriminator for the slot/redundancy question in Section 2. Also do the mirror image (corrupt copy 0 only, repair copy 0's checksum): if the game then uses copy 1's data, a selection rule exists. |
| 4 | `0x1C20` u32 | Set `1` → `0`, then separately `1` → `2` | Yes, both copies | If this word is the loader's returned status/mode word, expect the `0x08112284` mode branch (object fields `+0x78`/`+0x7A` = 1 vs 2, or the error path) to change: different menu/scene mode after boot, or the error object. No visible change would demote it to an ordinary data field. Most informative single-word probe in the header area. |
| 5 | `0x2C18` / `0x2C1C` u32s | Set `1`→`0` and `2`→`3` (separately) | Yes | Same logic as test 4 for the small-enum pair after the sentinel array. A mode/count change localises which of the three small words (`0x1C20`, `0x2C18`, `0x2C1C`) the loader or game logic actually consumes. |
| 6 | `0x1C64` sentinel array | In record 0, set the first u16 `999`→`0`; then in a second run set all 30 u16s of record 0 to `0..29` | Yes | If these are per-entry scores/times/IDs with `999` = unset, expect one UI entry (ranking, collection, minigame record) to become populated/changed while others stay unset. No change anywhere suggests pure padding/template filler. Repeat on the last record (index 33, at `0x2BDC`) to check the record count boundary. |
| 7 | `0x2C5B..0x2E1D` `0xFF` run | Set the first byte `0xFF`→`0x00`, then a mid-run byte (`0x2D00`) likewise | Yes | If these are empty-slot IDs, one slot should appear occupied/default-filled in the relevant UI list. No effect → sentinel filler inside a larger zeroed structure. |
| 8 | `0x2FE4` pairs | Set entry 0's `0xFFFF`→`0x0001` | Yes | Tests the 48-entry (ID, value) table reading: one entry should become "present" wherever this table surfaces. Changing the paired zero halfword to `0x0063` in a follow-up tests whether the second halfword is a count/amount. |
| 9 | `0x30A4` stride-4 `0xFF`s | Set entry 0's `0xFF`→`0x01` | Yes | Tests the 56-entry byte-flag reading against alternative parses (u32 flags). UI/flag change confirms an entry boundary at 4 bytes; no change weakens it. |
| 10 | `0x3184`/`0x3188` nibble fields | Set bytes `11 11 11 11 0F` → `22 22 22 22 02` | Yes | If packed 4-bit fields, expect several small settings/unlocks to change at once (nibble granularity). A single scalar change instead would favour the u32 reading. |
| 11 | `0x32EC` record array | Set record 0's first u32 `2`→`0`, then separately `2`→`5`; also set record 122 (last, at `0x38A4`) the same way | Yes | Tests the 123×12-byte record table and its `2` = default-state reading. A per-entry state change (first or last record only) confirms record boundaries and count 123; a crash/hang would indicate the value is an index/enum with a validated range — record it and revert. |
| 12 | `0x32EB` byte | Set `0x07`→`0x00`, then `0x07`→`0x7F` | Yes | If a count for the neighbouring structure, expect truncated/extended behaviour of that list; if it is the top byte of a u32 at `0x32E8`, expect a large-value effect or none. Either outcome resolves the alignment ambiguity noted in Section 5. |
| 13 | Whole copy 0 payload | Zero the entire copy 0 payload (`0x0000..0x3FFB`) but keep signature+checksum **repaired and valid** | Yes (this is the point) | Prediction: the loader accepts the image (signature at `0x3A04` intact, checksum valid) and the game boots into an "empty but valid" state, distinguishing structural-zero acceptance from the template rewrite. If it still rewrites, an additional validity condition exists beyond signature+checksum (e.g. the standalone status-word compare in `FUN_0809dbe4`) — then bisect by restoring regions `0x1C00`, `0x2C18`, `0x3A04` from the original. |
| 14 | Truncation/extension | Truncate the file to `0x4000` (drop copy 1); separately pad to `0x10000` with `0x00` | Repair copy 0 only | Tests whether the emulator/cartridge image size matters to the loader versus the game's base-only `0x4000` access. Expected (from code): no behavioural change in either case. Any change implicates the imaging layer, supporting the mirroring/artefact hypotheses of Section 2. |

Safety notes: work on copies of `sav-00-f990.sav`, never the original; keep one unmutated control per session; change exactly one target per run so a template reset (tests 1–2) is never confused with a field effect (tests 4–12); after every reload, re-dump the `.sav` and re-run the Section 4 checksum script — a post-load checksum that no longer matches the pre-load bytes is itself the signature of the repair path having fired.

### Open questions carried forward

1. What is the RAM base (EWRAM/IWRAM) of the save template struct — i.e. the resolved value of the writer's source operand in `FUN_0809dbe4`/`FUN_0809e00c`?
2. Which on-save u32 does `FUN_0809dbe4` read and return (candidates `0x1C20`, `0x2C18`, `0x2C1C`), what are its valid values, and what modes do they select at `0x08112284`?
3. Who writes copy 1 at file `0x4000`, if anyone — real backup, hardware/emulator mirroring, or imaging artefact? (Fuzzing test 3 discriminates.)
4. Where is the normal gameplay save path? No traced function mutates and flushes progress; an untraced writer or an untraced caller of the known writer must exist if progress persists outside the repair flow.
5. What are the gameplay semantics of the delimited structures (34×120-byte sentinel records, `0xFF` runs, 48 pairs, 56 stride-4 bytes, 123×12-byte records)? A second, progress-bearing `.sav` sample is the cheapest way to answer this.
6. Does the game ever address SRAM beyond `0x4000` in untraced code (second slot, settings region), or is the upper half permanently outside the game's own view?
