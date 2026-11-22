> **[← Back to Robots](Robots)** · **[Save Data Index](Save-Data)** · Release Key: `BRTP-r0-4ecd011cf0d9174c` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/robots/robots.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/robots/save-format.json) (`gbakit-save-research/1`).

# Robots (Europe) (En,Fr,De,Es,It) — Clean-Room GBA Save Format Report

- **Release Key:** `BRTP-r0-4ecd011cf0d9174c`
- **Game Code / Header Family:** `BRTP` / `BRT`
- **ROM SHA-256:** `4ecd011cf0d9174cdeb4bf751848011103170f1c30ae93d4b4c7fd53a294f605`
- **Engine / SDK Community:** `comm-006`
- **Corpus:** `saves/cap-00-future-0.sav`, `saves/cap-01-retained-3.sav` (512 B each), `ghidra/decompiled.c` (294 functions), `ghidra/callgraph.json`, `ghidra/save_related_functions.c` (5 functions)
- **Method:** Clean-room only — workspace `.sav` bytes, trace-guided Ghidra C, callgraph, and standard GBA hardware map (EEPROM at `0x0D000000` via DMA3 `0x040000D4`, EWRAM `0x02000000`, IWRAM `0x03000000`, WAITCNT `0x04000204`). No third-party game data was used.

---

## 1. Executive Summary & Overall Confidence

**Overall Confidence: `MEDIUM`**

### Proven (code + `.sav` bytes agree)

- The save medium is **EEPROM, 512 bytes total** (marketed as "EEPROM 4K" = 4 Kbit), organised as **64 blocks of 8 bytes**. The low-level driver (`FUN_0804246c` read / `FUN_08042530` write) transfers exactly 4× `u16` (64 bit) per block over DMA3 to `0x0D000000`, matching the 512 B `.sav` files byte-for-byte in size.
- The `.sav` file stores every 8-byte EEPROM block **byte-reversed** relative to the in-RAM image. Reversing each block turns the raw `.sav` header `2100TBOR` into the RAM magic **`ROBT0012`** and simultaneously makes the header checksum validate (see §4). This transform is independently motivated by the driver code, which assembles/disassembles each 64-bit block MSB-first into descending `u16` slots (`FUN_0804246c`, `FUN_08042530`).
- Layout: one **32-byte global header** (EEPROM blocks 0–3, `.sav` `0x00–0x1F`) followed by **three independent 160-byte save slots** (blocks 4–23, 24–43, 44–63; `.sav` `0x20–0xBF`, `0xC0–0x15F`, `0x160–0x1FF`). Block arithmetic is explicit in code: slot load is `FUN_0802fa34(slot*0x14 + 4, 0x14, buf)` (`FUN_0802f91c`), i.e. start block `4 + 20·slot`, count `20` blocks = `0xA0` bytes.
- Header integrity is a **16-bit additive checksum**: the sum (mod 2¹⁶) of all sixteen `u16_le` words of the RAM header must be `0`; the last word (RAM offset `0x1E`) is stored as the two's-complement negation of the sum of the first fifteen. **Verified on both samples** (§4): stored `0xF8EE` / `0xF86E`, computed identical, sum `0x0000`.
- Header validation (`FUN_0802f56c`) additionally requires the 8-byte magic match. On failure at boot, `FUN_0802f5c8` recreates a blank header from a ROM template (`FUN_0802f9f4`) and blanks the first 24 bytes of each slot — exactly the state both samples are in (24 zero bytes + `0xFF` tail per slot).
- The only header byte observed to change between the two captures is RAM offset `0x08` (`.sav` offset `0x0F`): `0x00 → 0x80`, with the checksum compensating by `−0x80`. This is the language/flags byte: low 7 bits are consumed as a language index (`FUN_0802f5c8` → `FUN_08039120(byte & 0x7F)`), and `FUN_0802f618` rewrites it as `(old & 0x80) | (lang & 0x7F) | 0x80` before `FUN_0802f968` flushes the header. The observed change sets bit 7 while the language stays `0`.

### Static-only (code proves it, no sample exercises it)

- Per-slot integrity uses the **same additive `u16` checksum over the full 160 bytes** (`FUN_0802f8ec` → `FUN_0802f9d0(buf, 0xA0)`, valid iff sum `== 0`). Both samples contain only empty/invalid slots (sum `0xFFBC ≠ 0`), so no valid slot payload could be field-mapped.
- Slot-list construction (`FUN_0802f898`), header flush-on-change (`FUN_0802f968`), and the language-change entry (`FUN_08020ca0`) are fully traced in code but produce no distinct bytes in this corpus beyond the header byte above.

### Open / unknown

