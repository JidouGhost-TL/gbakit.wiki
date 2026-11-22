> **[← Back to Galidor - Defenders of the Outer Dimension](Galidor-Defenders-of-the-Outer-Dimension)** · **[Save Data Index](Save-Data)** · Release Key: `AG8E-r0-f78f2dee2a7af91c` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/galidor-defenders-of-the-outer-dimension/galidor-defenders-of-the-outer-dimension.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/galidor-defenders-of-the-outer-dimension/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — Galidor: Defenders of the Outer Dimension (USA) (En,Fr,De,Es,It,Nl,Sv,Da)

Release `AG8E-r0-f78f2dee2a7af91c` · Game code `AG8E` · ROM SHA-256 `f78f2dee2a7af91c6787b566df20ac8c293b4ee5f366f96ae426a6e9b47031e4`

Clean-room derivation: only `saves/*.sav`, `ghidra/decompiled.c` (140 functions), `ghidra/callgraph.json`, `ghidra/save_related_functions.c`, and standard GBA hardware facts were used.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

### Proven (code + `.sav` bytes agree, `CONFIRMED_VERIFIED`)

- **Physical media**: 512-byte EEPROM (`EEPROM 4K`), SDK tag `EEPROM_V122`, accessed as a serial device at `0x0D000000` via DMA3.
- **Raw-to-logical byte mapping**: every 8-byte block in the `.sav` file is the reverse of the game's logical EEPROM byte order. This is proven by the unpacking code in `FUN_080279f0` and by the fact that the magic and checksum only verify after this transform.
- **Header magic**: logical byte `0` = `0x28` (`'('`), written by the formatter `FUN_080237e0` (`0x080237e0`) and tested by `FUN_08023a24` (`0x08023a24`).
- **Checksum**: 16-bit byte-sum over logical bytes `3..511`, stored big-endian at logical bytes `1..2`. Computed == stored on **both** captures (Section 4).
- **Geometry**: a 3-byte header followed by **five 100-byte sectors** (offsets 3, 103, 203, 303, 403) plus 9 unused trailing bytes. The 100-byte size is proven by the literal call `FUN_08023a24(100)` in `FUN_08007f20` and by the sector-1..4 word-21 values `0,1,2,3` in the saves (Section 2).
- **Sector 0 default contents** and the **blank profile template** (sectors 1-4) match the initialisation code byte-for-byte, except three sector-0 words that gameplay had already changed.

### Static-only (`CONFIRMED_STATIC`)

- Function roles inside the SDK stack (Section 3) where the decompiler dropped arguments or left literal-pool values unresolved, and initialised field values that have no observed mutation yet.

### Open / unknown

- The gameplay meaning of almost every sector field. Both captures are near-initial states: sectors 1-4 are still untouched blank templates, and only sector-0 words 10, 16, 18 changed between the captures.
- The actual EWRAM/IWRAM addresses of the RAM mirrors (Ghidra did not resolve the literal-pool pointers).
- No caller that writes a sector during gameplay exists in the traced 140-function corpus. `FUN_08007f20` is the only sector-API caller found.

The PACKET cold-reload probe is fully explained by the code: raw `.sav` offset `0x5` is the checksum low byte (logical byte 2), so mutating it makes `FUN_08023a24` reformat the EEPROM to blank (Section 4.3).

---

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Source |
|---|---|---|
| Media | EEPROM, 512 bytes ("EEPROM 4K" = 4 Kbit) | PACKET media tag; files are 512 bytes; format writes 64×8 bytes |
| SDK tag | `EEPROM_V122` (at `EEPROM_V122@196004` in ROM) | PACKET |
| Bus address | `0x0D000000` (EEPROM serial data line, DMA3) | `FUN_080279f0` / `FUN_08027aa0` pass `0xd000000` to `FUN_08027970` |
| File fill byte | `0x00` (erased state written by `FUN_080237e0`) | Both `.sav` files are predominantly `0x00` |
| Sector size | 100 bytes (`0x64`) = 25 × u32 LE | `FUN_08007f20` calls `FUN_08023a24(100)`; strides in `.sav` repeat every 100 bytes |
| Sectors | 5 (indices 0-4), at logical offsets 3, 103, 203, 303, 403 | `offset = 100 * sector + 3` in `FUN_08023928` / `FUN_080239c0` |
| Copies / backup | One copy of each sector. No A/B ping-pong found. | Full-corpus search (Section 3.4) |
| Generation counter | None found | Section 2.3 |
| Integrity | One global 16-bit sum over bytes 3..511 | `FUN_08023830` |

### 2.1 Raw `.sav` bytes vs logical EEPROM bytes (critical)

`FUN_080279f0` (EEPROM read) unpacks the 64 serial bits into 4 u16 values stored **descending** from `buffer+6`. The emulator's `.sav` therefore stores each 8-byte EEPROM block in reverse byte order relative to the game's logical addressing:

```
logical_byte(i) = raw_sav_byte( (i // 8) * 8 + (7 - (i % 8)) )
raw_sav_byte(j) = logical_byte( (j // 8) * 8 + (7 - (j % 8)) )
```

