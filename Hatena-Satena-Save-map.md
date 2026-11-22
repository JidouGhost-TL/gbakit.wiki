> **[← Back to Hatena Satena](Hatena-Satena)** · **[Save Data Index](Save-Data)** · Release Key: `AHSJ-r0-88b5a70aa7357bc8` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/hatena-satena/hatena-satena.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hatena-satena/save-format.json) (`gbakit-save-research/1`).

# SAVE-FORMAT-REPORT — Hatena Satena (Japan) `AHSJ-r0-88b5a70aa7357bc8`

Clean-room derivation only: workspace `.sav` bytes, `ghidra/decompiled.c` (372 functions),
`ghidra/save_related_functions.c`, `ghidra/callgraph.json`, and standard GBA hardware
addresses. No third-party game-specific source was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM**

Proven by both code and `.sav` bytes (`CONFIRMED_VERIFIED`):

- Media is 32 KiB SRAM. The only explicit save-bus address in the decompilation is
  `0x0E000000` (SRAM base) in `FUN_08041208`. No Flash `0x5555/0x2AAA` command sequence,
  no EEPROM `0x0D000000`, and no DMA3 (`0x040000D4`) save path appears anywhere in
  `ghidra/decompiled.c` (negative grep over all 13,606 lines).
- One integrity algorithm, used by every checksummed structure in the game:
  `FUN_0800a890` = 16-bit byte-sum XOR `0xFF` (see §4).
- Two complete on-disk blocks verify exactly against both `.sav` files with that formula:
  the 12-byte `hC02` block at file offset `0x7DBC` (covered `0x0A`, stored at `0x7DC6`) and
  the 220-byte `lg02` block at `0x7EA0` (covered `0xDA`, stored at `0x7F7A`). A full-file scan
  for this relation finds no other non-overlapping hits.
- The only two bytes that differ between `cap-00-future-0.sav` and `cap-01-future-1.sav`
  are `0x7DC4` (`0x01 -> 0x81`, the 5th payload byte of `hC02`) and `0x7DC6`
  (`0xF1 -> 0x71`, its checksum low byte). Payload and checksum move together exactly as
  `FUN_0800a890` predicts. This is also the probe offset `0x7DC4` in PACKET.md §1, whose
  cold-reload probe reported `integrity_check_confirmed: true`,
  `reverted_to_blank_on_mutation: true` — consistent with the erase-on-fail path in §3.

Static-only (`CONFIRMED_STATIC` — in code, but the literal that would pin it to a file
offset is an unrecovered `_DAT_08041xxx` literal-pool value and no `.sav` checksum can
confirm it):

- `FUN_08041208` checks seven headered regions at boot, including an explicit 4-byte header
  check at SRAM base `0x0E000000` (= file offset `0x0000`), four further magic-only regions,
  one region initialised via `FUN_080413f8`, and one large region with a checksum field at
  `+0x6F0`. Exactly six 4-byte magics besides `lg02` exist in the saves
  (`hE01, hP03, hS02 x2, hM02, eM02`), matching those six non-`lg02` regions in count.
- `FUN_0804390c` / `FUN_08043964` validate 48-byte (`0x30`) records with a 2-byte magic and
  a checksum at `+0x2E`, read in caller-supplied index order. No such record validates in
  either save, so their SRAM base cannot be located from the saves.

Hypotheses / unknowns (`HYPOTHESIS` / `UNKNOWN`):