- **No valid (populated) save slot exists in the corpus.** All in-slot gameplay fields (progress, level, timers, inventory, etc.) are therefore `UNKNOWN`. Both captures are post-initialisation blank saves differing only in the header flags byte.
- **The gameplay slot-writer was not present in the trace-guided decompilation.** Writes of a full 20-block slot (`FUN_0802fa90(start, 0x14, buf)`) never occur in the 294 functions; only header writes (4 blocks) and blank-slot prefix writes (3 blocks) do. The slot save path (recompute checksum at slot `+0x9E`, then write 20 blocks) is a symmetric inference, marked `HYPOTHESIS`.
- **Absolute RAM addresses of the save struct are not recoverable from the C dump.** Ghidra emits literal-pool symbols (`_DAT_0802f59c`, …) whose *values* (the `0x02xxxxxx`/`0x03xxxxxx` targets) are not included in `decompiled.c`. Struct-relative offsets (`+0x08`, `+0x20`, `+0x24 + 0x18·i`, `+0x6C`, `+0x7C`) are known; the base is not. All `ram_addr` entries are therefore `null` with the offset documented in the evidence text.
- Caller edges above the save-manager roots are missing: `FUN_0802f5c8` and `FUN_08020ca0` have **no callers** in `callgraph.json`. They are reached through unrecovered jump tables / function-pointer state machines (`UNRECOVERED_JUMPTABLE` tail calls terminate nearly every function in this dump), so the menu/boot trigger context is inferred, not proven.

---

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM (`eeprom512`) | Driver uses `0x0D000000` serial window via DMA3 (`FUN_0804246c`/`FUN_08042530` call `FUN_080423ec(..., 0xd000000, ...)`); PACKET media probe `EEPROM 4K` |
| Total size | 512 bytes (4 Kbit) | Both `.sav` files are 512 B; driver bounds block address against `*(u16*)(desc+4)` and uses `*(u8*)(desc+8)` address bits (`FUN_0804246c:118` region) |
| Block size | 8 bytes (64 bit) | Read/write loops assemble exactly 4× `u16` per call (`FUN_0804246c`, `FUN_08042530`) |
| Block count | 64 | 512 / 8; slot geometry `4 + 3×20 = 64` blocks exactly fills the device |
| Fill / erased byte | `0xFF` | Dominant byte in both samples (410/512 bytes); unwritten slot tails are `0xFF` |
| SDK tags | none | PACKET: `SDK Save Tags in ROM: none detected`; no tag strings in decompiled save path |
| `.sav` ↔ RAM order | byte-reversed per 8-byte block | `.sav` `2100TBOR` → RAM `ROBT0012`; checksum validates only after reversal (§4) |

### Geometry (`.sav` file offsets; RAM offsets are identical except bytes are reversed inside each 8-byte block)

| Region | `.sav` offset | Size | EEPROM blocks | Role |
|---|---|---|---|---|
| Global header | `0x000` | 32 B | 0–3 | Magic, language/flags byte, template constants, header checksum |
| Slot 0 | `0x020` | 160 B (`0xA0`) | 4–23 | Independent game slot |
| Slot 1 | `0x0C0` | 160 B (`0xA0`) | 24–43 | Independent game slot |
| Slot 2 | `0x160` | 160 B (`0xA0`) | 44–63 | Independent game slot |

### Redundancy, counters, selection rule

- **No mirroring / backup copy exists.** There is exactly one header and one copy of each slot. The three slots are three independent saves, not redundant copies of one save: they are loaded and validated individually (`FUN_0802f898` loops `slot = 0..2`).
- **No generation/sequence counter was found.** No field in the header increments across the two captures except the flags byte at RAM `+0x08` (bit 7 set, value change `+0x80` exactly compensated by the checksum). Header words at RAM `+0x0A..+0x1D` are constant (`FF FF 00 00 01 1E 00`, then zeros) and match a fixed ROM template copied by `FUN_0802f9f4` (`FUN_08024610(dst, template, 0x20)`), i.e. constants, not counters.
- **Selection rule (header):** at boot `FUN_0802f5c8` calls `FUN_0802f56c`, which reads blocks 0–3, requires (a) 16-word sum `== 0` and (b) first 8 bytes equal to the template magic. If either fails, the header is recreated blank and all slot prefixes are blanked. There is no fallback copy to select.
- **Selection rule (slots):** each slot is read into a freshly zeroed `0xA0` staging buffer (`FUN_0802f91c`) and validated by `FUN_0802f8ec` (full-buffer `u16` sum `== 0`). Invalid slots have their 24-byte menu/cache entry zeroed (`FUN_080245a4(entry, 0, 0x18)`) and are presented as empty; valid slots set `struct+0x7C = staging buffer`, `struct+0x80 = 0` and are parsed by `func_0x08016604(entry)` (not in this decompilation). Validity results are cached as booleans at `struct+0x6C + 4·slot`.
- **Observed state:** both samples have a valid header and **zero valid slots** — consistent with a freshly initialised EEPROM photographed before any gameplay save, plus one language/flags confirmation (capture 01).

---

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.0 How callers were mapped (method)

Two evidence channels were combined, because neither is complete alone:

1. **`ghidra/callgraph.json`** (294 nodes) records direct `FUN_xxxxxxxx` edges. It proves e.g. `FUN_0802f5c8 → {FUN_0802443c, FUN_0802f56c}` and `FUN_0804246c → FUN_080423ec`, `FUN_08042690 → FUN_0804246c`.
2. **Text references in `ghidra/decompiled.c`** (`func_0x080xxxxx(...)` calls) capture edges the callgraph missed because the callee is a separate thumb candidate or the call crosses an unrecovered jump table. Every `FUN_`/`func_` reference was extracted programmatically and cross-checked against the callgraph. Example: the callgraph lists `FUN_0802fa34` with no callees, but its body calls `func_0x0802fafc`, `func_0x0804246c`, `func_0x0802fb30` — those edges come from the text channel.

