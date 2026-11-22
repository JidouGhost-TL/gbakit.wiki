> **[← Back to All-Star Baseball 2004](All-Star-Baseball-2004-ASNB)** · **[Save Data Index](Save-Data)** · Release Key: `ASNB-r0-a4a8ab7e5d7f0bd9` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/all-star-baseball-2004-asnb/all-star-baseball-2004-asnb.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/all-star-baseball-2004-asnb/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Report — All-Star Baseball 2004 (USA) (Beta 1)

- **Release Key:** `ASNB-r0-a4a8ab7e5d7f0bd9`
- **Game Code / Header Family:** `ASNB` / `ASN`
- **ROM SHA-256:** `a4a8ab7e5d7f0bd9fe7a0fb41991facb6df3847b6af87d52ed005507f2184c01`
- **Engine / SDK Community:** `comm-009`
- **Corpus:** `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav`, `saves/cap-02-retained-3.sav` (32,768 B each), `ghidra/decompiled.c` (562 functions), `ghidra/callgraph.json` (562 nodes), `ghidra/save_related_functions.c` (3 functions / 2 seeds)
- **Method:** clean-room only — workspace `.sav` bytes, trace-guided Ghidra C, callgraph, and standard GBA hardware map (SRAM `0x0E000000`, EEPROM `0x0D000000` via DMA3 `0x040000D4`, EWRAM `0x02000000`, IWRAM `0x03000000`, WAITCNT `0x04000204`). No third-party game-specific sources were used.

## 1. Executive Summary & Overall Confidence

**Overall Confidence: `MEDIUM`**

The on-disk format is proven to a high standard; the code that produces it is not identified in the traced corpus. Those two halves must not be conflated.

### Proven (verified by both `.sav` bytes and internal arithmetic consistency)

- The 32 KiB image is a **single sequential chain of 11 chunks** starting at `0x0000`. Every chunk is a **12-byte header + payload**: 4-byte ASCII magic, `u16_le` at `+4`, `u16_le record_size` at `+6`, `u16_le record_count` at `+8`, `u16_le checksum` at `+10`, then `record_size * record_count` payload bytes. For all 11 chunks the sum `offset + 12 + record_size*record_count` lands **exactly** on the next chunk's magic, and the final chunk (`OPTS`) ends at `0x7EDF`.
- The integrity algorithm is a **plain 8-bit byte sum (`sum8`) modulo 65536**, stored little-endian at header `+10`, covering **payload bytes only**. It verifies **33/33** (11 chunks × 3 files), including the four non-trivial values `WSLU=0x063C`, `LINE=0x0ED7`, `SEAS=0x0BF1`, `OPTS=0x0200`. CRC32, XOR, `sum16_le/be` and header-inclusive variants were computed and ruled out (see §4 for full output).
- There is **no second copy, mirror, backup slot, or generation counter**: each of the 11 magics occurs exactly once per file, and the three files are byte-identical except for one byte at `0x7FFC`.
- The two pre-extracted "MMIO seed" functions in `save_related_functions.c` are **false positives**: `FUN_08050930` / `FUN_08050a78` are signed/unsigned **modulo** compiler-runtime routines, not save I/O (see §3).

### Static-only / hypothesis

- Chunk-name semantics (`BATT`=batting records, `PITC`=pitching, `WBAT`/`WPIT`=weekly variants, `WSLU`, `LINE`=lineup, `SEAS`=season, `SERI`=series, `CARD`, `OPTS`=options, `STAT`) are inferred from the ASCII magics and record geometry only.
- The header `u16` at `+4` is `1` for single-blob chunks (including `STAT`) and `0` for the four 16-byte record arrays. Its meaning (version / flags / is-array) is unresolved.
- `SEAS` payload is **byte-for-byte identical to the first 2,748 bytes of `LINE`**, and `WSLU` payload to the first 500 bytes of `LINE`. Aliased RAM sources vs. a shared ROM default template cannot be distinguished from these samples.

### Unknown / open