All offsets in this report (and in `save-format.json`) are **logical EEPROM offsets** unless explicitly marked "raw". Example, first block:

| | Bytes |
|---|---|
| Raw `.sav` 0x00-0x07 (cap-00) | `01 00 00 00 28 62 14 28` |
| Logical 0x00-0x07 | `28 14 62 28 00 00 00 01` = magic `0x28`, checksum `0x1462`, sector-0 word 0 = `0x28`, word 1 low byte `1` |

Without this transform the header looks meaningless and the checksum does not verify; with it, everything verifies exactly (Section 4). This also means a `.sav` editor must reverse each 8-byte block before editing and reverse back afterwards.

### 2.2 Layout map (logical offsets)

| Offset | Size | Content |
|---:|---:|---|
| 0x000 (0) | 1 | Magic `0x28` |
| 0x001 (1) | 2 | Checksum, big-endian |
| 0x003 (3) | 100 | Sector 0 — global/config sector (word 0 = `0x28`) |
| 0x067 (103) | 100 | Sector 1 — profile, template `word0=0x10000000, word21=0, word24=1` |
| 0x0CB (203) | 100 | Sector 2 — profile, `word21=1` |
| 0x12F (303) | 100 | Sector 3 — profile, `word21=2` |
| 0x193 (403) | 100 | Sector 4 — profile, `word21=3` |
| 0x1F7 (503) | 9 | Unused tail, always `0x00` in samples, checksum-covered |

There is no second copy of any sector and no mirrored region. The only redundancy is the per-block hardware verify (`FUN_08027b7c` re-reads and compares each 8-byte block after writing) and the whole-image checksum.

### 2.3 Selection rule and counters

- Boot validation order in `FUN_08023a24` (`ghidra/decompiled.c:3768`): sector size must satisfy `1 <= size <= 511`; then header block is read; if byte 0 is not `0x28`, or the stored checksum does not match `FUN_08023830`, the EEPROM is reformatted by `FUN_080237e0`. Any read failure also leads to the format path.
- `FUN_08007f20` (`ghidra/decompiled.c:2281`) then reads sector 0. If sector-0 word 0 is not `0x28`, it initialises sector 0 in RAM and writes sectors 0-4 (Section 3.4). If word 0 is `0x28` and **sector-0 word 5 < 4**, it loads profile sector `word5 + 1` into a second RAM buffer. Word 5 is therefore the active-profile selector (observed `0` in both saves → sector 1).
- Sector API sentinel: passing sector index `0x400` to `FUN_08023928` / `FUN_080239c0` means "previous sector + 1", tracked in RAM (`_DAT_080239a8` for writes, `_DAT_08023a0c` for reads). No traced caller uses the sentinel.
- The profile word at byte offset `+84` (word 21) holds `0,1,2,3` in sectors 1-4. Code proves this is written at format time as `sector_index - 1` (Section 3.4); it is a stored slot copy, **not** evidence of a generation counter. No other counter-like field changes monotonically between the captures except sector-0 word 18 (`0 → 1`), whose role is unknown.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 How callers were mapped

Two evidence sources were combined:

1. `ghidra/callgraph.json` (140 nodes). It correctly records the SDK-internal edges, e.g. `0x080279f0 → 0x08027970`, `0x0802368c → 0x0802366c`, `0x08023928 → {0x08023720, 0x08023830}`.
2. Text search of `ghidra/decompiled.c` for the `func_0x…` alias spellings. This was essential: the game-level calls in `FUN_08007f20` appear as `func_0x08023a24(100)`, `func_0x080239c0(…)`, `func_0x08023928(…)`, which the callgraph does **not** record (it lists those functions with empty caller lists). Every caller claim below was confirmed by reading the function body at the cited line.

Known decompiler artefacts, flagged wherever they matter:

- `FUN_08023928` is displayed calling `FUN_08023720(offset, buffer)` with the length argument missing; `FUN_080239c0` similarly calls `FUN_0802368c(offset, buffer)`. The length is inferred to be the sector size (100) from `FUN_08023a24(100)` and the observed strides.
- `FUN_08007f20`'s first write is displayed as `func_0x08023928(piVar1)` with no sector argument; the destination is sector 0 by the offset formula and by the observed `.sav` contents.
- All `_DAT_0802xxxx` / `_DAT_0800xxxx` literal-pool values (RAM pointers, limits such as `_DAT_080238a8`, the sector-size global) were not resolved to numbers by Ghidra, so RAM addresses and a few limits are stated as unresolved rather than guessed.

### 3.2 Low-level hardware I/O driver