Nearly every function ends in `(*UNRECOVERED_JUMPTABLE)(...)` — Ghidra's rendering of a thumb tail-branch through a computed table. Edges that pass through those tables (including whoever calls the roots `FUN_0802f5c8` and `FUN_08020ca0`) are **not recoverable** from this corpus and are reported as `[root — caller not in corpus]`.

### 3.1 Low-level hardware I/O driver (EEPROM serial via DMA3)

| Function | Role | Key behaviour (decompiled proof) |
|---|---|---|
| `FUN_080423ec(src, dst, count)` | DMA3 transfer primitive | Saves and clears the DMA control register via literal-pool pointers (`*_DAT_0804244c`), programs source (`*_DAT_0804245c = param_1`), destination (`*_DAT_08042460 = param_2`), control (`*_DAT_08042464 = (count & 0xFFFF) \| 0x80000000`, bit 31 = enable), then polls the control high halfword until bit `0x8000` (enable) clears. Register addresses are literal-pool values not printed in the C dump; by the GBA map and the `0x0D000000` data window this is the DMA3 register block at `0x040000D4`. Called only by `FUN_0804246c` and `FUN_08042530`. |
| `FUN_0804246c(block, dest)` | **EEPROM read one 8-byte block** | Bounds-checks `block < *(u16*)(desc+4)` (device block count). Builds the serial read command bitstream on the stack (start bits `1,1`, address bits `*(u8*)(desc+8)` wide, MSB-first), DMAs it to `0x0D000000` (`FUN_080423ec(auStack_98, 0xd000000, addr_bits + 3)`), DMAs back `0x44` halfwords (`FUN_080423ec(0xd000000, auStack_98, 0x44)`), then packs 64 data bits MSB-first into 4 `u16` written to `dest+6, +4, +2, +0` (descending) — the source of the per-block byte reversal between `.sav` and RAM. Returns 0 on success. |
| `FUN_08042530(block, src, retry_flag)` | **EEPROM write one 8-byte block** | Same bound check. Expands the 4 source `u16` plus the block address into a 130-halfword serial bitstream (write command, address, 64 data bits MSB-first), DMAs `addr_bits + 0x43` halfwords to `0x0D000000`, then polls the EEPROM data line (`uRam0d000000 & 1`) with a timer (`*_DAT_0804261c`, wrap `0xE4`, timeout `0x88`) until programming completes; honours `retry_flag` (`param_3`). |
| `FUN_0804251c(block, src)` | Write wrapper | Thin wrapper: `return FUN_08042530(block, src, 1)` (retry enabled). |
| `FUN_08042690(block, expected)` | **Verify one block** | Reads the block via `FUN_0804246c` into a stack buffer and compares all 4 `u16` against `expected`; returns `0` on match, `0x8000` on mismatch. |
| `FUN_080423a4(mode)` | EEPROM type/timing select | Called with `4` from `FUN_0802fafc` before every block batch; selects device parameter set by writing descriptor pointers (modes `4`, `0x40`, other). This is the SDK-style EEPROM capacity/timing configuration for the 512 B device. |
| `FUN_0802fafc()` / `FUN_0802fb30()` | Bus lock / unlock around EEPROM batches | `FUN_0802fafc`: `func_0x0803530c()` (interrupt/DMA guard), saves and swaps WAITCNT-related state (`_DAT_0802fb20/24/28`), calls `FUN_080423a4(4)`. `FUN_0802fb30` restores it (`func_0x08035318()`). Both block-layer functions bracket their loops with this pair. |
| `FUN_08042944(a, b)` | **Not save-related (false-positive seed)** | Despite being listed as an MMIO seed in `save_related_functions.c`, the body is a software integer-division/remainder routine (shift/subtract loop, calls `func_0x080427f8` on divide-by-zero). It has no callers, touches no EEPROM/DMA state, and is excluded from the save path. |

### 3.2 Block layer (multi-block transfers with retry + verify)

| Function | Role | Behaviour |
|---|---|---|
| `FUN_0802fa34(start_block, num_blocks, dest)` | Read `num_blocks × 8` bytes | Locks bus (`FUN_0802fafc`), loops `FUN_0804246c(block, dest)` with up to **4 attempts per block** (`iVar2 = 3` retry counter), advancing `dest += 8`, `block += 1`; unlocks (`FUN_0802fb30`); returns `sVar1 == 0` (all blocks OK). |
| `FUN_0802fa90(start_block, num_blocks, src)` | Write `num_blocks × 8` bytes with verify | Locks bus, per block: `FUN_0804251c(block, src)` (write) then `FUN_08042690(block, src)` (read-back verify), up to 4 attempts until verify passes; `src += 8`, `block += 1`; unlocks; returns success flag. Every persistent write in the game goes through this verify-after-write path. |

### 3.3 Checksum / serialisation routines