- The true serializer, deserializer, and SRAM byte-copy driver were **not found** among the 562 trace-guided functions. `decompiled.c` contains zero literals for `0x0E000000`, `0x040000D4`, `0x04000204`, any chunk magic, or any chunk payload size; literal pools surface as unresolved `_DAT_080xxxxx` placeholders and most calls are unrecovered indirect jumps absent from `callgraph.json`. Consequently **no RAM mirror address can be honestly assigned** to any field.
- The single varying byte at `0x7FFC` (in the unused `0xFF` tail) is provably **not** a deterministic checksum of the rest of the file. This conflicts with a naive reading of the PACKET mutation probe; see §2 and §6.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM 256K (256 Kbit = 32,768 B) | PACKET §1 `SRAM 256K`; all files exactly 32,768 B |
| File size | 32,768 B (`0x8000`) | `len()` on all 3 `.sav` files |
| SDK save tags in ROM | none detected | PACKET §1 |
| Dominant fill byte | `0x00` (chunk area) | Payloads are zero-initialised; count of `0x00` dominates |
| Unused-tail fill | `0xFF` from `0x7EDF` to `0x7FFF` | 288 × `0xFF` + 1 varying byte (see below) |
| Used range | `0x0000–0x7EDE` (32,479 B: 132 B headers + 32,347 B payloads) | Chunk-chain walk, §4 |
| Slots / copies | **1** (single chain, no backup) | Each magic occurs exactly once per file |
| Generation / sequence counter | **none found** | No monotonically changing field; only `0x7FFC` varies, non-monotonically (`0x08 → 0x80 → 0xB0`) |
| Selection rule (hypothesised) | Walk chain from `0x0000`; per chunk verify magic + `sum8`; reject/blank on mismatch | Format arithmetic + PACKET probe `integrity_check_confirmed: true` |

### Geometry

The chain occupies almost the entire SRAM: 32,479 of 32,768 bytes. There is no room for a second full copy, and none is present — a search for each magic (`STAT BATT PITC WBAT WPIT WSLU LINE SEAS SERI CARD OPTS`) returns exactly one offset per file. Redundancy, if any, would have to be per-chunk, and no chunk is duplicated either. Integrity therefore rests entirely on the per-chunk `sum8` (and magic) checks; a single corrupted payload byte invalidates at least its chunk.

### The `0x7FFC` byte — a discrepancy that must be stated plainly

PACKET reports a mutation probe at `0x7FFC` with `integrity_check_confirmed: true` and `reverted_to_blank_on_mutation: true`. Our three retained captures contradict the simplest interpretation of that claim:

- The files differ **only** at `0x7FFC`: `0x08` (`cap-00`), `0x80` (`cap-01`), `0xB0` (`cap-02`). Every chunk byte, header, and checksum is identical.
- `0x7FFC` lies **289 bytes past the end of the chunk chain** (`0x7EDF`), inside a sea of `0xFF`. No chunk covers it.
- A deterministic checksum of the remaining bytes would be constant because the remaining bytes are constant. It is not: `sum(rest) & 0xFF = 0x68` and `xor(rest) = 0x3E` in all three files, while the byte itself takes three different values.