| Addr | Role | Evidence |
|---|---|---|
| `0x08027970` | DMA3 transfer engine | Saves/restores a control halfword, writes src (`_DAT_080279e0`), dst (`_DAT_080279e4`), and `count \| 0x80000000` (enable) to `_DAT_080279e8`, then busy-waits while bit `0x8000` of the control halfword is set. Consistent with the DMA3 register block at `0x040000D4`. |
| `0x080279f0` | EEPROM **read** one 8-byte block | Builds the serial command (two `1` start bits + address bits; address-bit count from device struct `+8`; block limit from struct `+4`), DMAs it to `0x0D000000` with length `addr_bits + 3`, DMAs `0x44` halfwords back from `0x0D000000`, and unpacks 64 bits into 4 u16s stored descending from `buffer+6`. Called in `ghidra/save_related_functions.c:98` as an MMIO seed. |
| `0x08027aa0` | EEPROM **write** one 8-byte block | Expands 4 u16s (64 data bits) + address bits into the serial bitstream, DMAs `addr_bits + 0x43` halfwords to `0x0D000000`, calls `FUN_080278a4`, polls the EEPROM data line (`0x0D000000 & 1`) and a status flag for write completion (error sentinel on timeout), then calls `FUN_0802792c`. |
| `0x08027b7c` | EEPROM **verify** | Re-reads the block via `FUN_080279f0` and compares all 4 u16s; returns `0` on match, `0x8000` on mismatch. |
| `0x080278a4` | DMA/IRQ channel setup (aux) | Only caller is `FUN_08027aa0`. Manipulates channel pointers and a `8 << channel` bit; no save data flows through it. `CONFIRMED_STATIC`. |
| `0x0802792c` | DMA/IRQ channel teardown (aux) | Only caller is `FUN_08027aa0`; clears the same `8 << channel` bit and restores the saved value. `CONFIRMED_STATIC`. |

This is the classic Nintendo AGB EEPROM serial protocol: the EEPROM is not memory-mapped for data; every 8-byte block is clocked in/out bit-by-bit through `0x0D000000` using DMA3. There is no SRAM (`0x0E000000`) or Flash (`0x5555/0x2AAA`) code in the save path; the only other MMIO-seeded functions in `ghidra/save_related_functions.c` are the two seeds above (`0x080279f0`, `0x08027aa0`).

### 3.3 Byte/sector serialization layer (SDK, `EEPROM_V122`)

| Addr | Function | Behaviour |
|---|---|---|
| `0x0802366c` | memcpy | Byte copy `(src, dst, len)`. Used by both directions below (argument order flipped between callers). |
| `0x0802368c` | ReadBytes(offset, ram, len) | Validates args and limit. Converts offset to `block = offset>>3`, `intra = offset&7`. Per chunk: `FUN_080279f0` read + `FUN_08027b7c` verify, each retried until the attempt counter reaches 2 (3 attempts), then copies the slice out. Returns 1/0. |
| `0x08023720` | WriteBytes(offset, ram, len) | Read-modify-write per 8-byte block: read+verify, insert new bytes via `FUN_0802366c`, `FUN_08027aa0` write, verify again; each stage retried 3 times. Returns 1/0. This is why even a 2-byte checksum update rewrites whole 8-byte blocks. |
| `0x08023830` | Checksum | Section 4. Returns `-1` on read failure, else the running sum. |
| `0x08023928` | WriteSector(ram, sector) | Busy-guarded. `sector == 0x400` → last-written+1. `eeprom_offset = sector_size * sector + 3`. Writes the sector via `FUN_08023720`, then recomputes the checksum and writes it big-endian at offset 1, then records last-written sector. Returns 1 / `-1`. |
| `0x080239c0` | ReadSector(ram, sector) | Busy-guarded. `sector == 0x400` → last-read+1. Reads `sector_size` bytes from `sector_size * sector + 3` via `FUN_0802368c` into RAM verbatim. Returns 1 / `-1`. |
| `0x08023a24` | InitSectors(sector_size) | The boot validator/formatter described in Section 2.3. Calls config helpers `FUN_08027804(4)` and `FUN_0802786c(2, out)` first; both must return 0 to proceed. Returns a software-division result (`FUN_0802dfe4` is `__aeabi`-style divide, not save logic). |
| `0x080237e0` | Format | Writes block `{0x28,0,0,0,0,0,0,0}` at offset 0, then zeroed blocks at offsets `8,16,…,504` (loop `1..0x3F << 3`): the full 512 bytes. Returns 1/0. |
| `0x08027804` | SDK config helper | Argument 4 / `0x40` select different register writes; anything else returns 1 and aborts init. Exact register unresolved. Static-only. |
| `0x0802786c` | SDK config helper | For arg ≤ 3 stores the arg, forms a table pointer `arg*4 + base` and returns a config word via the out-pointer; arg > 3 returns true and aborts init. Called with 2. Static-only. |

Internal call graph (all edges confirmed in both sources unless noted):

```
FUN_08023a24 ──► FUN_0802368c ──► FUN_080279f0 ──► FUN_08027970 (DMA3)
             │                └─► FUN_08027b7c ──► FUN_080279f0
             │                └─► FUN_0802366c (memcpy)
             ├──► FUN_08023830 ──► FUN_0802368c
             └──► FUN_080237e0 ──► FUN_08023720 ──► FUN_08027aa0 ──► FUN_08027970
FUN_08023928 ──► FUN_08023720 ──► FUN_080279f0 / FUN_08027b7c / FUN_08027aa0
             └──► FUN_08023830          FUN_08027aa0 ──► FUN_080278a4, FUN_0802792c
FUN_080239c0 ──► FUN_0802368c
```