- Which of `hP03/hS02/hM02/eM02/hS02` corresponds to which `FUN_08041208` region (and hence
  each region's exact length), the large `+0x6F0`-checksum region's file offset, the SRAM
  bases of the `0x30`-byte records, all in-RAM mirror addresses (`_DAT_*`/`puRam*` pointer
  values are not recovered in the decompilation), the writers of the magic-only blocks, and
  the functions `0x08043718` / `0x08043808` (called, not present in the decompilation).
- There are no save "slots" in the usual sense, no backup copy, and no generation counter
  anywhere in the traced code (§2). Do not assume redundancy that is not there.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM (`sram`) | Explicit `0x0E000000` in `FUN_08041208`; byte-wise write driver `FUN_08051aa4`; WAITCNT-style setup `& mask \| 3` in `FUN_080519cc`/`FUN_08051aa4` (the `0x04000204` literal itself is an unrecovered `_DAT_08051a38`/`_DAT_08051ad8`) |
| Total size | 32768 bytes (256 Kbit) | Both `.sav` files are 32768 B; PACKET.md "SRAM 256K" |
| SDK save tag | none | PACKET.md "none detected"; none in decompilation |
| Fill byte | `0x00` dominant (169 non-zero bytes/file); `0xFF` only at `0x7F7C..0x7FFF` | §5 scan; the `0xFF` tail lies just past the end of the `lg02` block (`0x7EA0+0xDC=0x7F7C`) |
| Number of save slots/copies | **None identified** | No duplicated/mirrored block, no slot index, and no copy-selection code in any traced function |
| Mirroring / redundancy | **None** | Each headered region is validated independently; on failure it is erased (`FUN_080415b0`, zero-fill) and only its 4-byte magic is rewritten (`FUN_080415a0`, 4 B). There is no fallback copy to load from |
| Generation / sequence counters | **None found** | No counter is read, compared, or incremented in `FUN_08041208`, `FUN_080413f8`, `FUN_08041444`, `FUN_08002eec`/`FUN_08002e84`, `FUN_0804390c`/`FUN_08043964` |
| Selection rule | Per-region independent validate-or-reinitialise at boot | `FUN_08041208` order: large checksummed region → three magic-only regions → SRAM-base region → `FUN_080413f8` region → `lg02` region (§3). The `hC02` region is validated earlier, from `FUN_08000268` |

Active (non-zero) spans, identical in both files except `0x7DC4/0x7DC6`:
`0x0000..0x0003 hE01`, `0x6094..0x6097 hP03`, `0x6788..0x678B hS02`, `0x6860..0x6863 hM02`,
`0x7908..0x790B eM02`, `0x7DBC..0x7DCB hC02+payload+checksum`, `0x7DC8..0x7DCB hS02` (inside
the zero gap between `hC02` and `lg02`), `0x7EA0..0x7EA3 lg02`, `0x7F7A..0x7FFF` checksum
`CA 01` followed by `0xFF`. Everything else is `0x00`. Because the magic-only regions have
unknown lengths, their (currently all-zero) payloads are part of the zero sea; the zero sea
is therefore *not* proof of "unused" space, only of erased/empty payloads.

The duplicated magic `hS02` (at `0x6788` and `0x7DC8`) and the near-duplicate pair
`hM02`/`eM02` show the game reuses the same 4-byte header scheme (`<letter><letter>0<digit>`)
for distinct regions. Treat each magic as a region tag, not as a unique structure type.

## 3. Save Writer, Reader & Caller-Chain Architecture

### Mapping method (read this before trusting any caller claim)

- `ghidra/callgraph.json` (372 nodes) records only direct `FUN_`→`FUN_` edges. Many save
  calls in `ghidra/decompiled.c` are written `func_0x0804xxxx(...)` (unrecovered jumptable
  aliases), so the callgraph lists e.g. `FUN_08041208`, `FUN_08041444`, `FUN_080415a0` with
  `callers: []` even where the text calls them. Every caller claim below was therefore made
  by (a) textual grep for both `FUN_080xxxxx` and `func_0x080xxxxx` spellings in
  `ghidra/decompiled.c`, and (b) cross-checking the callgraph edge where one exists.
  Disagreements are noted explicitly.
- `_DAT_08041xxx` / `puRam*` symbols are literal-pool / pointer globals whose *values* the
  decompilation does not recover. So a function's SRAM/RAM addresses can only be pinned to
  a file offset when a `.sav` checksum uniquely confirms it (§4 scan), or when the address
  is an explicit constant (`0x0E000000`).
- SRAM file offset = SRAM address − `0x0E000000`. The `.sav` is a raw SRAM dump.

### Low-level hardware I/O drivers

| Addr | Role | Behaviour (decompiled proof) |
|---|---|---|
| `0x08051aa4` | write (byte copy) | Sets `*_DAT_08051ad8 = *_DAT_08051ad8 & (ushort)_DAT_08051adc \| 3` (WAITCNT-style, SRAM wait bits), then `while (n-- != -1) *dst++ = *src++;` — a byte-wise copy, as required by the 8-bit SRAM bus. Argument order at call sites is `(src, dst, len)` |
| `0x080519cc` | read | Same WAITCNT-style setup via `_DAT_08051a38/_DAT_08051a3c`, builds a small stack trampoline, then calls `func_0x08051cb8(src, dst, len, trampoline)` (body unrecovered). Called only through `FUN_08041620` |
| `0x080415a0` | write wrapper | `FUN_080415a0(sram_dst, ram_src, len)` → `func_0x08051aa4(ram_src, sram_dst)` (3rd arg dropped by Ghidra's jumptable recovery; present at every call site) |
| `0x080415b0` | erase / zero-fill | Builds a 16-byte zero stack buffer and writes it in 16-byte chunks, then byte-wise for the `len & 0xF` remainder, via `func_0x08051aa4`. Despite the name used elsewhere for "erase", on SRAM this is a zero-fill, not a Flash erase |
| `0x08041620` | read wrapper | `FUN_08041620(ram_dst, sram_src, len)` → `func_0x080519cc(sram_src, ram_dst)` |
| `0x08051984` | — | BIOS `swi 0x0B` (CpuSet) wrapper. Used for RAM copies (e.g. in `FUN_08000268`), **not** a save-bus driver |

No Flash and no EEPROM driver exists in this game (see §1 negative grep). The pre-extraction
in `ghidra/save_related_functions.c` seeds on `0x08041208` for the same reason: it is the
only function containing the constant `0x0E000000`.

### Checksum / compare primitives

| Addr | Role | Behaviour |
|---|---|---|
| `0x0800a890` | checksum | `u16 acc=0; for i in 0..len-1: acc=(acc+byte[i]) & 0xFFFF; return acc ^ 0xFF;` (return delivered through the unrecovered jumptable register). Callers zero the stored field before recomputing, so the stored field never contributes |
| `0x0800a8c0` | bytes-compare | Returns 1 if the first `len` bytes are equal, else 0. Used for every magic comparison (4 bytes, or 2 bytes for the `0x30` records) |
| `0x080031e8` | memcpy | Byte copy, RAM-only |
| `0x0800320c` | memset | Byte fill, RAM-only |

### Boot / validation orchestrator — `FUN_08041208` (called from `FUN_0800358c`)

Caller mapping: textual `func_0x08041208()` at `FUN_0800358c`; callgraph lists no callers
(jumptable alias). `FUN_0800358c` itself runs `FUN_08000268()` (which runs
`FUN_08002eec`, the `hC02` validator), then `func_0x08036a24()`, then `FUN_08041208`.

`FUN_08041208` performs, in order (RAM buffer = `_DAT_0804138c` throughout; all SRAM source
addresses are `_DAT_08041388.._DAT_080413c8` literals, unrecovered except as noted):

1. **Large checksummed region** — read `len=_DAT_08041398` from SRAM `_DAT_08041388` into RAM.
   Saved checksum = `*(s16*)(RAM+0x6F0)`; zero it; require magic (`_DAT_0804139c`, 4 B,
   `FUN_0800a8c0`) **and** `FUN_0800a890(RAM, _DAT_080413a0) == saved`. On any failure:
   zero-fill the whole SRAM region (`FUN_080415b0(SRAM, len)`) and rewrite only the 4-byte
   magic. Note: it does *not* recompute/write a checksum, so a region erased here will fail
   its checksum again next boot until some other writer (not traced) populates it.
2. **Magic-only region B** — read 4 B from `_DAT_08041390`; if magic (`_DAT_080413a4`) differs:
   `FUN_080415b0(region, _DAT_080413a8)`, rewrite magic.
3. **Magic-only region C** — read 4 B from `_DAT_08041394`; if magic (`_DAT_080413ac`) differs:
   `FUN_080415b0(region, 0xD8)`, rewrite magic. (Region size 216 B is the only explicit
   magic-only size beside step 6/`FUN_080413f8`.)
4. **Magic-only region D** — read 4 B from `_DAT_080413b0`; if magic (`_DAT_080413b4`) differs:
   `FUN_080415b0(region, _DAT_080413b8)`, rewrite magic.
5. **SRAM-base region E** — read 4 B from the explicit constant `0x0E000000`
   (file offset `0x0000`, magic `hE01` in the saves); if magic (`_DAT_080413bc`) differs:
   `FUN_080415b0(0x0E000000, _DAT_080413c0)`, rewrite magic at offset 0.
6. **Region F** — read 4 B from `_DAT_080413c4`; if it differs from `_DAT_080413ac` (the same
   magic variable as region C — code reuses `uVar2`), call `FUN_080413f8`.
7. **`lg02` region G (re-validated in RAM)** — read `0xDC` bytes from `_DAT_080413c8` into the
   same RAM buffer; saved checksum = `*(s16*)(RAM+0xDA)`, zeroed before recompute over
   `0xDA` bytes; require magic (`_DAT_080413cc`) and checksum. On failure call
   `FUN_08041444` to rebuild and rewrite the whole `0xDC` block.

How it mutates the in-RAM struct before flushing: it doesn't build gameplay data. Steps 1–6
only erase + stamp a 4-byte magic; step 7 delegates construction to `FUN_08041444`. The RAM
buffer at `_DAT_0804138c` is a scratch validation buffer, reused for both the large region
(step 1, checksum at `+0x6F0`) and the `lg02` region (step 7, checksum at `+0xDA`) — the two
must not be conflated; they are different SRAM regions loaded into the same buffer.

### `FUN_080413f8` — region-F initialiser (called only from `FUN_08041208` step 6)

Zero-fill `0xD8` bytes at `_DAT_08041438`, write its 4-byte magic (`_DAT_0804143c`), then loop
a RAM byte counter `*_DAT_08041440` from 0 to 3: call `func_0x08043690()` and, if it returns
non-zero, `func_0x08043808()`. Neither `0x08043718` (called inside `FUN_08043690`) nor
`0x08043808` is present in `ghidra/decompiled.c`, so what they write for each of the 4
iterations is `UNKNOWN` — the loop count (4) matches the "for each of up to 4 entries"
pattern of `FUN_0804097c`/`FUN_080409f0` in §3 (`0x30`-record users), so `FUN_08043808` is
hypothesised to be the missing `0x30`-record writer/serialiser (see open questions).

### `FUN_08041444` — `lg02` builder/writer (called only from `FUN_08041208` step 7)

1. Zero the `0xDC`-byte RAM block (`FUN_0800320c(RAM, 0, 0xDC)`), copy the 4-byte magic from
   `_DAT_080414a8` to `RAM+0`.
2. Read a large SRAM region into a second RAM buffer:
   `FUN_08041620(_DAT_080414ac, _DAT_080414a0, _DAT_080414b0)` (source address/length are
   unrecovered literals).
3. Gather: for `i` in `0..0xD4` (213 iterations),
   `RAM[4+i] = srcRAM[4 + i*0x14 + 0xE]` — i.e. byte `+0x12` of each successive 20-byte
   (`0x14`) record, strided by `0x14`. This is a compaction of one flag/status byte per
   20-byte record into the `lg02` payload. In both saves every gathered byte is `0x00`, so
   the source records are all in their empty state; which SRAM region they live in cannot
   be identified from the saves.
4. `*(u16*)(RAM+0xDA) = FUN_0800a890(RAM, 0xDA)`; write all `0xDC` bytes to SRAM
   `_DAT_080414b4` via `FUN_080415a0`. File offset `0x7EA0` for this destination is
   *inferred verified*: it is the only offset in either save where a `0xDC`/`0xDA`
   magic+checksum structure validates (§4).

### `FUN_08002eec` / `FUN_08002e84` — `hC02` 12-byte block (boot, from `FUN_08000268`)

- `FUN_08002eec` (reader/validator): `FUN_08041620(stack, _DAT_08002f4c, 0xC)`; saved checksum
  = stack `s16` at `+0x0A`, zeroed; require magic (`_DAT_08002f50`, 4 B) and
  `FUN_0800a890(stack, 10)`. On failure: set five RAM globals to `0,0,0,0,1`
  (`*_DAT_08002f8c/_f90/_f94/_f98 = 0`, `*_DAT_08002f9c = 1`) and call `FUN_08002e84`.
  On success: copy the 5 payload bytes (stack `+4..+8`) into five 1-byte RAM globals
  (`*puRam08002f54, _f58, _f5c, _f60, _f64` — pointer values unrecovered, so the RAM mirror
  addresses are `UNKNOWN`).
- `FUN_08002e84` (writer): build the 12 bytes on the stack — magic from `_DAT_08002ed0` (4 B),
  then the same five RAM bytes (`*_DAT_08002ed4/_ed8/_edc/_ee0/_ee4`), checksum
  `FUN_0800a890(buf, 10)` stored at `+0x0A` — and write 12 bytes to SRAM `_DAT_08002ee8`
  via `FUN_080415a0`. SRAM address inferred verified as file offset `0x7DBC` (§4).
- Caller chain: `FUN_0800358c -> FUN_08000268 -> FUN_08002eec -> (on failure) FUN_08002e84`.
  This runs before `FUN_08041208`. Note `FUN_08002e84` is the *only* traced writer that
  flushes live RAM values into a checksummed `.sav` block; the mutation at `0x7DC4` is the
  5th of those bytes (stack `+8`).

### `0x30`-byte record validators — `FUN_0804390c`, `FUN_08043964`, `FUN_08043c78`

- `FUN_0804390c(buf, idx)`: `FUN_08041620(buf, idx*0x30 + _DAT_0804395c, 0x30)`; saved checksum
  at `+0x2E` zeroed; valid iff magic (`_DAT_08043960`, **2 bytes**) matches and
  `FUN_0800a890(buf, 0x2E)` matches; returns a mask derived from the sign of
  `*(u16*)(buf+2)` (`-(u16>>0x1F)`-style: bit15 of the word at `+2`).
- `FUN_08043964(buf, idx)`: identical, with base `_DAT_080439b4` and magic `_DAT_080439b8`.
  Two distinct SRAM bases for the same record format — two arrays, or one array read through
  two contexts; `UNKNOWN`.
- `FUN_08043c78(idx)`: wraps `FUN_08043964` on buffer `_DAT_08043ca0`; additionally requires
  `*(u16*)(buf+2) < 4` for a non-zero result... (it zeroes the result when the word at `+2`
  is `>= 4`). Callers (textual): `FUN_0804097c` and `FUN_080409f0`.
- Caller chains into gameplay-side checks (callgraph + textual):
  `FUN_08043470 -> FUN_0804097c` (returns first-valid-index scan over idx 0..3),
  `FUN_08043470 -> FUN_080409f0` (counts valid records over idx 0..3, returns `count > 2`),
  `FUN_08043470 -> FUN_08040bb8 -> FUN_08040d1c(n) -> FUN_08040d74(i)`.
  `FUN_08043690 -> FUN_0804390c(buf=_DAT_080436b4, idx=*_DAT_080436b8)` and, on success,
  `func_0x08043718(buf)` (not decompiled). `FUN_080413f8` loops `FUN_08043690` 4 times.
- No writer for these records is in the decompilation (candidates: `0x08043718`,
  `0x08043808`). In both saves no `0x30` record validates (full scan, §4), consistent with
  all records being zero/empty (an all-zero record gives computed `0x00FF` vs stored `0`).

### Other traced save-adjacent functions (explicitly *not* `.sav` writers)

- `FUN_08040d74(idx)`: sets a RAM index byte (`*_DAT_08040da4 = idx`), calls
  `func_0x0804bbe0()`, then reads **2 bytes** from SRAM at `*(byte*)_DAT_08040da8 + _DAT_08040dac`
  and returns `byte0 & 1`. This is a 1-bit flag read from a dynamically-indexed SRAM
  location. Its base/stride literals are unrecovered, so it cannot be placed in the file;
  it proves at least one more SRAM-resident flag array exists beyond the headered regions.
- `FUN_0803d2a4`: computes `FUN_0800a890` over a **RAM** structure (`_DAT_0803d2e4`, lengths
  `0x18E` and `0x19A`) and stores two 1-byte results into that same RAM structure. Caller:
  `FUN_08036a40` (textual `func_0x0803d2a4()`), after it writes a batch of default values to
  RAM globals. This is an internal RAM-struct integrity/default-init routine; no SRAM call
  occurs in it. Do not map it to a `.sav` offset.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Algorithm (exact)

```c
// FUN_0800a890(byte *p, int len)  -- ghidra/decompiled.c:4646
ushort acc = 0;
while (len-- != -1) { acc = (ushort)(acc + *p++); }   // sum modulo 65536
return acc ^ 0xff;                                     // XOR low byte only
```

- Name for the JSON schema: `sum16_le`-family, recorded as `custom` with the formula below,
  because the XOR is with `0x00FF` (not `0xFFFF`): result = `(sum(bytes) & 0xFFFF) ^ 0xFF`.
- Stored as a little-endian `u16` at `covered_start + covered_len`; the stored field is
  zeroed before recomputation at every call site (`FUN_08041208` steps 1/7,
  `FUN_08002eec`, `FUN_0804390c/64`), so the covered range is exactly `[start, start+len)`.
- Magic compare is `FUN_0800a8c0(p, rom_magic, 4)` (2 for `0x30` records). The ROM magic
  literals themselves (`_DAT_0804139c` etc.) are not recovered as bytes in the decompilation;
  the ASCII values below are read from the `.sav` files. Linking a specific literal to a
  specific ASCII string is therefore code+save inference, flagged per-field in §5.

### Python verification against the real saves (executed in this workspace)

```python
import struct, pathlib, hashlib
def cksum(b): return (sum(b) & 0xffff) ^ 0xff   # FUN_0800a890
for p in sorted(pathlib.Path("saves").glob("*.sav")):
    d = p.read_bytes()
    print(p.name, len(d), hashlib.sha256(d).hexdigest()[:16])
    for name, st, cov in [("hC02-block",0x7DBC,10),("lg02-block",0x7EA0,0xDA)]:
        stored = struct.unpack_from("<H", d, st+cov)[0]
        print(name, hex(st), hex(cov), "stored", hex(stored),
              "computed", hex(cksum(d[st:st+cov])), "match", stored==cksum(d[st:st+cov]))
```

Observed output:

```
cap-00-future-0.sav 32768 1aba5da5742f8bf3
  hC02-block start=0x7DBC covered=0xA stored@0x7DC6=0x01F1 computed=0x01F1 match=True
  lg02-block start=0x7EA0 covered=0xDA stored@0x7F7A=0x01CA computed=0x01CA match=True
cap-01-future-1.sav 32768 9e0359ae825d048e
  hC02-block start=0x7DBC covered=0xA stored@0x7DC6=0x0171 computed=0x0171 match=True
  lg02-block start=0x7EA0 covered=0xDA stored@0x7F7A=0x01CA computed=0x01CA match=True
```

Negative controls (same formula wrongly applied as a 12-byte block at every other header —
all must fail, and do): at `0x0000` stored `0x0000` vs computed `0x01F1`; `0x6094` `0x0000`
vs `0x01E4`; `0x6788` `0x0000` vs `0x01E2`; `0x6860` `0x0000` vs `0x01E8`; `0x7908` `0x0000`
vs `0x01EB`; `0x7DC8` `0x0000` vs `0x01E2`.

A scan of *every* start offset `0..32767` for covered lengths `0x0A, 0x2E, 0xDA, 0x6F0`
requiring a match in both files returns only `0x7DBC` (len `0x0A`) and `0x7EA0` (len `0xDA`),
plus overlapping artefacts of those two hits in the surrounding zero sea (`0x7CEC/0x7CEE`
ending at the `hC02` checksum, `0x7D98` ending at the same place). In particular there is
**no** valid `+0x6F0`-checksum block and **no** valid standalone `0x30`-record anywhere in
either save — those structures are currently blank/empty or off-SRAM, and their offsets
remain open (§1, §6).

### Why the cap-to-cap diff is a checksum proof, not a coincidence

`0x7DC4` is `hC02+8`, the 5th payload byte. Changing it `0x01 -> 0x81` raises the byte sum
by `0x80`; the stored value changes `0x01F1 -> 0x0171`, i.e. exactly
`((sum+0x80) & 0xFFFF) ^ 0xFF` on the low byte (`0xF1 -> 0x71`, high byte `0x01` unchanged
because the XOR touches only the low byte and no carry crosses bit 8). Both files satisfy
the formula with their own byte. A random 2-byte co-change would not do this.

### Magics observed in the saves

| Offset | Bytes (hex) | ASCII | In code | In .sav |
|---|---|---|---|---|
| `0x0000` | `68 45 30 31` | `hE01` | 4 B check at explicit `0x0E000000` in `FUN_08041208` step 5 (literal value unrecovered) | yes, both files |
| `0x6094` | `68 50 30 33` | `hP03` | one of `FUN_08041208` steps 1–4/6 (which one unrecovered) | yes, both files |
| `0x6788` | `68 53 30 32` | `hS02` | one of `FUN_08041208` steps 1–4/6 | yes, both files |
| `0x6860` | `68 4D 30 32` | `hM02` | one of `FUN_08041208` steps 1–4/6 | yes, both files |
| `0x7908` | `65 4D 30 32` | `eM02` | one of `FUN_08041208` steps 1–4/6 | yes, both files |
| `0x7DBC` | `68 43 30 32` | `hC02` | `FUN_08002eec`/`FUN_08002e84` 12-byte block | yes, both files, checksum-verified |
| `0x7DC8` | `68 53 30 32` | `hS02` | one of `FUN_08041208` steps 1–4/6 (second use of this magic) | yes, both files |
| `0x7EA0` | `6C 67 30 32` | `lg02` | `FUN_08041208` step 7 / `FUN_08041444` `0xDC` block | yes, both files, checksum-verified |

## 5. Complete Field Map Table

RAM mirror addresses are `null`/`UNKNOWN` throughout: the decompilation never recovers the
values of `_DAT_08041xxx`, `_DAT_08002fxx`, or `puRam*` pointers. "Writers/Callers" lists
only functions actually traced in §3. Observed values are given for `cap-00`; `cap-01` is
identical except where the diff is noted.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `0x0000` | 4 | ascii magic | UNKNOWN (scratch buf `_DAT_0804138c`) | `FUN_08041208` step 5 via `FUN_080415b0`+`FUN_080415a0` (erase+stamp on mismatch) | `FUN_08041208` step 5 via `FUN_08041620`+`FUN_0800a8c0` | `68 45 30 31` `hE01` | CONFIRMED_STATIC | Only explicit SRAM address in code is `0x0E000000`; only magic at file 0 is `hE01`. Payload length (`_DAT_080413c0`) and any payload fields UNKNOWN; rest of region is `0x00` in both files |
| `0x6094` | 4 (+ unknown payload) | ascii magic | UNKNOWN | Unknown writer; on magic mismatch `FUN_08041208` (one of steps 1–4/6) zero-fills region and restamps magic | `FUN_08041208` | `68 50 30 33` `hP03`, payload all `0x00` | CONFIRMED_STATIC (header) / UNKNOWN (payload, exact region) | Count-match: 6 non-`lg02` headers in save = 6 non-`lg02` regions in `FUN_08041208`. Which step/length is this one is unrecovered. No checksum validates here (neg. control §4), so if this is step-1 large region its checksum is currently failing/blank |
| `0x6788` | 4 (+ unknown payload) | ascii magic | UNKNOWN | As `0x6094` row | `FUN_08041208` | `68 53 30 32` `hS02`, payload all `0x00` | CONFIRMED_STATIC / UNKNOWN | Same count-match. First of two `hS02` uses |
| `0x6860` | 4 (+ unknown payload) | ascii magic | UNKNOWN | As `0x6094` row | `FUN_08041208` | `68 4D 30 32` `hM02`, payload all `0x00` | CONFIRMED_STATIC / UNKNOWN | Same count-match |
| `0x7908` | 4 (+ unknown payload) | ascii magic | UNKNOWN | As `0x6094` row | `FUN_08041208` | `65 4D 30 32` `eM02`, payload all `0x00` | CONFIRMED_STATIC / UNKNOWN | Same count-match. Leading byte `0x65` (`e`) vs `0x68` (`h`) elsewhere is observed, not explained by code available |
| `0x7DBC` | 4 | ascii magic `hC02` | stack buf in `FUN_08002eec`/`FUN_08002e84` | `FUN_08002e84` via `FUN_080415a0` (writes whole 12 B) | `FUN_08002eec` via `FUN_08041620` | `68 43 30 32` | CONFIRMED_VERIFIED | Unique all-offset scan hit for a `0x0C`-byte, covered-`0x0A` checksummed block (§4); size/magic/checksum layout matches `FUN_08002eec` exactly |
| `0x7DC0` | 4 | bytes (payload bytes 1–4 of 5) | 4 of 5 one-byte RAM globals (`*puRam08002f54.._f60`, values UNKNOWN) | `FUN_08002e84` (from RAM globals); defaults `0,0,0,0` set in `FUN_08002eec` on validation failure | `FUN_08002eec` (copies back to the RAM globals on success) | `00 00 00 00` both files | CONFIRMED_VERIFIED (as block payload) / UNKNOWN (semantics) | Bytes `+4..+7` of the verified `hC02` block. Any change must be followed by checksum repair at `0x7DC6` (§6) |
| `0x7DC4` | 1 | u8 (payload byte 5 of 5) | 5th one-byte RAM global (`*puRam08002f64`, value UNKNOWN); default `1` on validation failure (`*_DAT_08002f9c = 1`) | `FUN_08002e84`; defaulting in `FUN_08002eec` | `FUN_08002eec` | `0x01` (cap-00) → `0x81` (cap-01) — the only payload diff between the saves | CONFIRMED_VERIFIED | `hC02+8`. Co-changes with its checksum exactly per `FUN_0800a890` (§4). PACKET.md probe offset; cold-reload reverts on unrepaired mutation. Semantics of bit `0x80` UNKNOWN |
| `0x7DC5` | 1 | bytes (zero pad / high byte of covered range end) | stack buf `+9` in `FUN_08002eec` | `FUN_08002e84` (writes `0x00` as part of 12 B) | `FUN_08002eec` (included in covered sum) | `0x00` both files | CONFIRMED_VERIFIED | Byte `+9` is inside the covered range `[+0,+0x0A)` but is not one of the 5 payload bytes copied to RAM; always `0x00` in samples. Changing it requires checksum repair |
| `0x7DC6` | 2 | u16_le checksum | stack `s16` at `+0x0A` in `FUN_08002eec`/`FUN_08002e84` | `FUN_08002e84` (`FUN_0800a890(buf,10)`) | `FUN_08002eec` (zeroed, recomputed, compared) | `F1 01` (`0x01F1`, cap-00); `71 01` (`0x0171`, cap-01) | CONFIRMED_VERIFIED | `(sum(0x7DBC..0x7DC5) & 0xFFFF) ^ 0xFF`. Verified both files (§4) |
| `0x7DC8` | 4 (+ unknown payload) | ascii magic `hS02` (2nd use) | UNKNOWN | As `0x6094` row; note region-F path (`FUN_080413f8`) erases `0xD8` B + stamps magic, then loops `FUN_08043690`/`func_0x08043808` x4 | `FUN_08041208` | `68 53 30 32`, payload all `0x00` | CONFIRMED_STATIC / UNKNOWN | Second `hS02`. Its position 12 B after `hC02` is a file fact only — no code evidence that the two regions are adjacent in SRAM addressing beyond the dump itself. Do not treat `0x7DC8..0x7E9F` as a known `0xDC` block: covered-`0xDA` from `0x7DC8` fails (§4) |
| `0x7EA0` | 4 | ascii magic `lg02` | RAM block `_DAT_080414a4` in `FUN_08041444`; scratch `_DAT_0804138c` in `FUN_08041208` step 7 | `FUN_08041444` via `FUN_080415a0` (writes whole `0xDC` B) | `FUN_08041208` step 7 via `FUN_08041620` | `6C 67 30 32` | CONFIRMED_VERIFIED | Unique all-offset scan hit for covered-`0xDA` (§4); layout matches `FUN_08041444`/`FUN_08041208` step 7 exactly |
| `0x7EA4` | 213 (`0xD5`) | bytes (gathered flags, 1 per source record) | RAM block `+4..` in `FUN_08041444` | `FUN_08041444`: byte `i` = `src[4 + i*0x14 + 0xE]` from a SRAM region read via `FUN_08041620` (source addr/len `_DAT_080414a0/_b0`, UNKNOWN); rebuilt only when `FUN_08041208` step 7 validation fails | `FUN_08041208` step 7 (as covered bytes only; no traced reader consumes individual bytes) | All `0x00` in both files | CONFIRMED_VERIFIED (as block payload) / UNKNOWN (semantics, source region) | Payload of the verified `lg02` block. In-RAM semantics of each gathered byte UNKNOWN; source records are 20 B (`0x14`) stride with the used byte at record `+0x12` in the read buffer (`+4` base, `+0xE` in loop) |
| `0x7F79` | 1 | bytes (zero pad) | RAM block `+0xD9` in `FUN_08041444` | `FUN_08041444` (zeroed by `FUN_0800320c(..,0xDC)`, never written in the gather loop) | `FUN_08041208` step 7 (covered byte) | `0x00` both files | CONFIRMED_VERIFIED | Gap between gather end (`+4+213 = +0xD9`) and checksum (`+0xDA`). Covered by the checksum despite carrying no data |
| `0x7F7A` | 2 | u16_le checksum | RAM `s16` at `+0xDA` (`FUN_08041444`/`FUN_08041208`) | `FUN_08041444` (`FUN_0800a890(block,0xDA)`) | `FUN_08041208` step 7 (zeroed, recomputed, compared) | `CA 01` (`0x01CA`) both files | CONFIRMED_VERIFIED | `(sum(0x7EA0..0x7F79) & 0xFFFF) ^ 0xFF`. Verified both files (§4) |
| `0x7F7C` | 132 | bytes (`0xFF` fill / uninitialised) | — | No traced writer writes `0xFF` here (the SRAM zero-fill driver writes `0x00`) | No traced reader | `FF` x132 to EOF, both files | UNKNOWN | Immediately after the `lg02` block end (`0x7EA0+0xDC`). Could be untouched SRAM (power-on `0xFF` in the emulator image) or a region no traced code manages. Not part of `lg02` |
| (unlocated) | `0x6F2` (hypothesised: `0x6F0` covered + 2 stored) | bytes, large checksummed region | scratch buf `_DAT_0804138c`, checksum field at `+0x6F0` | `FUN_08041208` step 1 (erase+magic only on failure); real writer not traced | `FUN_08041208` step 1 | No valid instance in either save (full scan §4) | HYPOTHESIS | SRAM source `_DAT_08041388`, length `_DAT_08041398`, covered length `_DAT_080413a0` all unrecovered. If it is one of the §4 headers above, it is currently in the erased/magic-only state. Offset must not be guessed |
| (unlocated) | `0x30` per record, array (count UNKNOWN) | bytes record: `+0..1` magic (2 B), `+2` u16_le, `+0x2E` u16_le checksum | caller buffer (`_DAT_08043ca0` for `FUN_08043c78`) | Writer not in decompilation (`func_0x08043718`/`func_0x08043808` are candidates) | `FUN_0804390c`, `FUN_08043964`, `FUN_08043c78`; users `FUN_0804097c`, `FUN_080409f0`, `FUN_08043690` | No valid record in either save; all-zero candidate space gives computed `0x00FF` vs stored `0x0000` | CONFIRMED_STATIC (format) / UNKNOWN (location) | Two SRAM bases (`_DAT_0804395c`, `_DAT_080439b4`). Validity also gates on `*(u16*)(rec+2)`: sign bit in both validators, `< 4` in `FUN_08043c78`. Field semantics beyond that UNKNOWN |
| (unlocated) | 2 per index | bitflags (bit0 read) | RAM index byte `*_DAT_08040da4` | Writer not traced | `FUN_08040d74` via `FUN_08040d1c` via `FUN_08040bb8` | Cannot be located | CONFIRMED_STATIC / UNKNOWN | SRAM address = `*(byte*)_DAT_08040da8 + _DAT_08040dac` (dynamic). Proves an extra SRAM flag array exists |

Zero regions between the headers (`0x0004..0x6093`, `0x6098..0x6787`, etc.) are intentionally
not given separate field rows: they are the (currently erased/empty) payload extents of the
adjacent header regions whose lengths are unrecovered, plus genuinely unlocated structures
(large region, `0x30` arrays, flag array). Calling them "unused" would be a guess.

## 6. Save Fuzzing & Counterfactual Verification Plan

General rules for every test: work on a copy of `cap-00-future-0.sav`; change only the listed
bytes; where "checksum repair" is required, recompute
`stored_u16le = (sum(covered_bytes) & 0xFFFF) ^ 0xFF` with the stored field treated as its
existing bytes inside the covered range *excluded* (covered range ends at the stored field),
exactly as in §4; reload and observe (a) whether the file is rewritten/reverted on boot —
compare the `.sav` on disk after boot, byte for byte — and (b) the RAM-side effect if a
debugger/watchpoint on the listed reader is available. There are no paired `.ss` states in
this workspace (`states/` is empty), so predictions are stated as boot/file effects; a
reverted file is itself the observable. Predictions marked "by code" follow the traced
functions; anything beyond that is labelled a hypothesis.

| # | Offset(s) | Mutation | Checksum repair | Predicted effect |
|---|---|---|---|---|
| 1 | `0x7DC6..0x7DC7` | Corrupt checksum only (`F1 01 -> F1 00`) | No | By code: `FUN_08002eec` fails → five RAM bytes default to `0,0,0,0,1` and `FUN_08002e84` rewrites the whole 12 B. File after boot should equal a fresh `hC02` block whose 5th payload byte is `0x01` (i.e. it reverts toward cap-00 form). This reproduces the PACKET.md probe behaviour at the neighbour byte |
| 2 | `0x7DC4` | `0x01 -> 0x81` (the observed cap difference), *without* repair | No | By code: same revert path as #1. If instead the file survives, the validator is not `FUN_08002eec` — falsifies the `hC02` mapping (it is not expected to survive) |
| 3 | `0x7DC4` | `0x01 -> 0x02`, *with* repair at `0x7DC6` (`sum(0x7DBC..0x7DC5)=…^0xFF`) | Yes | By code: block validates; the 5th RAM byte becomes `0x02`. Hypothesis (semantics UNKNOWN): some single-byte setting/counter differs in game. Watch the five RAM globals copied in `FUN_08002eec` success path to identify which variable this is |
| 4 | `0x7DC0..0x7DC3` | Set payload bytes 1–4 to `01 02 04 08`, with repair | Yes | By code: validates; first four RAM bytes take those values. Use with a RAM watchpoint to name the four globals (`*puRam08002f54.._f60`) — currently UNKNOWN |
| 5 | `0x7DBC..0x7DBF` | Break magic (`68 -> 00`), keep checksum as-is | No | By code: `FUN_0800a8c0` fails before checksum matters → same default+rewrite as #1. Distinguishes magic-failure from checksum-failure only via the rewrite (both paths converge) |
| 6 | `0x7F7A..0x7F7B` | Corrupt `lg02` checksum (`CA 01 -> CA 00`) | No | By code: `FUN_08041208` step 7 calls `FUN_08041444`, which **rebuilds** the payload by re-gathering from the source records, then rewrites `0xDC` B. Prediction: after boot the file's `lg02` block is byte-identical to before the mutation (payload re-gathers to all-zero, checksum back to `0x01CA`). If the payload instead comes back non-zero, the source records are not all empty — inspect what changed |
| 7 | `0x7EA4` (first gathered byte) | `0x00 -> 0x01`, with repair at `0x7F7A` | Yes | By code: validates and is *not* rebuilt (rebuild only happens on failure). If a later boot (with no further mutation) reverts this byte to `0x00`, that means a writer re-gathers it from source record 0 — timing that event identifies when `FUN_08041444` runs in normal play (currently: only on validation failure) |
| 8 | `0x7F79` (pad) | `0x00 -> 0xFF`, with repair | Yes | By code: should be inert (covered but never read as data). Any behavioural change falsifies the "pad" reading |
| 9 | `0x0000..0x0003` | Break `hE01` magic at SRAM base | n/a (magic-only check) | By code: `FUN_08041208` step 5 zero-fills `_DAT_080413c0` bytes at offset 0 and restamps the magic. Observable: file region at 0 is zeroed except the restored 4 magic bytes; the fill length reveals `_DAT_080413c0` if the zeroed extent can be measured against a pre-seeded pattern (seed `0x0004..` with `0xAA` first, without touching the magic, and see how far the zeroing reaches — but seeding may itself be erased by step 1; run step-5 test on a file whose other regions are valid as in cap-00) |
| 10 | `0x6094` (and in turn `0x6788, 0x6860, 0x7908, 0x7DC8`) | Break one magic byte, one region at a time | n/a unless that region is the checksummed large region | By code: that region is zero-filled (to its unknown length) and its magic restamped; nothing else changes. Measuring each zeroed extent against a `0xAA`-seeded file maps every magic-only region's length — this is the fastest way to close the main open question in §5. If one region instead *keeps* a repaired checksum or triggers the `+0x6F0` path, it is the large region |
| 11 | `0x7DC8..0x7DCB` | Break the second `hS02` magic | n/a | By code (`FUN_08041208` region-F branch is the hypothesis to test): if this is region F, expect a `0xD8`-byte zero-fill + magic restamp, and the `FUN_080413f8` side effect — 4 iterations of `FUN_08043690`/`func_0x08043808`, which may write `0x30` records elsewhere in the file. Diff the whole file after boot, not just this region. A whole-file diff that shows new `0x30`-record-shaped writes would locate the missing record writer |
| 12 | Candidate `0x30`-record space (zero sea, e.g. seed at `0x1000`) | Forge a record: 2-byte magic (unknown — try the first 2 bytes of each observed magic: `68 53`, `68 50`, `68 4D`, `65 4D`, `68 43`, `6C 67`), `u16@+2 = 0x0001`, rest 0, checksum at `+0x2E` repaired | Yes (`[rec, rec+0x2E)`) | Hypothesis test only: if any forged record is *accepted* (not erased, and `FUN_08043c78`-gated behaviour changes), its base/magic is found. Expected result with current knowledge: no effect, because the array base is unlocated — a null result here is uninformative and must not be reported as "records don't exist" |
| 13 | `0x7F7C..0x7FFF` (`0xFF` tail) | Zero the whole tail | No | By code: no traced reader/writer touches it, so nothing should change and the file should not be rewritten there. If the game rewrites `0xFF` back, an untraced writer owns this region — a new lead, report it as such |
| 14 | Whole file | Flip one byte in a zero payload area of a magic-only region (e.g. `0x6100`), no repair anywhere | No | By code: magic-only regions have no checksum, so this must survive a boot unchanged (unless that region is the large checksummed one — then step 1 erases it: a positive result here *identifies* the large region's location). This is the discriminating test between "magic-only" and "large checksummed" for each header |

Checksum-repair recipe (for tests 3, 4, 7, 8, 12), verified against both saves in §4:

```python
import struct
def repair(d: bytearray, start: int, covered: int):
    stored_at = start + covered
    d[stored_at:stored_at+2] = struct.pack("<H", (sum(d[start:start+covered]) & 0xFFFF) ^ 0xFF)
# hC02: repair(d, 0x7DBC, 10)   lg02: repair(d, 0x7EA0, 0xDA)
```

### Open questions (carried into `save-format.json`)

1. SRAM file offsets and lengths of `FUN_08041208` regions A–D and F (the `_DAT_08041388..`
   literals), and which observed magic belongs to which region — closable by fuzz test 10.
2. Location, covered length (`_DAT_080413a0`), and semantics of the large `+0x6F0`-checksum
   region — closable by fuzz tests 10/14.
3. SRAM bases (`_DAT_0804395c`, `_DAT_080439b4`), record count, 2-byte magic, and field
   semantics of the `0x30`-byte records; identity of their writer (`0x08043718` /
   `0x08043808` are called but not decompiled).
4. Source region (`_DAT_080414a0`, length `_DAT_080414b0`) whose 20-byte records feed the
   `lg02` gather in `FUN_08041444`, and the meaning of the gathered byte (`+0x12` in buffer).
5. All RAM mirror addresses (every `_DAT_*`/`puRam*` pointer value) and the gameplay
   semantics of the five `hC02` payload bytes (the `0x01/0x81` byte at `0x7DC4` especially).
6. Who owns the `0xFF` tail at `0x7F7C..0x7FFF`, and the dynamic SRAM flag array read by
   `FUN_08040d74`.
7. Why `eM02` (at `0x7908`) starts with `0x65` while every other magic starts with `0x68`.