| Function | Role | Behaviour |
|---|---|---|
| `FUN_0802f9d0(short *buf, uint byte_len)` | Checksum core | Sums `byte_len >> 1` consecutive `short` values into a `short` (16-bit wrap) and returns it. Used for both header (`0x20`) and slots (`0xA0`). |
| `FUN_08024610(dst, src, len)` | Byte copy (memcpy) | Word-optimised copy; used by `FUN_0802f9f4` to copy the 32-byte ROM header template into the RAM header struct. |
| `FUN_080245a4(ptr, val, len)` | Byte fill (memset) | Used to zero the `0xA0` staging buffer (`FUN_0802f91c`, `FUN_0802f63c`) and 24-byte slot menu entries (`FUN_0802f898`). |
| `FUN_0802443c(size)` | Heap allocator | Allocates the `0xA0` staging buffer in `FUN_0802f5c8` (`FUN_0802443c(0xa0)`), stored at `struct+0x20`, zeroed before each slot load. |

### 3.4 Save-manager functions and caller chains

Global state is a single struct reached through per-function literal-pool pointers (`_DAT_0802f59c`, `_DAT_0802f614`, `_DAT_0802f9cc`, `_DAT_0802fa2c`, … — same struct, different literal slots; base value not in the dump). Known offsets: `+0x08` language/flags byte, `+0x20` staging-buffer pointer, `+0x24 + 0x18·slot` per-slot menu entries, `+0x6C + 4·slot` slot-valid booleans, `+0x7C` valid-slot buffer pointer, `+0x80` cleared on valid slot.

#### Chain A — Boot / load (root: `FUN_0802f5c8`, caller not in corpus)

```
[root] → FUN_0802f5c8  (save init / load)
 ├─ FUN_0802443c(0xa0)                      → staging buffer → struct+0x20
 ├─ FUN_0802f56c()                          → validate header
 │    └─ FUN_0802fa34(0, 4, hdr_buf)        → FUN_0804246c → FUN_080423ec (DMA3)
 │         checks: sum16(hdr)==0 AND hdr[0..8]==magic
 ├─ if header invalid:
 │    ├─ FUN_0802f9f4()                     → create blank header
 │    │    ├─ FUN_08024610(hdr, ROM_template, 0x20)
 │    │    ├─ hdr[15] = -sum(hdr[0..15])    (checksum over template incl. zeroed slot)
 │    │    └─ FUN_0802fa90(0, 4, hdr)       → write+verify header (FUN_0804251c/FUN_08042690 → FUN_08042530/FUN_0804246c → FUN_080423ec)
 │    ├─ FUN_0802f63c()                     → zero staging buffer (FUN_080245a4(buf,0,0xa0))
 │    └─ FUN_0802fa90(4 + 0x14·i, 3, buf) ×3 → blank first 24 B of slots 0,1,2 (blocks 4, 24, 44)
 ├─ FUN_08039120(struct[8] & 0x7f)          → apply stored language
 └─ FUN_0802f898()                          → build slot list
      └─ per slot i in 0..2:
           ├─ FUN_0802f91c(i)              → FUN_080245a4(buf,0,0xa0); FUN_0802fa34(i*0x14+4, 0x14, buf)
           ├─ FUN_0802f8ec(i)              → valid[i] = (FUN_0802f9d0(buf,0xa0)==0) → struct+0x6c
           └─ invalid → FUN_080245a4(entry,0,0x18) | valid → struct+0x7c=buf, struct+0x80=0, func_0x08016604(entry)
```

**RAM mutation:** allocates and repeatedly zeroes the staging buffer; on a blank/corrupt EEPROM it rewrites the header and slot prefixes in EEPROM (this is the "save rewritten" behaviour in the PACKET cold-reload probe). It does not modify slot payload bytes beyond the 24-byte blanking.

#### Chain B — Language / flags change (root: `FUN_08020ca0`, caller not in corpus)

```
[root: language menu] → FUN_08020ca0(lang)
 ├─ func_0x08035124(1)        → (sound/UI helper, not save state)
 ├─ FUN_08039120(lang)        → set active language (FUN_0801e714 table, stores lang byte)
 ├─ FUN_0802f618()            → struct[8] = (struct[8] & 0x80) | (FUN_08039170() & 0x7f) | 0x80
 └─ FUN_0802f968()            → flush header if changed
```

#### Chain C — Header flush (`FUN_0802f968`, called by Chain B; also the header-write primitive)

```
FUN_0802f968()
 ├─ FUN_0802fa34(0, 4, stack_buf)           → read current EEPROM header
 ├─ hdr[0x1e] = 0; hdr[0x1e] = -FUN_0802f9d0(hdr, 0x20)   (recompute checksum over RAM header struct)
 ├─ compare 8× u32 RAM header vs EEPROM copy
 └─ if different → FUN_0802fa90(0, 4, hdr)  → write+verify header
```

**RAM mutation:** this is the only observed in-RAM save-struct mutation before flush in the corpus: byte `+0x08` (language low bits from `FUN_08039170`, bit 7 forced on by `FUN_0802f618`) plus the recomputed checksum word at `+0x1E`. The capture diff (`0x00 → 0x80` at that byte, checksum `−0x80`) is exactly one Chain-B/C flush with unchanged language `0`.

#### Chain D — Slot save (gameplay write) — **not present in corpus (hypothesis)**