### 3.4 Game-level callers (the only ones in the corpus)

#### `FUN_08007f20` (`0x08007f20`) — save-system boot/load, `ghidra/decompiled.c:2281`

No callers in the corpus; presumably reached from main-loop code outside the 140 functions. It is the **only** caller of `FUN_08023a24`, `FUN_08023928`, `FUN_080239c0`, and `FUN_08007e48`.

Happy path (valid save) — **no RAM mutation**, pure deserialisation:

1. `FUN_08023a24(100)` — validates header + checksum (may silently reformat if corrupt).
2. `FUN_080239c0(sector0_ram, 0)` — loads sector 0 (100 bytes at EEPROM offset 3) verbatim into the global RAM struct (pointer from `_DAT_08007fc8`; numeric RAM address unresolved).
3. If `sector0.word0 == 0x28` and `sector0.word5 < 4`: `FUN_080239c0(profile_ram, word5 + 1)` — loads the active profile sector.

First-boot path (`word0 != 0x28`) — mutates the RAM struct, then flushes:

| RAM field (sector-0 struct) | Value set | Observed in `.sav` |
|---|---|---|
| word 0 | `0x28` | `0x28` ✓ |
| word 1, 2, 3 | `1, 1, 1` | `1, 1, 1` ✓ |
| word 4 | `0` | `0` ✓ |
| words 6-9 | `0` (loop from word 9 down) | `0` ✓ |
| words 10-13 | `-1` (`0xFFFFFFFF`, loop from word 13 down) | words 11-13 still `-1`; word 10 later mutated by gameplay |
| word 14 | `1` | `1` ✓ |
| word 15 | `0` | `0` ✓ |
| word 16 | `-1` | later mutated by gameplay to `0` |
| word 5, 17-24 | untouched (stay 0 from format) | word 5 = 0 ✓; word 18 later mutated to `1` |

Then `FUN_08023928(struct, sector 0)` flushes it (and rewrites the global checksum).

Next, `FUN_08007e48(0)` builds a blank profile, and the **same RAM buffer** is written to sectors 1-4 with word 21 incremented in RAM between writes:

```
FUN_08023928(buf, 1)   // word21 = 0
*(buf + 0x54) += 1     // word21 = 1   (0x54 = byte 84 = word 21)
FUN_08023928(buf, 2)
*(buf + 0x54) += 1     // word21 = 2
FUN_08023928(buf, 3)
*(buf + 0x54) += 1     // word21 = 3
FUN_08023928(buf, 4)
```

This predicts sectors 1-4 word 21 = `0,1,2,3` — exactly what both `.sav` files contain. It also proves there is **no separate backup copy**: the four profile sectors are written once, sequentially, from one template buffer.

#### `FUN_08007e48` (`0x08007e48`) — profile template builder, `ghidra/decompiled.c:2247`

Only caller: `FUN_08007f20`, with argument 0.

| RAM field (profile struct) | Value set |
|---|---|
| words 0-20 | `0` (loop from word 20 down) |
| word 0 | then `\|= 0x10000000` → EEPROM byte `+3` = `0x10` |
| word 21 (`0x15`) | = argument (0) |
| word 22, 23 | `0` |
| word 24 (`0x18`) | copied from another RAM struct at `+0xC` (observed `1`); also mirrored into a table at `arg*4 + base + 0x28` |

Observed profile sectors in both saves are byte-identical to this template. Since the two captures differ only inside sector 0, **no profile sector was written between the captures** — gameplay had not yet saved into a profile, or profile saves reuse identical values (indistinguishable; stated as unknown in the JSON).

#### Missing gameplay writers

A full-text search of `ghidra/decompiled.c` finds no other call to the sector API. Therefore the code that (a) changed sector-0 words 10, 16, 18 during play and (b) re-flushed sector 0 via `FUN_08023928` is **outside the traced corpus** (or calls through a pointer the trace did not resolve). This is the single biggest gap in the corpus and the reason field semantics below stay at `HYPOTHESIS`/`UNKNOWN`.

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic

| Location (logical) | Bytes | Written by | Checked by |
|---|---|---|---|
| Header byte 0 | `28` (`'('`) | `FUN_080237e0`: `auStack_10[0] = 0x28` (`decompiled.c:3622`) | `FUN_08023a24`: `cStack_18 == '('` (`decompiled.c:3790`) |
| Sector-0 word 0 (offset 3) | `28 00 00 00` (u32 LE 40) | `FUN_08007f20`: `*piVar1 = 0x28` (`decompiled.c:2300`) | `FUN_08007f20`: `*piVar1 == 0x28` (`decompiled.c:2294`) |

There are no ASCII magic strings (consistent with PACKET `ascii_magic_strings: []`).

Decompiled proof (header check + checksum compare, `FUN_08023a24`, condensed):