Conclusion: `0x7FFC` is either uninitialised SRAM garbage sampled at capture time, a tick/random-derived value, or evidence of a whole-image integrity mechanism more subtle than a file checksum (e.g. the game rewrites SRAM on load for unrelated reasons, making the probe's "save rewritten" observation ambiguous). §6 includes a decisive fuzz target for this byte. It is classified `UNKNOWN`, not as a checksum.

### Sample hashes (for reproducibility)

| File | SHA-256 (full) | Non-zero bytes | `0x7FFC` |
|---|---|---|---|
| `cap-00-future-0.sav` | `9dcc9221a95f38dbdb8994204939fd890908e04bde23b91acb65f8a2f6ca6a53` | 5,201 | `0x08` |
| `cap-01-future-1.sav` | `a79552b307acf8f5586aff32b8044f79cab8f8d3978c1308ac43978060b060af` | 5,201 | `0x80` |
| `cap-02-retained-3.sav` | `ed01771d362f9de76c0d6c00a424afb47ea1d45cef07ceea6fb3471ee6894c07` | 5,201 | `0xB0` |

Diffs are exactly one byte each (`cap-00→cap-01`: `0x7FFC 08→80`; `cap-01→cap-02`: `80→B0`), matching `saves/hexdump_and_diffs.txt`.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 What the hardware driver must look like (GBA ground truth)

On GBA, SRAM at `0x0E000000` is an 8-bit-wide bus: saves are written with byte loads/stores (or a BIOS/DMA copy configured for byte transfers), typically after setting WAITCNT SRAM wait states (`0x04000204`). Flash (64K/128K `0x5555/0x2AAA` command sequences) and EEPROM (serial bitstream via DMA3 at `0x040000D4`) leave very different code fingerprints. **None** of those fingerprints — no `0x0E000000`, `0x0D000000`, `0x040000D4`, `0x04000204`, `0x5555`/`0x2AAA` command pattern, or `EEPROM`/`FLASH`/`DMA` string — appears in `decompiled.c` (verified by case-insensitive search: 0 hits for each; the 59 `SRAM` hits are Ghidra dummy names like `psRam08012688`, i.e. unresolved pointers, not hardware references). Combined with PACKET's `SRAM 256K` media observation, the driver is an SRAM byte-copy whose base pointer is held in a literal pool that Ghidra did not resolve.

### 3.2 The seeded functions are compiler runtime, not save I/O (verified)

`ghidra/save_related_functions.c` seeds `FUN_08050930` and `FUN_08050a78` as "MMIO seeds". Reading the bodies disproves that:

| Function | Actual identity | Proof |
|---|---|---|
| `FUN_0805092c` (`0x0805092c`) | Divide-by-zero trap stub (empty `return`) | Called only when divisor == 0 by the three routines below |
| `FUN_08050930` (`0x08050930`) | Signed modulo (`__modsi3`-style) | Sign-corrects operands, shift/subtract loop, re-applies sign; callees: only the trap stub; callers in callgraph: **none** |
| `FUN_08050a00` (`0x08050a00`) | Unsigned division (`__udivsi3`-style) | Same loop without sign handling |
| `FUN_08050a78` (`0x08050a78`) | Unsigned modulo (`__umodsi3`-style) | Same loop, remainder return |
| `FUN_08050898` (`0x08050898`) | Signed division (`__divsi3`-style) | Textually called by 28 functions for arithmetic |

They sit in a compiler-runtime cluster (`0x0804FD1C–0x080514CC`) alongside `FUN_0804fd1c` (SWI `0x0B` wrapper), `FUN_0804ff08` (`memcpy`), `FUN_0804ff6c` (`memset`), string routines (`FUN_0805011c/080501bc/08050030/0804ffdc`) and software-float routines (`FUN_08050b38/08050bf4/08050e5c/08051390`). Any caller-chain claim that routes saving through `0x08050930/0x08050a78` would be wrong; they are documented here precisely so downstream work does not repeat the seed error. Their textual callers (18 for `0x08050930`, 5 for `0x08050a78`) are ordinary arithmetic sites (e.g. `func_0x08050930(iVar6,5)` for row/column math in `FUN_0801a518`).

### 3.3 Generic copy/fill primitives (plausible building blocks, unproven as save drivers)

| Function | Role | Callers traced | Save relevance |
|---|---|---|---|
| `FUN_0804ff08` (`0x0804ff08`) | `memcpy(dst, src, n)` — word loop + byte tail | Textual: `FUN_0801a518`, `FUN_0803840c`, `FUN_0803c6bc`, `FUN_0804b9c4`; callgraph: none (indirect-call blindness) | `CONFIRMED_STATIC` as memcpy. No call site passes a proven SRAM pointer or a chunk-sized length (12,400 / 8,256 / 2,748 / 800 never appear as immediates). Classified `UNKNOWN` as save driver. |
| `FUN_0804ff6c` (`0x0804ff6c`) | `memset(dst, byte, n)` | Textual: `FUN_0801597c`, `FUN_080175f4`, `FUN_08023740`, `FUN_08025804`, `FUN_08028974`, `FUN_0802d7c8`, `FUN_080329f0` | Same caveat. Plausible for zeroing chunk payloads in RAM (most payloads are all-zero in these samples). |
| `FUN_0804fd1c` (`0x0804fd1c`) | SWI `0x0B` (CpuSet-style BIOS copy/fill) | Textual: `FUN_08000e24`, `FUN_08000f50`, `FUN_080112cc`, `FUN_08019034`, `FUN_08040db0`, `FUN_08043f10`, `FUN_080488d4`, `FUN_0804b440`, `FUN_0804c1a4` | Observed use is VRAM-oriented (e.g. `FUN_08043f10` masks dest with `0x5000000`). No proven SRAM use. |

**How callers were mapped:** two independent routes per function — (a) `callgraph.json` caller/callee edges, and (b) textual search for `func_0x<addr>` / `FUN_<addr>` in `decompiled.c`, because the callgraph omits every `func_0x…` indirect call (hence `memcpy` shows zero callgraph callers despite four textual ones). Each candidate body was then read in full before classification. This dual-route method is also why the report trusts the "no serializer found" result: both routes were exhausted (heuristic scans for byte-sum loops, `+0xA`/`+0xC` header stores, chunk-size immediates, `0x8000` image-size constants, and 12/16-byte descriptor strides all came back negative or attributable to text/graphics/sound resource managers such as `FUN_0804ce18/FUN_0804d354/FUN_0804b9c4`).

### 3.4 Caller chains that were traced and excluded

- **Boot / main loop:** `FUN_08036ec0` (callgraph root, 13 callees) calls `FUN_08000e24` (early init: SWI copy, subsystem inits) and loops through `FUN_080112cc`, `FUN_08000f50`, `FUN_0802951c` (×0x16), `FUN_0800d698(1)`, `FUN_0800d698(2)`. Bodies read: this is the game-state dispatch and text/score rendering path (`FUN_0800d698 → FUN_0800d43c → FUN_0800d198/FUN_0800cff8` draws glyphs). A boot-time save load plausibly hangs off `FUN_08000e24`, but no chunk, magic, or checksum logic exists in its traced body. **How each caller mutates the in-RAM save struct: unobservable** — no traced caller writes a proven save-struct field, because the struct's RAM address is unresolved.
- **Text rendering:** `FUN_0802951c → FUN_0800d698 → FUN_0800d43c → FUN_0800cff8/0800d198`. Excluded: glyph rasterisation, no persistence.
- **Representative `memcpy` caller:** `FUN_0801a518` copies 0x19-byte string templates to the stack and writes tiles. Excluded; the other three `memcpy` callers are a debug-string ring (`FUN_0803840c`), a sound/input sequencer (`FUN_0803c6bc`), and a texture/resource loader (`FUN_0804b9c4`, whose `recsize*count` + `+0xC` descriptor arithmetic is a useful reminder that this engine reuses 12-byte descriptor idioms outside saves).

### 3.5 Reconstructed writer/reader (hypothesis, constrained by §4 proof)

The `.sav` bytes alone force this shape, whoever implements it:

1. **Writer:** iterate a fixed 11-entry descriptor table (magic, `+4` field, record size, count, RAM source pointer). For each entry: emit 12-byte header, copy `record_size*count` bytes from RAM to SRAM `0x0E000000 + running_offset`, compute `sum8` over the payload, store it at header `+10`. Advance `running_offset` by `12 + record_size*count`.
2. **Reader:** walk the same chain from offset 0; for each chunk verify the magic and recompute `sum8`; copy payload to the chunk's RAM destination. On mismatch, reject (PACKET probe: blank/rewrite behaviour).
3. **In-RAM mutation before flush:** gameplay code mutates the RAM buffers (records in `BATT/PITC`, blobs for `LINE/SEAS/OPTS`, …); the writer itself only serialises and checksums. No traced function can be named as a mutator — this is an explicit gap, not a filled one.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Chunk header layout (verified)

| Header offset | Size | Type | Meaning | Confidence |
|---|---|---|---|---|
| `+0` | 4 | ASCII | Magic (`STAT`, `BATT`, …) | `CONFIRMED_VERIFIED` |
| `+4` | 2 | `u16_le` | Unresolved: `1` for blob chunks (incl. `STAT`), `0` for 16 B record arrays | `HYPOTHESIS` |
| `+6` | 2 | `u16_le` | Record size (payload = this × count) | `CONFIRMED_VERIFIED` |
| `+8` | 2 | `u16_le` | Record count | `CONFIRMED_VERIFIED` |
| `+10` | 2 | `u16_le` | `sum8` checksum of payload | `CONFIRMED_VERIFIED` |
| `+12` | `record_size×count` | bytes | Payload | — |

### 4.2 Exact checksum formula

```
stored_u16le(chunk_header + 10) = ( Σ payload[i]  for i in [0, record_size*record_count) ) mod 65536
```

- Algorithm class: `sum8` (additive, 8-bit elements, 16-bit accumulator, little-endian store). Seed `0`. No final XOR, complement, or byte reflection.
- Covered range: **payload only** — header bytes (including the magic) and all other chunks are excluded. Including the header breaks every non-zero chunk.
- Ruled out by direct computation on every chunk: CRC32 (low/high half), CRC-16-style bytewise accumulation via `crc_hqx`, XOR-8, XOR-16, `sum16_le`, `sum16_be`. Only `sum8` matches the non-zero chunks; the seven all-zero payloads match trivially under any zero-preserving sum and were not used as discriminators.

### 4.3 Python verification (executed in this workspace)

Verification script (run against the real binaries; identical logic is embedded in the generation of `save-format.json`):

```python
import pathlib, struct
for f in sorted(pathlib.Path("saves").glob("*.sav")):
    d = f.read_bytes(); off = 0
    while True:
        magic = d[off:off+4]
        v, rec, cnt, chk = struct.unpack_from("<HHHH", d, off+4)
        payload = d[off+12 : off+12 + rec*cnt]
        comp = sum(payload) & 0xFFFF
        print(f.name, magic.decode(), f"@0x{off:04x}",
              f"stored=0x{chk:04x} computed=0x{comp:04x} match={comp==chk}")
        off += 12 + rec*cnt
        if magic == b"OPTS": break
```

Observed output (all three files; `cap-00` shown, `cap-01`/`cap-02` identical except the tail byte):

```
cap-00-future-0.sav STAT @0x0000 stored=0x0000 computed=0x0000 match=True
cap-00-future-0.sav BATT @0x0010 stored=0x0000 computed=0x0000 match=True
cap-00-future-0.sav PITC @0x308c stored=0x0000 computed=0x0000 match=True
cap-00-future-0.sav WBAT @0x4998 stored=0x0000 computed=0x0000 match=True
cap-00-future-0.sav WPIT @0x4cc4 stored=0x0000 computed=0x0000 match=True
cap-00-future-0.sav WSLU @0x4ff0 stored=0x063c computed=0x063c match=True
cap-00-future-0.sav LINE @0x51f0 stored=0x0ed7 computed=0x0ed7 match=True
cap-00-future-0.sav SEAS @0x723c stored=0x0bf1 computed=0x0bf1 match=True
cap-00-future-0.sav SERI @0x7d04 stored=0x0000 computed=0x0000 match=True
cap-00-future-0.sav CARD @0x7da8 stored=0x0000 computed=0x0000 match=True
cap-00-future-0.sav OPTS @0x7ec3 stored=0x0200 computed=0x0200 match=True
```

**Result: 33/33 matches** (11 chunks × 3 files). Discriminating (non-zero) checksums: `WSLU 0x063C`, `LINE 0x0ED7`, `SEAS 0x0BF1`, `OPTS 0x0200` (= 1+1+255+255). There is no single whole-file checksum; integrity is per-chunk. The PACKET candidate span `[0x7FFC]` is not a checksum (§2).

### 4.4 Magic signatures

All 11 magics are verified in `.sav` (exactly one occurrence each, at the chained offsets in §5) and **none** is verified in code: the ASCII strings never appear in `decompiled.c`, consistent with a ROM descriptor table referenced through unresolved `_DAT_` pointers. `verified_in_code` is therefore `false` in `save-format.json` — an honest negative, not an omission.

## 5. Complete Field Map Table

RAM Mirror Addr is `null`/unresolved for every row: no traced function exposes a chunk's EWRAM/IWRAM source pointer (see §3). Writers/Readers name proven functions only; the hypothesised serializer/reader of §3.5 is written as *serializer (unidentified)* rather than inventing an address. Observed Values are identical in all three files unless stated otherwise.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` | 4 | ASCII | null | serializer (unidentified) | reader (unidentified) | `STAT` | CONFIRMED_VERIFIED | Chain start; next chunk at `+12+4` |
| `0x0004` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `1` | HYPOTHESIS | Header `+4`; blob-vs-array discriminator candidate |
| `0x0006` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `4` (record size) | CONFIRMED_VERIFIED | `size*count` chaining arithmetic |
| `0x0008` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `1` (count) | CONFIRMED_VERIFIED | Same chaining arithmetic |
| `0x000A` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0x0000` | CONFIRMED_VERIFIED | `sum8` of payload at `0x000C` |
| `0x000C` | 4 | bytes | null | serializer (unidentified) | reader (unidentified) | all `0x00` | HYPOTHESIS | STAT blob payload; semantics unknown |
| `0x0010` | 4 | ASCII | null | serializer (unidentified) | reader (unidentified) | `BATT` | CONFIRMED_VERIFIED | Magic at chained offset |
| `0x0014` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0` | HYPOTHESIS | Header `+4`; array-chunk value |
| `0x0016` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `16` (record size) | CONFIRMED_VERIFIED | 16 B/record batting array geometry |
| `0x0018` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `775` (count) | CONFIRMED_VERIFIED | 775×16=12,400 B payload |
| `0x001A` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0x0000` | CONFIRMED_VERIFIED | `sum8` (payload all-zero) |
| `0x001C` | 12400 | bytes (775×16 B records) | null | serializer (unidentified) | reader (unidentified) | all `0x00` (fresh/no stats) | HYPOTHESIS | Batting-record array by magic+geometry; per-record fields unmapped (need a progressed save) |
| `0x308C` | 4 | ASCII | null | serializer (unidentified) | reader (unidentified) | `PITC` | CONFIRMED_VERIFIED | Magic at chained offset |
| `0x3090` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0` | HYPOTHESIS | Header `+4` |
| `0x3092` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `16` | CONFIRMED_VERIFIED | Record size |
| `0x3094` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `400` | CONFIRMED_VERIFIED | 400×16=6,400 B |
| `0x3096` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0x0000` | CONFIRMED_VERIFIED | `sum8` (payload all-zero) |
| `0x3098` | 6400 | bytes (400×16 B records) | null | serializer (unidentified) | reader (unidentified) | all `0x00` | HYPOTHESIS | Pitching-record array by magic+geometry |
| `0x4998` | 4 | ASCII | null | serializer (unidentified) | reader (unidentified) | `WBAT` | CONFIRMED_VERIFIED | Magic at chained offset |
| `0x499C` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0` | HYPOTHESIS | Header `+4` |
| `0x499E` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `16` | CONFIRMED_VERIFIED | Record size |
| `0x49A0` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `50` | CONFIRMED_VERIFIED | 50×16=800 B |
| `0x49A2` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0x0000` | CONFIRMED_VERIFIED | `sum8` (payload all-zero) |
| `0x49A4` | 800 | bytes (50×16 B records) | null | serializer (unidentified) | reader (unidentified) | all `0x00` | HYPOTHESIS | Weekly-batting array by magic |
| `0x4CC4` | 4 | ASCII | null | serializer (unidentified) | reader (unidentified) | `WPIT` | CONFIRMED_VERIFIED | Magic at chained offset |
| `0x4CC8` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0` | HYPOTHESIS | Header `+4` |
| `0x4CCA` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `16` | CONFIRMED_VERIFIED | Record size |
| `0x4CCC` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `50` | CONFIRMED_VERIFIED | 50×16=800 B |
| `0x4CCE` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0x0000` | CONFIRMED_VERIFIED | `sum8` (payload all-zero) |
| `0x4CD0` | 800 | bytes (50×16 B records) | null | serializer (unidentified) | reader (unidentified) | all `0x00` | HYPOTHESIS | Weekly-pitching array by magic |
| `0x4FF0` | 4 | ASCII | null | serializer (unidentified) | reader (unidentified) | `WSLU` | CONFIRMED_VERIFIED | Magic at chained offset |
| `0x4FF4` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `1` | HYPOTHESIS | Header `+4`; blob value |
| `0x4FF6` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `500` | CONFIRMED_VERIFIED | Blob size, count=1 |
| `0x4FF8` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `1` | CONFIRMED_VERIFIED | Count |
| `0x4FFA` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0x063C` | CONFIRMED_VERIFIED | `sum8`, non-trivial discriminator |
| `0x4FFC` | 500 | bytes | null | serializer (unidentified) | reader (unidentified) | zero except shared-prefix debug string (below); equals `LINE[0:500]` | HYPOTHESIS | Aliased/shared prefix; see aliasing note |
| `0x51F0` | 4 | ASCII | null | serializer (unidentified) | reader (unidentified) | `LINE` | CONFIRMED_VERIFIED | Magic at chained offset |
| `0x51F4` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `1` | HYPOTHESIS | Header `+4` |
| `0x51F6` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `8256` (`0x2040`) | CONFIRMED_VERIFIED | Blob size, count=1 |
| `0x51F8` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `1` | CONFIRMED_VERIFIED | Count |
| `0x51FA` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0x0ED7` | CONFIRMED_VERIFIED | `sum8`, non-trivial discriminator |
| `0x51FC` | 8256 | bytes | null | serializer (unidentified) | reader (unidentified) | 4,215 non-zero B; shared prefix + small-int array + stale-looking engine data | HYPOTHESIS | Largest blob; internal fields unmapped |
| `0x5100` (also `0x5300` in LINE, `0x734B` in SEAS) | 18 | ASCII (+ `0x0E` prefix byte at `-1`) | null | serializer (unidentified) | reader (unidentified) | `Debug Message LOST` | HYPOTHESIS | At payload `+0x104` (prefix byte at `+0x103`) in WSLU/LINE/SEAS |
| `0x5658` | ~5500 | bytes | null | serializer (unidentified) | reader (unidentified) | Structured small ints (dominant `0x00/0x03/0x01`) inside LINE (payload `+0x45C` onward; also in SEAS prefix) | HYPOTHESIS | Non-zero structured region; record stride unproven |
| `0x723C` | 4 | ASCII | null | serializer (unidentified) | reader (unidentified) | `SEAS` | CONFIRMED_VERIFIED | Magic at chained offset |
| `0x7240` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `1` | HYPOTHESIS | Header `+4` |
| `0x7242` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `2748` (`0x0ABC`) | CONFIRMED_VERIFIED | Blob size, count=1 |
| `0x7244` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `1` | CONFIRMED_VERIFIED | Count |
| `0x7246` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0x0BF1` | CONFIRMED_VERIFIED | `sum8`, non-trivial discriminator |
| `0x7248` | 2748 | bytes | null | serializer (unidentified) | reader (unidentified) | Byte-identical to `LINE[0:2748]` | HYPOTHESIS | Aliasing/shared-template evidence |
| `0x7D04` | 4 | ASCII | null | serializer (unidentified) | reader (unidentified) | `SERI` | CONFIRMED_VERIFIED | Magic at chained offset |
| `0x7D08` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `1` | HYPOTHESIS | Header `+4` |
| `0x7D0A` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `152` (`0x98`) | CONFIRMED_VERIFIED | Blob size, count=1 |
| `0x7D0C` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `1` | CONFIRMED_VERIFIED | Count |
| `0x7D0E` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0x0000` | CONFIRMED_VERIFIED | `sum8` (payload all-zero) |
| `0x7D10` | 152 | bytes | null | serializer (unidentified) | reader (unidentified) | all `0x00` | HYPOTHESIS | Series blob by magic |
| `0x7DA8` | 4 | ASCII | null | serializer (unidentified) | reader (unidentified) | `CARD` | CONFIRMED_VERIFIED | Magic at chained offset (note: chain lands here unaligned, `0x7DA8+283=0x7EC3`) |
| `0x7DAC` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `1` | HYPOTHESIS | Header `+4` |
| `0x7DAE` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `271` (`0x010F`) | CONFIRMED_VERIFIED | Blob size, count=1 (odd size proves byte-granular copy) |
| `0x7DB0` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `1` | CONFIRMED_VERIFIED | Count |
| `0x7DB2` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0x0000` | CONFIRMED_VERIFIED | `sum8` (payload all-zero) |
| `0x7DB4` | 271 | bytes | null | serializer (unidentified) | reader (unidentified) | all `0x00` | HYPOTHESIS | Card blob by magic |
| `0x7EC3` | 4 | ASCII | null | serializer (unidentified) | reader (unidentified) | `OPTS` | CONFIRMED_VERIFIED | Final chunk magic |
| `0x7EC7` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `1` | HYPOTHESIS | Header `+4` |
| `0x7EC9` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `16` | CONFIRMED_VERIFIED | Blob size, count=1 |
| `0x7ECB` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `1` | CONFIRMED_VERIFIED | Count |
| `0x7ECD` | 2 | u16_le | null | serializer (unidentified) | reader (unidentified) | `0x0200` | CONFIRMED_VERIFIED | `sum8` = 1+1+255+255 |
| `0x7ECF` | 16 | bytes / u8 fields | null | serializer (unidentified) | reader (unidentified) | `01 01 00 00 FF 00 FF 00 00 00 00 00 00 00 00 00` | HYPOTHESIS | Options blob: `u8[0]=1, u8[1]=1, u8[4]=0xFF, u8[6]=0xFF` candidate toggles |
| `0x7EDF` | 289 | bytes | null | (none — outside chain) | (none) | `0xFF` ×288 + varying byte at `0x7FFC` | CONFIRMED_VERIFIED | Unused SRAM tail |
| `0x7FFC` | 1 | u8 | null | unknown | unknown | `0x08` / `0x80` / `0xB0` across captures | UNKNOWN | Not a deterministic checksum (proof in §2); see fuzz plan |

**Aliasing note (verified bytes, unexplained mechanism):** `WSLU` payload ≡ `LINE[0:500]` and `SEAS` payload ≡ `LINE[0:2748]`, byte-for-byte, in all three files. Either the descriptor table points two/three chunks at overlapping RAM, or the buffers share a ROM-initialised template. The `LINE` payload beyond `+0x45C` additionally contains stale-looking engine data (charset `0123456789ABCDEFL` at file `0x6364`, strings `Illegal`/`Miscellaneous`/`Stream`/`IDCT`/`UpSample`/`Blit`, scale tables) that reads as leftover workspace inside a large save struct rather than deliberate gameplay fields; it is mapped as `HYPOTHESIS`/`UNKNOWN` accordingly and should not be fuzzed as if it were a clean field.

## 6. Save Fuzzing & Counterfactual Verification Plan

General repair rule: after mutating any payload byte(s) in chunk *C*, recompute `sum(payload_C) & 0xFFFF` and store it little-endian at `header_C + 10` — unless the experiment deliberately tests checksum enforcement, in which case leave the stale checksum in place. Work on copies of `cap-02-retained-3.sav`; reload each mutant cold and record (a) blank-vs-loaded boot, (b) any save rewrite after boot, (c) the affected screen (options / lineup / season / stats), and (d) a RAM dump if a paired save-state is available. No paired `.ss` states exist in this workspace (`states/` is empty), so predictions are stated as boot/UI observables.

| # | Offset (hex) | Size | Mutation | Checksum repair | Predicted observable |
|---|---|---|---|---|---|
| 1 | `0x5658` (LINE payload `+0x45C`) | 1 | Flip one byte of the LINE small-int array; leave checksum at `0x51FA` stale | No (deliberate) | If `sum8` is enforced: save rejected → blank/default boot, save rewritten. Primary test of integrity enforcement (PACKET probe predicts rejection). |
| 2 | `0x5658` | 1 | Same flip, then repair | Yes: store new `sum8` at `0x51FA` | Save loads; if the byte is a live lineup/season field, a rating/order change appears; if nothing changes, the region is inert/template data. Distinguishes field vs. filler. |
| 3 | `0x51FA` | 2 | Increment stored LINE checksum by 1, payload untouched | No | Checksum mismatch with pristine payload → predicted rejection/blanking. Separates checksum validation from magic validation. |
| 4 | `0x51F0` | 4 | Overwrite `LINE` magic with `XXXX` | No | Chain walk fails at chunk 5; predicted whole-save rejection (or truncation: earlier chunks load, SEAS/SERI/CARD/OPTS unreachable). Observed mode tells reader's failure granularity. |
| 5 | `0x51F6` | 2 | Change LINE record_size `0x2040 → 0x2041` (count stays 1), repair checksum over the shifted 8,257-byte payload | Yes (over new range) | Next-chunk magic (`SEAS`) no longer at expected offset → predicted desync/rejection if reader trusts header sizes; clean load would imply a fixed-size table reader instead. |
| 6 | `0x001C` (BATT record 0) | 16 | Write a distinctive pattern (e.g. `01 02 … 10`) into the first all-zero BATT record; repair BATT checksum at `0x001A` (new sum = `0x88`) | Yes | If BATT records are live batting stats, first player's line changes (or a crash/garbage name reveals record layout); no change implies records are indexed elsewhere or dormant in this beta. |
| 7 | `0x7ECF` (OPTS payload byte 0) | 1 | `0x01 → 0x00`; repair OPTS checksum at `0x7ECD` (`0x0200 → 0x01FF`) | Yes | Save accepted with one option toggled; diff the options screen before/after to name the toggle. Repeat for bytes `+1 (0x7ED0)`, `+4 (0x7ED3)`, `+6 (0x7ED5)` to map all four non-zero OPTS bytes. |
| 8 | `0x76A4` (SEAS-only payload byte) | 1 | Flip a byte present in SEAS but beyond WSLU range; repair **only** SEAS checksum at `0x7246`; leave identical LINE prefix untouched | Yes (SEAS only) | Tests LINE/SEAS aliasing: if both chunks feed one RAM buffer, last-loaded chunk wins and lineup/season views agree; if separate, only season state moves. |
| 9 | `0x7FFC` | 1 | Set tail byte to `0x00`, then separately to `0x55` (outside chunk chain) | No (no checksum covers it) | **Our prediction: no effect** — byte is outside all chunks and varies spontaneously across captures. If the game instead blanks/rewrites the save, PACKET's global-integrity reading is vindicated and the chunk-only model must be revised. Decisive for the §2 discrepancy. |
| 10 | `0x000A` (STAT checksum) + `0x000C` | 2+1 | Flip STAT payload byte and repair STAT checksum | Yes | Control for chunk independence: STAT is first and tiny; acceptance/rejection pattern calibrates whether validation is per-chunk or whole-save before interpreting tests 1–9. |

**Negative controls:** (a) an unmodified copy must load identically (visual delta on load, per PACKET); (b) a fully zeroed 32 KiB image and a fully `0xFF` image establish the blank-save baseline; (c) mutating a payload byte in an all-zero chunk **with** repair (test 6 pattern on `SERI` at `0x7D10`) should load cleanly — if it does not, the reader validates more than magic+`sum8` (e.g. plausible-value ranges), which would reopen §4.

**RAM-side confirmation (when save-states exist):** after loading mutants 2, 6, and 7, dump EWRAM and diff against the unmodified load; the changed RAM range is the chunk's true mirror address — the single experiment that closes the largest open question in §5. Until then, every RAM Mirror entry remains honestly `null`.