No function in the 294 decompiled functions calls `FUN_0802fa90` with a 20-block count, and no code stores the negated slot checksum at staging `+0x9E`. The symmetric writer is inferred from the reader (`FUN_0802f91c`/`FUN_0802f8ec`): serialise gameplay state into the `0xA0` staging buffer, zero `+0x9E`, store `-FUN_0802f9d0(buf, 0xA0)` at `+0x9E`, then `FUN_0802fa90(slot*0x14 + 4, 0x14, buf)`. Confidence `HYPOTHESIS`; every gameplay field that would feed this buffer is consequently unmapped.

### 3.5 Complete function inventory for the save path

`FUN_080423a4` (EEPROM config), `FUN_080423ec` (DMA3 primitive), `FUN_0804246c` (read block), `FUN_0804251c` (write wrapper), `FUN_08042530` (write block), `FUN_08042690` (verify block), `FUN_0802fa34` (read blocks), `FUN_0802fa90` (write blocks + verify), `FUN_0802fafc`/`FUN_0802fb30` (bus lock/unlock), `FUN_0802f9d0` (checksum), `FUN_0802f56c` (validate header), `FUN_0802f9f4` (create header), `FUN_0802f968` (flush header), `FUN_0802f91c` (load slot), `FUN_0802f8ec` (validate slot), `FUN_0802f898` (slot list), `FUN_0802f63c` (zero buffer), `FUN_0802f5c8` (boot init), `FUN_0802f618` (update language byte), `FUN_08020ca0` (language-change entry), plus helpers `FUN_0802443c` (alloc), `FUN_080245a4` (memset), `FUN_08024610` (memcpy), `FUN_08039120`/`FUN_08039170` (language set/get). Excluded after inspection: `FUN_08042944` (software division).

---
## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

- **RAM form (authoritative):** ASCII `ROBT0012` = bytes `52 4F 42 54 30 30 31 32` at RAM header offset `0x00–0x07`.
- **`.sav` form (as stored):** bytes `32 31 30 30 54 42 4F 52` (ASCII `2100TBOR`) at `.sav` offset `0x00–0x07` — the per-block byte reversal of the RAM form.
- **Verified in code:** `FUN_0802f56c` reads blocks 0–3 (`FUN_0802fa34(0, 4, buf)`), then byte-compares the first 8 bytes against the template bytes (`iRam0802f5c0` vs `iRam0802f5c4` loop, `iVar2 < 8`); `FUN_0802f9f4` copies the 32-byte template containing this magic from ROM (`FUN_08024610(dst, template, 0x20)`) when recreating a blank header.
- **Verified in `.sav`:** present verbatim at offset `0x00` in both samples.

### 4.2 Checksum algorithm (header — `CONFIRMED_VERIFIED`)

- **Algorithm:** `sum16_le` (additive, mod 2^16; signed/unsigned equivalent). The header is treated as sixteen `u16_le` words **in RAM byte order**. The stored word is the two's-complement negation of the sum of the other fifteen, so the sum of all sixteen is `0`.
- **Formula:** `stored = (0 - sum(words[0..14])) & 0xFFFF`, equivalently `sum(words[0..15]) == 0 (mod 65536)`.
- **Covered range:** RAM header bytes `0x00–0x1D` (words 0–14); stored at RAM offset `0x1E` (word 15), size 2 bytes. In `.sav` coordinates the stored word's bytes land at offsets `0x18–0x19` (`F8 EE` / `F8 6E`) because of the block reversal.
- **Decompiled proof:** `FUN_0802f56c` sums 16 words and requires `sVar1 == 0` before the magic compare. `FUN_0802f968`: `*(u16*)(hdr+0x1e) = 0; sVar1 = FUN_0802f9d0(hdr, 0x20); *(short*)(hdr+0x1e) = -sVar1;`. `FUN_0802f9f4`: sums 16 words then `_DAT_0802fa2c[0xf] = -sVar1` (word index `0xF` = byte offset `0x1E`). `FUN_0802f9d0(buf, len)` sums `len>>1` shorts.

### 4.3 Python verification output (actual run against `saves/*.sav`)

Decode each `.sav` by reversing every 8-byte block, then apply the formula above (script: `/tmp/verify_save.py`):

```
== saves/cap-00-future-0.sav sha256=6e058e6c3144299d len=512
   sav magic raw=b'2100TBOR'  RAM magic=b'ROBT0012'
   HDR sum16(all16)=0x0000 stored@RAM0x1E=0xf8ee computed(-sum[0:15])=0xf8ee match=True
   HDR RAM byte8=0x00 (lang=0, bit7=0) sav[0x0F]=0x00
   slot0 @sav0x20: sum16=0xffbc valid(sum==0)=False last_u16=0xffff zero24=True tailFF=True
   slot1 @sav0xc0: sum16=0xffbc valid(sum==0)=False last_u16=0xffff zero24=True tailFF=True
   slot2 @sav0x160: sum16=0xffbc valid(sum==0)=False last_u16=0xffff zero24=True tailFF=True
== saves/cap-01-retained-3.sav sha256=4f93596493fd46e4 len=512
   sav magic raw=b'2100TBOR'  RAM magic=b'ROBT0012'
   HDR sum16(all16)=0x0000 stored@RAM0x1E=0xf86e computed(-sum[0:15])=0xf86e match=True
   HDR RAM byte8=0x80 (lang=0, bit7=1) sav[0x0F]=0x80
   slot0 @sav0x20: sum16=0xffbc valid(sum==0)=False last_u16=0xffff zero24=True tailFF=True
   slot1 @sav0xc0: sum16=0xffbc valid(sum==0)=False last_u16=0xffff zero24=True tailFF=True
   slot2 @sav0x160: sum16=0xffbc valid(sum==0)=False last_u16=0xffff zero24=True tailFF=True

counterfactual flip byte8: sum=0x0080 (invalid, predicts blank-recreate)
after repair stored=0xf86e sum=0x0000 (valid)
```