```c
iVar3 = FUN_0802368c(0, &cStack_18, 8);            // read header block
if (cStack_18 == '(') {                            // 0x28
  uVar4 = FUN_08023830();                          // recompute sum
  if (((uint)CONCAT11(uStack_17, uStack_16) != (uVar4 & mask))
      && (FUN_080237e0() == 0)) goto fail;         // mismatch -> reformat
  ...
} else {
  FUN_080237e0();                                  // no magic -> reformat
}
```

### 4.2 Checksum formula

```
stored   = (logical[1] << 8) | logical[2]                 // big-endian u16 at offset 1
computed = ( Σ logical[i]  for i = 3 .. 511 ) & 0xFFFF    // byte sum, no seed, no complement
```

Decompiled proof:

- `FUN_08023830` (`decompiled.c:3649`): reads offset 3 len 8, sums its first 5 bytes (offsets 3-7); then loops `offset = 8, 16, …` reading 8 bytes and summing all 8, while `offset <= _DAT_080238a8`. Returns `-1` on any read failure.
- `FUN_08023928` (`decompiled.c:3711`): after writing a sector, `sum = FUN_08023830(); buf[0] = sum >> 8; buf[1] = sum & 0xFF; FUN_08023720(1, buf, 2);`
- `FUN_08023a24` compares `CONCAT11(byte1, byte2)` (i.e. big-endian) against `sum & mask`.

Notes on precision:

- The JSON schema's algorithm enum has no `sum16_be`; `save-format.json` records `sum16_le` as the nearest enum value and spells out the real (big-endian storage) formula in `formula_detail`. The summation itself is byte-wise, so endianness applies only to storage.
- The exact loop bound `_DAT_080238a8` is an unresolved literal. The sum is proven to cover at least offsets 3..502 (the last non-zero byte is at 499); bytes 503-511 are zero in both samples, so ends 503..511 are indistinguishable from the samples alone. The 512-byte EEPROM size and the 64-block format support 511; the fuzzing plan (Section 6, tail target) settles it empirically.
- There is **no per-sector checksum** and no CRC/XOR/complement anywhere in the save path (full-corpus search). Integrity is this one global sum — which is why any single-byte corruption anywhere in 3..511 invalidates the whole save.

### 4.3 Python verification (executed in this workspace)

Transform: reverse each 8-byte raw block, then apply the formula.

```
/tmp/verify.py output:
saves/cap-00-future-0.sav: len=512 logical[0]=0x28 stored_BE@1=0x1462 computed_sum(log[3:512])&0xFFFF=0x1462 match=True
saves/cap-01-future-1.sav: len=512 logical[0]=0x28 stored_BE@1=0x0c6c computed_sum(log[3:512])&0xFFFF=0x0c6c match=True
```

| File | Stored (logical 1-2, BE) | Computed Σ logical[3:512] & 0xFFFF | Match |
|---|---|---|---|
| `cap-00-future-0.sav` | `0x1462` | `0x1462` | ✅ |
| `cap-01-future-1.sav` | `0x0C6C` | `0x0C6C` | ✅ |

Cross-checks performed:

- Raw (untransformed) sums do **not** match (e.g. cap-00 raw Σ[3:512] = `0x14FF`), so the block-reverse transform is necessary, not cosmetic.
- The inter-capture diff is only 11 raw bytes, all inside sector 0 plus the 2 checksum bytes; the checksum delta (`0x1462 → 0x0C6C`) equals the byte-sum delta of the sector-0 changes exactly.
- PACKET probe corroboration: raw offset `0x5` maps to logical byte 2 (checksum low byte). Mutating it must reformat — PACKET reports `integrity_check_confirmed: true`, `reverted_to_blank_on_mutation: true`, `save_rewritten_after_mutation: true`. Independent confirmation of both the transform and the stored offset.
- Blank-format prediction: after `FUN_080237e0`, logical bytes are `28 00 00 …`, so the stored checksum would be `0x0000`; `FUN_08023a24` on such an image computes `0` and passes, after which `FUN_08007f20` rebuilds sectors 0-4 because sector-0 word 0 (offset 3) is `0`, not `0x28`.

---

## 5. Complete Field Map Table

Offsets are **logical EEPROM offsets** (add the sector base for sector-relative words). "Raw offset" for header fields is given where it differs materially; for any logical offset `i`, raw = `(i//8)*8 + (7 - i%8)`. RAM Mirror Addr is the unresolved literal-pool pointer for every field (see note below the table). Confidence meanings: `CONFIRMED_VERIFIED` = code + both `.sav` files; `CONFIRMED_STATIC` = code only (or code + unchanged observed value); `HYPOTHESIS` = inferred semantics; `UNKNOWN` = no semantic evidence.

RAM mirror note: sector 0 lives in the struct pointed to by `_DAT_08007fc8`, profiles in the struct(s) pointed to by `_DAT_08007e88` / `_DAT_08007fcc` and the load target `uRam08007fe4`. None of these literal-pool values were resolved to `0x02xxxxxx`/`0x03xxxxxx` numbers in the decompilation, so the JSON records `ram_addr: null` throughout. This is an honest gap, not an omission.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| 0x000 | 1 | u8 | unresolved (`FUN_08023a24` stack buf) | `0x080237e0` | `0x08023a24` | `0x28` / `0x28` | CONFIRMED_VERIFIED | Format writes `0x28`; init tests `== '('`. Raw offset 7. |
| 0x001 | 2 | u16 big-endian (stored) | unresolved (stack buf in `0x08023928`) | `0x08023928` (via `0x08023830` + `0x08023720`) | `0x08023a24` | `0x1462` / `0x0C6C` | CONFIRMED_VERIFIED | Recomputed & rewritten after every sector write; verified at boot. Raw offsets 6 (hi), 5 (lo). Section 4. |
| 0x003 | 4 | u32 LE | sector-0 struct word 0 | `0x08007f20` → `0x08023928` | `0x08007f20` (via `0x080239c0`) | `0x28` / `0x28` | CONFIRMED_VERIFIED | Init sets `*piVar1 = 0x28`; load tests it to decide initialised vs first-boot. |
| 0x007 | 4 | u32 LE | sector-0 word 1 | `0x08007f20` | `0x08007f20` | `1` / `1` | CONFIRMED_STATIC | Init `piVar1[1]=1`. No other traced reader/writer; semantics unknown. |
| 0x00B | 4 | u32 LE | sector-0 word 2 | `0x08007f20` | `0x08007f20` | `1` / `1` | CONFIRMED_STATIC | Init `piVar1[2]=1`. Semantics unknown. |
| 0x00F | 4 | u32 LE | sector-0 word 3 | `0x08007f20` | `0x08007f20` | `1` / `1` | CONFIRMED_STATIC | Init `piVar1[3]=1`. Semantics unknown. |
| 0x013 | 4 | u32 LE | sector-0 word 4 | `0x08007f20` | `0x08007f20` | `0` / `0` | CONFIRMED_STATIC | Init `piVar1[4]=0`. |
| 0x017 | 4 | u32 LE | sector-0 word 5 | (no traced writer) | `0x08007f20` | `0` / `0` | CONFIRMED_STATIC | **Active-profile selector**: if `< 4`, sector `word5+1` is loaded. Stays 0 from format; any gameplay writer is outside the corpus. |
| 0x01B | 16 | bytes (4× u32) | sector-0 words 6-9 | `0x08007f20` | `0x08007f20` | all `0x00` / all `0x00` | CONFIRMED_STATIC | Zeroed by init loop from word 9 down. Never mutated in samples. |
| 0x02B | 4 | u32 LE | sector-0 word 10 | `0x08007f20` init `-1`; gameplay writer outside corpus | `0x08007f20` | `0xFFFFFFFF` / `0x00000001` | CONFIRMED_VERIFIED (mutation) / UNKNOWN (meaning) | Init sets `-1` (words 10-13 loop). Changed `-1 → 1` between captures while words 11-13 stayed `-1`, proving an untraced in-RAM mutation + sector-0 re-flush. Hypothesis: one-shot progress flag. |
| 0x02F | 12 | bytes (3× u32) | sector-0 words 11-13 | `0x08007f20` init `-1` each | `0x08007f20` | `0xFF`×12 / `0xFF`×12 | CONFIRMED_STATIC | Same init loop as word 10. Unchanged. The `-1` pattern suggests empty-slot sentinels (hypothesis). |
| 0x03B | 4 | u32 LE | sector-0 word 14 | `0x08007f20` | `0x08007f20` | `1` / `1` | CONFIRMED_STATIC | Init `piVar1[0xE]=1`. Semantics unknown. |
| 0x03F | 4 | u32 LE | sector-0 word 15 | `0x08007f20` | `0x08007f20` | `0` / `0` | CONFIRMED_STATIC | Init `piVar1[0xF]=0`. |
| 0x043 | 4 | u32 LE | sector-0 word 16 | `0x08007f20` init `-1`; gameplay writer outside corpus | `0x08007f20` | `0xFFFFFFFF` / `0x00000000` | CONFIRMED_VERIFIED (mutation) / UNKNOWN (meaning) | Init `piVar1[0x10]=-1`. Changed `-1 → 0` between captures. |
| 0x047 | 4 | u32 LE | sector-0 word 17 | none traced | `0x08007f20` (as part of sector copy) | `0` / `0` | UNKNOWN | Zero from format in both captures; no writer/reader references this word. |
| 0x04B | 4 | u32 LE | sector-0 word 18 | gameplay writer outside corpus | `0x08007f20` (sector copy) | `0` / `1` | CONFIRMED_VERIFIED (mutation) / UNKNOWN (meaning) | Changed `0 → 1` between captures with no traced writer. Hypothesis: early progress counter/flag. One of only 3 mutated words. |
| 0x04F | 24 | bytes (6× u32) | sector-0 words 19-24 | none traced | `0x08007f20` (sector copy) | all `0x00` / all `0x00` | UNKNOWN | Reserved/zero tail of sector 0. |
| 0x067 / 0x0CB / 0x12F / 0x193 (+0) | 4 each | u32 LE | profile word 0 (×4 sectors) | `0x08007e48` → `0x08023928` | `0x08007f20` (sector copy) | `0x10000000` in all 4 sectors, both files | CONFIRMED_STATIC | Template zeroes words 0-20 then `word0 \|= 0x10000000` (EEPROM byte `+3` = `0x10`). Hypothesis: bit 28 = profile-valid flag; no traced reader tests it. |
| sector base +4 … +83 | 80 each | bytes (20× u32) | profile words 1-20 | `0x08007e48` (zeroed) | `0x08007f20` (sector copy) | all `0x00` in all sectors, both files | UNKNOWN | This is where per-profile progress would live, but every byte is still the blank template. Nothing can be mapped semantically from these captures. |
| sector base +84 (0x0BB / 0x11F / 0x183 / 0x1E7) | 4 each | u32 LE | profile word 21 | `0x08007e48` (sets arg), `0x08007f20` (increments between writes) | `0x08007f20` (sector copy) | sectors 1-4: `0, 1, 2, 3`, both files | CONFIRMED_VERIFIED | `*(buf+0x54) += 1` between the sector 1→2→3→4 format writes. Proves the 100-byte geometry. Whether gameplay reuses it as a counter is unproven. |
| sector base +88 | 8 each | bytes (2× u32) | profile words 22-23 | `0x08007e48` | `0x08007f20` (sector copy) | `0, 0` in all sectors | CONFIRMED_STATIC | Template sets both to 0. Semantics unknown. |
| sector base +96 (0x0C7 / 0x12B / 0x18F / 0x1F3) | 4 each | u32 LE | profile word 24 | `0x08007e48` | `0x08007f20` (sector copy) | `1` in all 4 sectors, both files | CONFIRMED_STATIC | Copied from another RAM struct (`+0xC`) and mirrored to a slot table. Source struct unresolved; semantics unknown. |
| 0x1F7 (503) | 9 | bytes | none | `0x080237e0` (zeroed) | `0x08023830` (summed) | all `0x00` / all `0x00` | CONFIRMED_STATIC | Dead tail past sector 4 (ends at 503). Only format writes it and the checksum reads it. |