**Result: header checksum MATCH on both samples** (stored `0xF8EE`/`0xF86E` = computed). The counterfactual is decisive: flipping RAM byte 8 without repair breaks the sum (`0x0080`), predicting the blank-recreate observed in the PACKET mutation probe at `.sav` offset `0xF` (precisely RAM byte 8); repairing the checksum after the flip reproduces capture 01's stored value `0xF86E` exactly — confirming capture 01 is capture 00 plus one header flush (Chain B/C, §3.4).

### 4.4 Slot checksum (`CONFIRMED_STATIC`, unverified on samples)

- Same `FUN_0802f9d0` core over the full slot: sum of `u16_le` over RAM slot `0..0xA0` must be `0`. Code proof is validation-only: `FUN_0802f8ec(i)`: `valid = (FUN_0802f9d0(staging, 0xA0) == 0)`, cached at `struct+0x6C+4*i`, called from `FUN_0802f898` after each `FUN_0802f91c` load.
- By symmetry with the header, the stored word is inferred at RAM slot offset `0x9E` (last word) as `-sum(words[0..78])` — `HYPOTHESIS` for the stored offset (the writer is absent from the corpus; only the `sum == 0` check is proven).
- On both samples every slot sums to `0xFFBC != 0` (24 zero bytes + 136 `0xFF` bytes), i.e. all slots correctly classify as empty/invalid — consistent with the blanking written by `FUN_0802f5c8`. No sample validates, so the slot checksum is not byte-verified.

### 4.5 Negative results (what the integrity check is not)

- Raw (non-reversed) `.sav` header sums to `0x02FD != 0`; byte-sum (`sum8`) gives `0xFD`. No CRC/XOR code path exists in the save cluster (the only checksum code is additive `FUN_0802f9d0`). The block-reversal decode is required and sufficient.
- No second header copy, no per-block ECC, and no sequence counter participates in integrity.

---

## 5. Complete Field Map Table