### Inter-capture diff (the only gameplay evidence in the corpus)

Logical offsets that changed from `cap-00` to `cap-01`: checksum bytes 1-2 (`0x1462→0x0C6C`, derived), sector-0 word 10 (`-1→1`), word 16 (`-1→0`), word 18 (`0→1`). Everything else — including all four profile sectors — is byte-identical. Interpretation: between the captures the game booted, loaded sector 0 + sector 1, mutated three words in the sector-0 RAM struct through code outside the corpus, and re-flushed sector 0 (which also rewrote the global checksum). No profile save occurred.

---

## 6. Save Fuzzing & Counterfactual Verification Plan

General repair procedure for every target marked "checksum repair": transform the `.sav` (reverse each 8-byte block), edit in logical space, recompute `sum(logical[3:512]) & 0xFFFF`, store it big-endian at logical 1-2, reverse each block back. Load from the paired save state / cold-boot the mutated `.sav` and observe UI, RAM (the 100-byte sector structs), and whether the `.sav` is rewritten.

| # | Logical offset (raw equiv.) | Mutation | Checksum repair? | Predicted observable |
|---|---|---|---|---|
| 1 | 0 (`raw 7`) | `0x28 → 0x29` | No (byte 0 is outside the covered range; this isolates the magic test) | `FUN_08023a24` reformats via `FUN_080237e0`. Boot looks like a first boot; `.sav` rewritten with fresh sectors 0-4; prior progress gone. |
| 2 | 1-2 (`raw 6,5`) | Flip one checksum bit (this is exactly the PACKET probe at raw `0x5`) | No | Already confirmed by PACKET: checksum mismatch → reformat to blank, save rewritten. Re-run only as a control. |
| 3 | 3 (`raw 4`) | Sector-0 word 0 `0x28 → 0x29` (u32) | Yes | Header checks pass, but `FUN_08007f20` treats sector 0 as uninitialised: defaults restored and sectors 0-4 rewritten (profiles reset to templates). Distinguishes the two independent `0x28` checks. |
| 4 | 23 | Sector-0 word 5 = `1`, then `2`, then `3`; separately `4` | Yes | `1-3`: profile sectors 2/3/4 are loaded instead of sector 1 (pre-mark the target sector's word 21 with a distinct value, with repair, to make the load observable in RAM). `4`: the `word5 < 4` guard fails, no profile is loaded — the profile RAM buffer keeps its prior contents, a measurable difference. |
| 5 | 43 | Sector-0 word 10 back to `0xFFFFFFFF` in the cap-01 save | Yes | If the event that set it to `1` re-triggers or a UI element reverts, word 10 is a one-shot progress flag. Companion test: set words 11-13 (47, 51, 55) from `-1` to `0`/`1` one at a time — if they are empty-slot sentinels, the game may show a phantom entry or misbehave, which is itself diagnostic. |
| 6 | 67 | Sector-0 word 16 back to `0xFFFFFFFF` in cap-01 | Yes | Tests whether the `-1 → 0` transition gates anything (e.g. a "seen/cleared" marker). No visible change would mark it passive. |
| 7 | 75 | Sector-0 word 18 = `2` (then larger values, e.g. `10`, `255`) | Yes | Look for a matching counter/flag in UI or in the sector-0 RAM struct after load. A range-check crash or reformat would reveal validation outside the corpus. |
| 8 | 106 (and the selected sector's equivalent) | Profile word 0 byte `+3`: `0x10 → 0x00` (word 0 becomes 0) | Yes | If bit 28 is a valid flag, the profile may be treated as absent or be re-templated on the next save. If a later in-game save rewrites `0x10000000`, the bit is confirmed as maintained state; if nothing ever changes, it is write-only template decoration. |
| 9 | 287 (sector 2 word 21; repeat per sector) | Word 21 = `99` | Yes | `99` appearing in UI/RAM after loading that sector proves word 21 is a live counter; no effect proves it is only a format-time slot copy. Load the mutated sector by also setting sector-0 word 5 (target 4) so the right profile is selected. |
| 10 | 199 (and 299/399/499) | Profile word 24 = `2` (then `0`) | Yes | Discriminates version/count semantics of the word copied from the external struct. Watch for a version-mismatch rejection or a changed tally. |
| 11 | 503-511 | Fill tail with `0xAA`, first without repair, then the same file with repair | Both variants | Without repair: reformat is predicted if the checksum loop truly reaches the last blocks — a non-reformat result would prove the loop bound is below 503 and force a correction of covered range in this report. With repair: predicted zero observable effect (dead space). |
| 12 | 7, 11, 15 (sector-0 words 1-3) | Set each from `1` to `0` and to `2`, one at a time | Yes | These init-time `1`s have no traced reader; any UI/behaviour change localises their meaning, and no change across all three supports "unused constants written by init". |
| 13 | any profile word in 1-20 (e.g. sector 1 offset 107) | Set a marker byte in the *selected* profile (word 5 = 0 → sector 1) | Yes | After load, find the marker in the profile RAM buffer to confirm the RAM mirror base empirically — this resolves the report's main open question (unresolved RAM addresses) without needing the ROM literals. Then mutate via RAM during play to find the untraced gameplay writer by watching which words change before a save. |

Safety note: every mutation except #1 and #2 requires the checksum repair above; without it the game will (by design) reformat and the test measures only the integrity path — which is itself the prediction for #2 and #11.

---

## Appendix A. Function Index (save-relevant)

| Addr | Name used here | One-line role |
|---|---|---|
| `0x08007e48` | `FUN_08007e48` | Profile template builder (words 0-24). |
| `0x08007f20` | `FUN_08007f20` | Game boot/load + first-boot initialisation; sole sector-API caller in corpus. |
| `0x0802366c` | memcpy | Byte copy inside block read/write. |
| `0x0802368c` | ReadBytes | EEPROM byte-range read with per-block verify + 3 retries. |
| `0x08023720` | WriteBytes | EEPROM byte-range read-modify-write with verify + 3 retries. |
| `0x080237e0` | Format | Writes `0x28` at 0, zeroes remaining 511 bytes. |
| `0x08023830` | Checksum | 16-bit sum over logical bytes 3..end. |
| `0x08023928` | WriteSector | Sector flush + global checksum rewrite; `0x400` = next-sector sentinel. |
| `0x080239c0` | ReadSector | Sector load; `0x400` = next-sector sentinel. |
| `0x08023a24` | InitSectors(100) | Boot validation of magic + checksum; reformats on failure. |
| `0x08027804` | config helper | Called with 4 during init; unresolved register detail. |
| `0x0802786c` | config helper | Called with 2 during init; unresolved register detail. |
| `0x080278a4` | DMA/IRQ setup | Around EEPROM write polling; no save data. |
| `0x0802792c` | DMA/IRQ teardown | Matching teardown; no save data. |
| `0x08027970` | DMA3 engine | src/dst/count programming, busy-wait on enable bit. |
| `0x080279f0` | EEPROM read block | Serial command + 64-bit unpack (descending u16s). |
| `0x08027aa0` | EEPROM write block | Serial bitstream + completion polling on `0x0D000000`. |
| `0x08027b7c` | EEPROM verify | Re-read + 4×u16 compare; `0x8000` on mismatch. |
| `0x0802dfe4` | software divide | Not save logic (called for a quotient in `FUN_08023a24`'s return). |

## Appendix B. Reproduction

- Checksum/magic/sector verification was executed with a Python script (`/tmp/verify.py` during the session) implementing: reverse each 8-byte block → check byte 0, compare `(b[1]<<8)|b[2]` against `sum(b[3:512]) & 0xFFFF`, and dump sectors as 25 u32 LE words at bases `3 + 100*n`. Both files match (Section 4.3).
- Caller mapping: `grep` for `func_0x08023928`, `func_0x080239c0`, `func_0x08023a24`, `FUN_08007e48` in `ghidra/decompiled.c`, cross-checked against `ghidra/callgraph.json` (which omits the `func_` alias edges — the discrepancy is documented in Section 3.1, and the JSON's `caller_chains.how_mapped` fields record the method per chain).