Offsets are `.sav` file offsets. "RAM offset" gives the offset in the decoded RAM image (block-reversed). Absolute RAM base is unknown (literal-pool values absent from the C dump), so `RAM Mirror Addr` gives the struct-relative offset.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` (RAM `0x00`) | 8 | ascii (stored reversed) | hdr struct +0x00 (abs. unknown) | `FUN_0802f9f4` via `FUN_08024610` template copy; flushed by `FUN_0802fa90(0,4)` in `FUN_0802f9f4`/`FUN_0802f968` | `FUN_0802f56c` (8-byte compare), `FUN_0802f968` (32-byte compare) | `32 31 30 30 54 42 4F 52` (`2100TBOR`; RAM `ROBT0012`) in both files | `CONFIRMED_VERIFIED` | Static template constant. Never mutated at runtime; any change without checksum repair recreates a blank header at boot. |
| `0x0F` (RAM `0x08`) | 1 | u8 bitflags (bits 0–6 language, bit 7 flag) | hdr struct +0x08 | `FUN_0802f618` (`(old&0x80)\|(lang&0x7F)\|0x80`, lang from `FUN_08039170`), entry `FUN_08020ca0`; flush `FUN_0802f968` | `FUN_0802f5c8` (`byte & 0x7F` → `FUN_08039120`) | cap-00 `0x00`; cap-01 `0x80` | `CONFIRMED_VERIFIED` | Language selection writes low 7 bits and forces bit 7; checksum word compensates (`-0x80` observed). Bit 7 semantics beyond "set on language confirm" unknown. |
| `0x0E` (RAM `0x09`) | 1 | u8 template constant | hdr struct +0x09 | template copy `FUN_0802f9f4` | checksum only (`FUN_0802f56c`) | `0xFF` both | `CONFIRMED_STATIC` | ROM template byte; no runtime writer found. |
| `0x0D` (RAM `0x0A`) | 1 | u8 template constant | hdr struct +0x0A | template copy `FUN_0802f9f4` | checksum only | `0xFF` both | `CONFIRMED_STATIC` | Template constant; purpose unknown. |
| `0x0C` (RAM `0x0B`) | 1 | u8 template constant | hdr struct +0x0B | template copy `FUN_0802f9f4` | checksum only | `0x00` both | `CONFIRMED_STATIC` | Template constant. |
| `0x0B` (RAM `0x0C`) | 1 | u8 template constant | hdr struct +0x0C | template copy `FUN_0802f9f4` | checksum only | `0x00` both | `CONFIRMED_STATIC` | Template constant. |
| `0x0A` (RAM `0x0D`) | 1 | u8 template constant | hdr struct +0x0D | template copy `FUN_0802f9f4` | checksum only | `0x01` both | `CONFIRMED_STATIC` | Template constant; possibly a format version (value 1). |
| `0x09` (RAM `0x0E`) | 1 | u8 template constant | hdr struct +0x0E | template copy `FUN_0802f9f4` | checksum only | `0x1E` (30) both | `HYPOTHESIS` | Value equals the checksum byte offset (30); plausibly a header-size/checksum-offset constant. No code reads it individually. |
| `0x08` (RAM `0x0F`) | 1 | u8 template constant | hdr struct +0x0F | template copy `FUN_0802f9f4` | checksum only | `0x00` both | `CONFIRMED_STATIC` | Template constant (high byte of RAM word 7). |
| `0x10` (RAM `0x10`) | 16 | bytes (reserved, zero) | hdr struct +0x10 | template copy `FUN_0802f9f4` | checksum only | all `0x00` both | `CONFIRMED_STATIC` | Reserved zero region of the template; no runtime writer found. |
| `0x18` (RAM `0x1E`) | 2 | u16 (stored reversed; RAM u16_le) | hdr struct +0x1E | `FUN_0802f968` (`hdr[0x1E] = -FUN_0802f9d0(hdr,0x20)`), `FUN_0802f9f4` (`word[0xF] = -sum`) | `FUN_0802f56c` (sum==0), `FUN_0802f968` | cap-00 `F8 EE` (RAM `0xF8EE`); cap-01 `F8 6E` (RAM `0xF86E`) | `CONFIRMED_VERIFIED` | Recomputed on every header flush; covers RAM header `0x00–0x1D`. See §4. |
| `0x20` (slot 0 +0x00) | 24 | bytes (blank marker) | staging buf (heap `FUN_0802443c(0xa0)`) | blanked by `FUN_0802f5c8` via `FUN_0802fa90(4, 3, zero_buf)` | `FUN_0802f91c(0)`, `FUN_0802f898` | all `0x00` both | `CONFIRMED_STATIC` | First 3 EEPROM blocks of the slot zeroed at initialisation. Gameplay layout inside these bytes unknown (no valid slot in corpus). |
| `0x38` (slot 0 +0x18) | 136 | bytes (unwritten) | staging buf +0x18 | none observed (erased state retained) | `FUN_0802f91c(0)` | all `0xFF` both | `CONFIRMED_STATIC` | Erased EEPROM tail. Would hold slot payload bytes +0x18..+0x9F after a real save. |
| `0xB8` (slot 0, RAM +0x9E) | 2 | u16_le (RAM) checksum, inferred | staging buf +0x9E | inferred slot writer (absent from corpus) | `FUN_0802f8ec(0)` via `FUN_0802f9d0(buf,0xA0)` | `FF FF` (RAM `0xFFFF`) both; slot sum `0xFFBC` (invalid) | `HYPOTHESIS` | Stored-offset inference from header symmetry + sum==0 validation. Not byte-verified. |
| `0xC0` (slot 1 +0x00) | 24 | bytes (blank marker) | staging buf | blanked by `FUN_0802f5c8` via `FUN_0802fa90(24, 3, zero_buf)` | `FUN_0802f91c(1)`, `FUN_0802f898` | all `0x00` both | `CONFIRMED_STATIC` | Same as slot 0 prefix. |
| `0xD8` (slot 1 +0x18) | 136 | bytes (unwritten) | staging buf +0x18 | none observed | `FUN_0802f91c(1)` | all `0xFF` both | `CONFIRMED_STATIC` | Erased tail; sum `0xFFBC` (invalid/empty). |
| `0x158` (slot 1, RAM +0x9E) | 2 | u16_le (RAM) checksum, inferred | staging buf +0x9E | inferred slot writer (absent) | `FUN_0802f8ec(1)` | `FF FF` both | `HYPOTHESIS` | As slot 0 checksum. Sav bytes at `0x158–0x159` (reversed pair). |
| `0x160` (slot 2 +0x00) | 24 | bytes (blank marker) | staging buf | blanked by `FUN_0802f5c8` via `FUN_0802fa90(44, 3, zero_buf)` | `FUN_0802f91c(2)`, `FUN_0802f898` | all `0x00` both | `CONFIRMED_STATIC` | Same as slot 0 prefix. |
| `0x178` (slot 2 +0x18) | 136 | bytes (unwritten) | staging buf +0x18 | none observed | `FUN_0802f91c(2)` | all `0xFF` both | `CONFIRMED_STATIC` | Erased tail; sum `0xFFBC` (invalid/empty). |
| `0x1F8` (slot 2, RAM +0x9E) | 2 | u16_le (RAM) checksum, inferred | staging buf +0x9E | inferred slot writer (absent) | `FUN_0802f8ec(2)` | `FF FF` both | `HYPOTHESIS` | As slot 0 checksum. Sav bytes at `0x1F8–0x1F9` (reversed pair). |
| `0x20–0x1FF` (slot payload) | 480 | unknown | staging buf | unknown (slot writer absent from corpus) | `FUN_0802f91c`, `FUN_0802f8ec`, `func_0x08016604` (slot parse, not in corpus) | no non-blank payload in either sample | `UNKNOWN` | Cannot be mapped without a populated save. Every byte beyond the blank prefixes is erased `0xFF` in this corpus. |

---

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations are on copies of `saves/cap-01-retained-3.sav` (valid header, language byte `0x80`). "Repair" means: decode blocks (reverse each 8 bytes), recompute the affected checksum in RAM order, re-encode. Reload with the mutated `.sav`, observe title/language menu, slot list, and the RAM staging buffer (heap allocation from `FUN_0802443c(0xa0)`).

| # | .sav offset | Mutation | Checksum repair | Predicted observable effect |
|---|---|---|---|---|
| F1 | `0x00` | Flip one magic byte (e.g. `0x32`→`0x33`) | none | Header rejected by `FUN_0802f56c` magic compare → `FUN_0802f5c8` recreates blank header + blanks slot prefixes; `.sav` rewritten to a blank state; language resets. Confirms magic gate. |
| F2 | `0x00` | Same flip as F1 | Repair header checksum (rewrite `.sav` `0x18–0x19`) | Still rejected (both sum and magic must pass in `FUN_0802f56c`) → same blank-recreate as F1. Distinguishes magic failure from checksum failure. |
| F3 | `0x0F` (RAM hdr +0x08) | Toggle bit 7 (`0x80`→`0x00`) | none | Sum becomes invalid → header invalid → blank-recreate + rewrite (reproduces the PACKET probe at `0xF`: integrity confirmed, save rewritten). |
| F4 | `0x0F` (RAM hdr +0x08) | Set language bits to `1` (value `0x81`) | Repair header checksum | Boot applies language 1 via `FUN_08039120(1)`; UI language changes; header persists across reload. Confirms low-7-bits language semantics. |
| F5 | `0x0F` | Set language bits to `4`/`5` (beyond En,Fr,De,Es,It indexing variants) | Repair header checksum | Observe whether `FUN_08039120`'s table lookup (`FUN_0801e714`) clamps, defaults, or reads out of range. Probes language range handling. |
| F6 | `0x18–0x19` (RAM checksum) | Corrupt stored checksum only (e.g. `F8`→`F9` at `0x18`) | none | Sum != 0 → blank-recreate + rewrite, slots blanked. Confirms checksum is load-bearing (vs magic-only). |
| F7 | `0x20` (slot 0 first byte) | Write `0x01`, leave rest erased | Repair slot checksum (hypothesised RAM slot +0x9E; `.sav` bytes `0xB8–0xB9`) so slot u16 sum == 0 | If slot then shows as non-empty/selectable in the slot list (`FUN_0802f898` valid path, `func_0x08016604` parse), the +0x9E stored-offset hypothesis is confirmed. If still empty, the hypothesis is wrong — iterate candidate stored-word offsets. Highest-value test in this plan. |
| F8 | `0x20–0x37` (slot 0 blank prefix) | Fill with a known ramp `0x00..0x17` | Repair slot checksum as F7 | Valid slot with controlled payload; observe menu summary (fields displayed via the `func_0x08016604` path) to begin mapping slot payload fields byte-by-byte. |
| F9 | `0xB8–0xB9` (slot 0 inferred checksum) | Corrupt only the inferred checksum bytes of an F7/F8-validated slot | none | Slot drops back to empty in the list. Confirms checksum location by negative control. |
| F10 | `0xC0` (slot 1) | Repeat F7 on slot 1 only | Repair slot 1 checksum (`.sav` `0x158–0x159`) | Only slot 1 becomes valid; slots 0/2 stay empty. Confirms per-slot independence and block geometry (start block `4 + 20*slot`). |
| F11 | `0x09` (RAM hdr +0x0E, value `0x1E`) | Change to `0x00` | Repair header checksum | Predict no observable change (template constant, no individual reader). Any behavioural change would promote this byte from constant to live field. |
| F12 | whole file | Present a 256 B / 1024 B EEPROM image to the emulator | n/a | Predict no change in game behaviour (driver bounds block addresses against the on-ROM device descriptor, not file size); detects emulator-side EEPROM-size handling vs game-side geometry. Low priority. |

**General repair recipe (header):** for RAM header words `w[0..15]`, set `w[15] = (-sum(w[0..14])) & 0xFFFF`; encode by reversing each 8-byte block into `.sav` offsets `0x00–0x1F`. **Slot recipe (hypothesised):** same over 80 words with stored word at RAM slot `+0x9E`. F7–F10 will confirm or refute the slot recipe; until then all slot-payload predictions are conditional.

### Open questions

1. What gameplay fields occupy a populated 160-byte slot (no valid slot exists in this corpus)?
2. Where is the gameplay slot writer (absent from the 294 trace-guided functions), and does it store the slot checksum at RAM `+0x9E`?
3. What is the absolute RAM base of the save struct (literal-pool values are not in the C dump), and what does `func_0x08016604` parse from a valid slot?
4. What does bit 7 of header byte `+0x08` signify beyond being forced on by `FUN_0802f618` (e.g. "language confirmed" vs "save initialised")?
5. Who calls the roots `FUN_0802f5c8` (boot) and `FUN_08020ca0` (language change) through the unrecovered jump tables, and in what menu/boot state?
6. Are header bytes RAM `+0x09..+0x0F` (`FF FF 00 00 01 1E 00`) pure template constants, or does any non-traced code path read them individually?
