> **[← Back to Arthur and the Invisibles](Arthur-and-the-Invisibles)** · **[Save Data Index](Save-Data)** · Release Key: `B2NE-r0-c17e876e6caf7300` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/arthur-and-the-invisibles/arthur-and-the-invisibles.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/arthur-and-the-invisibles/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format — Clean-Room Reverse-Engineering Report

**Title:** Arthur and the Invisibles (USA) (En,Fr,Es) · **Release key:** `B2NE-r0-c17e876e6caf7300` · **Game code:** `B2NE` / family `B2N`
**ROM SHA-256:** `c17e876e6caf7300b12607265ebd6f3ec4babc507dceae2e7c606cf732bfd9bb` · **Community:** `comm-003`

Corpus used (nothing else): `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav` (512 B each), `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (291 functions), `ghidra/save_related_functions.c` (5 functions), `ghidra/callgraph.json`. All address literals of the form `_DAT_xxxxxxxx` in the decompilation are unresolved literal-pool indirections, so absolute EWRAM addresses of the save struct cannot be recovered from this corpus; struct-relative offsets (`G+n`, `S+n`) are exact. No third-party game-specific source was used.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: `MEDIUM`** (core format `HIGH`, gameplay semantics incomplete).

Proven by decompiled code **and** `.sav` bytes jointly (`CONFIRMED_VERIFIED`):

- Media is **EEPROM, 512 bytes** (`EEPROM_V124`, SDK tag in PACKET §1), accessed as 64 words × 8 bytes through DMA3 to `0x0D000000`.
- Layout is **one 8-byte global header + three independent 128-byte profile slots** at EEPROM byte offsets `0x08 / 0x88 / 0x108`, ending at `0x188`; bytes `0x188–0x1FF` are never written (erased `0xFF`).
- Every 8-byte EEPROM word appears in the `.sav` file **byte-reversed** relative to the game's RAM buffer (proven in §4: only the reversed frame satisfies both the checksum-at-`+0` checks and the `+7 == 0x03` / `+2 == 0x01` marker checks simultaneously).
- Integrity is an **8-bit additive checksum stored as ones' complement**: `CK = ~(sum of covered bytes) & 0xFF`, i.e. `sum(covered)+CK == 0xFF`. Two instances exist (global header, per-slot). Verified numerically on both captures for all four checksummed regions (script output in §4). CRC-16 hypotheses do not match.
- Boot/load chain `FUN_080006f4` → `FUN_080007bc` (global validate-or-rebuild) + `FUN_08000240(slot)` ×3 (slot validate-or-rebuild) is fully traced, including init defaults that match the `.sav` bytes byte-for-byte.

Still open (`HYPOTHESIS`/`UNKNOWN`, see §5–§6):

- No **gameplay progress flush** (RAM slot → EEPROM outside the init/repair path) and no gameplay writers of slot record bytes exist in the 291-function trace corpus; only the boot/load/repair writers were traced.
- Slot record area (`S+0x0C`, 21×4 B) is all-zero in both captures (empty saves), so per-record semantics are unknown.
- Global fields `G+3=0x20`, `G+4=0x30` semantics unknown (consumed by `FUN_080009c8` chain); `G+2` is a flag set to constant `1` by `FUN_08000874`, not a proven incrementing counter.
- Absolute RAM mirror addresses unknown (unresolved `_DAT_` literals).

Cold-reload probe in PACKET §1 (`probe_offset_hex 0x5`, mutated byte reverted, save rewritten) is consistent with §4: file offset `0x05` is global field `G+2`; mutating it without repairing the checksum at file `0x07` invalidates the header, forcing rebuild.

## 2. Physical Media, Slot Geometry & Redundancy

- **Total size:** 512 bytes (`EEPROM 4K` = 4 Kbit). SDK tag `EEPROM_V124@14346280`. Both captures are 512 B, SHA-256 `407dde00bb2de2bc…` / `1f90b1a1228921ec…`.
- **Device geometry:** 64 EEPROM words × 8 bytes. Proven by `FUN_0828b228` (`word_addr = byte_offset >> 3`), by the 8-byte stepping loops in `FUN_0828b180`/`FUN_0828b1b8`, and by 4×`u16` (64-bit) transfers in `FUN_0829a644`/`FUN_0829a708`.
- **Address-bit count / word count** are read from a device-descriptor struct (`*(u16*)(desc+4)`, `*(u8*)(desc+8)`) in `FUN_0829a644`/`FUN_0829a708`; literal values are not in the corpus (`CONFIRMED_STATIC` for mechanism, values inferred as 64 words from the 512 B image).
- **Layout (file offsets):**

| Region | File offset | Size | Content in captures |
|---|---|---|---|
| Global header | `0x000–0x007` | 8 B | `03 00 01 30 20 CTR 00 CK` |
| Slot 0 | `0x008–0x087` | 128 B | default/empty profile |
| Slot 1 | `0x088–0x107` | 128 B | default/empty profile |
| Slot 2 | `0x108–0x187` | 128 B | default/empty profile |
| Never written | `0x188–0x1FF` | 120 B | all `0xFF` (erased) |

- **Number of slots/copies:** 3 profile slots. They are **independent profiles, not mirrors/backups**: all three are byte-identical in both captures only because all three are freshly initialized empty profiles. There is no primary/backup pair, no cross-slot copy, and no fallback-slot selection on corruption — a corrupt slot is re-initialized in place (`FUN_08000240`, §3).
- **Generation/sequence counters:** none found. No per-slot generation field exists; the only changing byte between captures is global `G+2` (`0→1`), written as constant `1` by `FUN_08000874`, so it is classified as a flag, not a sequence counter (`HYPOTHESIS`).
- **Selection rule:** `FUN_080006f4` always loads/repairs global header, then slots 0, 1, 2 in order. Current-slot index is global byte `G+6` (observed `0x00`; used by `FUN_0800083c` to index `slot*0x80 + base + 0x0C`). No newest-of-copies comparison exists.
- **Fill bytes:** written area background `0x00`; unwritten tail `0xFF` (EEPROM erased state). Dominant fill `0x00` per PACKET §1 matches.

## 3. Save Writer, Reader & Caller-Chain Architecture

Caller mapping method: `ghidra/callgraph.json` alone understates edges (it drops `func_0x…`/`FUN_…` textual calls and all unrecovered-jumptable exits). Every edge below was confirmed by textual search of `ghidra/decompiled.c` for `FUN_<addr>` / `func_0x<addr>` call sites, then read in the caller body. Edges present only in text (not in `callgraph.json`) are marked †.

### 3.1 Low-level hardware I/O driver (EEPROM serial via DMA3)

| Function | Role | Evidence |
|---|---|---|
| `FUN_0829a5c4(src,dst,count)` | DMA3 transfer engine | Stores `src→*_DAT_0829a634`, `dst→*_DAT_0829a638`, `count&0xFFFF\|0x80000000→*_DAT_0829a63c` (DMA3 SAD/DAD/CNT at `0x040000D4/D8/DC`), polls CNT busy bit `0x8000`, saves/restores `*_DAT_0829a624`. Callers: `FUN_0829a644`, `FUN_0829a708`. |
| `FUN_0829a644(word_addr,buf)` | EEPROM **read** one 64-bit word | Builds address bitstream on stack, `FUN_0829a5c4(stack,0x0D000000,addr_bits+3)`, then `FUN_0829a5c4(0x0D000000,stack,0x44)`, unpacks 4×`u16` MSB-first. Returns 0 on success. Callers: `FUN_0828b180`†, `FUN_0829a868`. |
| `FUN_0829a708(word_addr,buf,wait)` | EEPROM **write** one 64-bit word | Packs 4×`u16` + address bits MSB-first, `FUN_0829a5c4(stack,0x0D000000,addr_bits+0x43)`, then busy-polls `0x0D000000 & 1` with timer (`_DAT_0829a7f4`, threshold `0x88`) when `wait!=0`. Caller: `FUN_0829a6f4`†. |
| `FUN_0829a6f4(addr,buf)` | Write wrapper | `return FUN_0829a708(addr,buf,1)` (wait-for-ready). Caller: `FUN_0829a8c0`. |
| `FUN_0829a868(addr,buf)` | **Verify**: read-back + compare | Calls `FUN_0829a644` into stack, compares 4 halfwords; returns `0` ok / `0x8000` mismatch. Caller: `FUN_0829a8c0`. |
| `FUN_0829a8c0(addr,buf)` | **Write+verify, 3 retries** | `for(i<3){ if(FUN_0829a6f4()==0 && FUN_0829a868()==0) break; }`. Caller: `FUN_0828b1b8`†. No SRAM/Flash path exists: no `0x0E000000`, no `0x5555/0x2AAA` sequence anywhere in the corpus. |

### 3.2 Mid-level EEPROM block layer

| Function | Role | Callers / callees |
|---|---|---|
| `FUN_0828b228(byte_off)` | Set EEPROM word cursor: `*cursor = byte_off >> 3` | `FUN_08000240`† |
| `FUN_0828b180(ram,len)` | **Read** `len` bytes in 8 B words via `FUN_0829a644`, cursor++ per word; returns 1 ok / 0 fail | `FUN_08000240`†, `FUN_080007bc`† |
| `FUN_0828b1b8(ram,len)` | **Write** `len` bytes in 8 B words via `FUN_0829a8c0`, cursor++ per word; returns 1/0 | `FUN_08000240`†, `FUN_08000770`† |
| `FUN_0828b0dc()` / `FUN_0828b118()` | Access begin (read-variant / write-variant): save state, `FUN_0828d17c()`, `FUN_0829a57c(4)`, `FUN_08299380(1)` | `FUN_08000240`†/`FUN_080007bc`†; `FUN_08000240`†/`FUN_08000770`† |
| `FUN_0828b160()` | Access end (paired unlock) | all three save paths† |
| `FUN_08272900()` / `FUN_08272904()` | Empty stubs bracketing each EEPROM transaction (sync hooks) | save paths |

### 3.3 Serialization, checksum, init, and top-level chains

- `FUN_080007bc()` — **LoadGlobalHeader**: begin-read; `FUN_0828b180(buf,8)`; if read ok and `buf[0]==~sum(buf[1..7])` and `buf[7]==0x03`, accept (return 1). Else end-access, `FUN_08000388()` (init defaults in RAM), `FUN_08000770()` (persist), return 0. Caller: `FUN_080006f4`†.
- `FUN_08000388()` — **InitGlobalHeader** (RAM only): zero-fill 8 B via `FUN_0829a548` (BIOS SWI 0x0B copy/fill), then `G+1=0, G+2=0, G+3=0x20, G+4=0x30, G+5=1, G+6=0, G+7=0x03`. Caller: `FUN_080007bc`.
- `FUN_08000770()` — **SaveGlobalHeader**: `CK=~sum(G+0..G+6)` stored at `G-1` frame (i.e. RAM checksum byte `G+0` in reader frame), begin-write, `FUN_0828b1b8(buf,8)`, end. Caller: `FUN_080007bc` only (in corpus).
- `FUN_08000240(slot)` — **LoadOrRepairSlot**: begin-read; `FUN_0828b228(slot*0x80+8)`; `FUN_0828b180(slotRAM,0x80)`; if read ok and `S+0==~sum(S+1..S+127)` and `S+2==0x01`, accept. Else end, `FUN_0800030c(slot)` init, recompute `CK=~sum(127 bytes)`, begin-write, `FUN_0828b228(slot*0x80+8)` + `FUN_0828b1b8(slotRAM,0x80)`, end. Caller: `FUN_080006f4` (loop `slot=0..2`).
- `FUN_0800030c(slot)` — **InitSlot** (RAM only): zero-fill via `FUN_0829a548`; `u32@S+4=0`; `S+1=0xFF`; `u32@S+8=1`; `S+2=0x01` (valid); then 21 iterations stride 4 masking record bytes `rec+0 &= 0xF0`, `rec+1 &= 0x80` from `S+0x0C`. Caller: `FUN_08000240`†.
- `FUN_080006f4()` — **LoadAll** (entry): `FUN_080007bc(); for(slot=0..2) FUN_08000240(slot);`. **No caller in corpus** — reached from boot/main outside the trace set (`UNKNOWN` caller, stated honestly).

### 3.4 ALL traced callers that mutate the in-RAM save struct before flush

| Caller | How mapped | RAM mutation before flush |
|---|---|---|
| `FUN_080007bc` → `FUN_08000388` → `FUN_08000770` | text call sites + `callgraph.json` (`080007bc→08000388,08000770`) | On invalid/absent header: writes defaults `G+1..G+7 = 00,00,20,30,01,00,03`, recomputes CK, flushes 8 B. This is the only global-header flush in corpus. |
| `FUN_08000240` → `FUN_0800030c` → flush self | text call sites; `callgraph.json` lists `080006f4→08000240` | On invalid slot: zero-fills 128 B, sets `S+1=FF, S+2=01, u32@S+8=1`, masks 21 records, recomputes CK, flushes 128 B to `slot*0x80+8`. |
| `FUN_08000874(value)` ← `FUN_08244d08` | text + callgraph (`08244d08→08000850/0800085c/08000874`) | `G+1=value; G+2=1`. `FUN_08244d08` builds 3 entries, compares `FUN_08000850()` (`G+1`) against each index, keeps the matching entry, then calls `FUN_08000874(*(u8)(entry+0x1C))`. **No flush follows in corpus** — persistence of this mutation must go through a writer outside the trace set (open question, §6). Observed effect in captures: `G+2: 0→1` with CK repaired (`0xAB→0xAA`). |
| `FUN_080009c8` (consumer, not writer) | text call sites | Reads `G+1` as index into a `u32` table (`FUN_08280044(table[G+1])`), passes `G+5→FUN_0825b3f0`, `G+3→FUN_0828cc20`, `G+4→FUN_0828cf80` (r0-chained). Applies global settings at boot; mutates no save bytes. |
| `FUN_0800083c` (consumer) | body only; no callers in corpus | Returns `u32 @ (G+6)*0x80 + slotbase + 0x0C` (first record word of current slot). |
| Getters `FUN_08000850/84/90/a8/c0` | bodies | Return `G+1 / G+2 / G+3 / G+4 / G+5` respectively. |

Ruled out as non-save: `FUN_0827fb58`/`FUN_0827fd84` (`~` on graphics/shadow registers), `FUN_082823a8`/`FUN_08283d8c` (`*0x80` hits are `0x8000000`/tile math), `FUN_0829a93c`/`FUN_0829ab18` (software divide), `FUN_0829ac9c`/`FUN_0829ad00`/`FUN_0829ad58` (memcpy/memset/strlen).

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signatures

There are **no ASCII magics** (matches PACKET §1 `ascii_magic_strings: []`). Two 1-byte structural markers exist:

| Marker | RAM offset | File offset | Value | Verified in code | Verified in .sav |
|---|---|---|---|---|---|
| Global version/marker | `G+7` | `0x00` | `0x03` | `FUN_08000388` writes 3; `FUN_080007bc` requires `==0x03` | `0x03` in both captures |
| Slot valid marker | `S+2` | slot base `+5` (`0x0D/0x8D/0x10D`) | `0x01` | `FUN_0800030c` writes 1; `FUN_08000240` requires `==0x01` | `0x01` in all 3 slots, both captures |

### 4.2 Checksum formula (exact)

- **Algorithm:** 8-bit additive sum, stored as ones' complement (`~sum & 0xFF`). No CRC, no XOR-fold, no seed. Byte order irrelevant (addition commutative). Stored size 1 byte.
- **Global:** `CK(G+0) = ~(G+1+…+G+7) & 0xFF`, file offset `0x07`, covering file `0x00–0x06`. Invariant: `sum(file 0..7) == 0xFF`.
  - Proof: `FUN_08000770` sums 7 bytes and stores `~bVar1` before an 8-byte `FUN_0828b1b8` write; `FUN_080007bc` recomputes `~sum(bytes 1..7)` and compares to byte 0 in RAM frame.
- **Per-slot:** `CK(S+0) = ~(S+1+…+S+127) & 0xFF`, file offsets `0x0F / 0x8F / 0x10F`, covering the slot's remaining 127 RAM bytes.
  - Proof: `FUN_08000240` sums `0x7F` bytes from `S+1`, compares `~sum` to `S+0` and `S+2==1`; on failure re-inits, recomputes over 127 bytes, stores `~sum`, writes `0x80` bytes.
- **Word byte-reversal:** file byte `k` of each 8-byte word = RAM byte `7-k` of that word. Proven because, in the straight file frame, the slot check would need marker `S+2==0x00` (contradicting code), while in the reversed frame stored `FE`, marker `01`, init `FF`/`u32=1`, and global marker `03` all match simultaneously.

### 4.3 Python verification output (actual run in this workspace)

Script: `/tmp/verify_save.py` (re-runnable: `python3 /tmp/verify_save.py` from workspace root).

```
== saves/cap-00-future-0.sav len=512 sha256=407dde00bb2de2bc
  GLOBAL ram-frame bytes=ab 00 00 20 30 01 00 03 storedCK(G+0)=ab computed ~sum(G+1..G+7)=ab match=True marker(G+7)=03 (expect 03) sum(file0..7)=ff fileCK@7=ab
  SLOT@0x008 storedCK(S+0)=fe computed ~sum(S+1..S+127)=fe match=True valid(S+2)=01 S+1=ff u32@S+8=0x1 fileCKoff=0xf
  SLOT@0x088 storedCK(S+0)=fe computed ~sum(S+1..S+127)=fe match=True valid(S+2)=01 S+1=ff u32@S+8=0x1 fileCKoff=0x8f
  SLOT@0x108 storedCK(S+0)=fe computed ~sum(S+1..S+127)=fe match=True valid(S+2)=01 S+1=ff u32@S+8=0x1 fileCKoff=0x10f
  tail 0x188..0x1FF all 0xFF: True  header defaults G+1..G+6=[0, 0, 32, 48, 1, 0] (init: 0,0,0x20,0x30,1,0)
== saves/cap-01-future-1.sav len=512 sha256=1f90b1a1228921ec
  GLOBAL ram-frame bytes=aa 00 01 20 30 01 00 03 storedCK(G+0)=aa computed ~sum(G+1..G+7)=aa match=True marker(G+7)=03 (expect 03) sum(file0..7)=ff fileCK@7=aa
  SLOT@0x008 storedCK(S+0)=fe computed ~sum(S+1..S+127)=fe match=True valid(S+2)=01 S+1=ff u32@S+8=0x1 fileCKoff=0xf
  SLOT@0x088 storedCK(S+0)=fe computed ~sum(S+1..S+127)=fe match=True valid(S+2)=01 S+1=ff u32@S+8=0x1 fileCKoff=0x8f
  SLOT@0x108 storedCK(S+0)=fe computed ~sum(S+1..S+127)=fe match=True valid(S+2)=01 S+1=ff u32@S+8=0x1 fileCKoff=0x10f
  tail 0x188..0x1FF all 0xFF: True  header defaults G+1..G+6=[0, 1, 32, 48, 1, 0] (init: 0,0,0x20,0x30,1,0)
diff offsets: [('0x5', '0x0', '0x1'), ('0x7', '0xab', '0xaa')]  G+2(file5): 0 -> 1  CK(file7): 0xab -> 0xaa
 crc_hqx(G+1..G+7,0)= 0x230e  storedCK= 0xab (no CRC match, sum8-complement confirmed)
```

All 8 checksummed regions (1 global + 3 slots × 2 files) match. CRC-16 (`crc_hqx`) values (`0x230e/0x66ae`) do not equal stored bytes, excluding CRC for the global header. Capture diff is exactly 2 bytes: `G+2` increments conceptually `0→1` (file `0x05`) and checksum compensates `0xAB→0xAA` (file `0x07`), preserving `sum=0xFF`.

## 5. Complete Field Map Table

Offsets are **file (.sav) offsets**; `RAM` gives the struct-relative RAM offset (`G`=global base, `S`=slot base; absolute EWRAM address unresolved — `_DAT_` literals). File↔RAM mapping inside each 8-byte word is reversed (§4.2). Slot file bases: slot0 `0x08`, slot1 `0x88`, slot2 `0x108`; slot rows give slot0 file offset (add `0x80`/`0x100` for slots 1/2 where applicable).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 1 | u8 marker | `G+7` | `0x08000388` | `0x080007bc` | `03` / `03` | CONFIRMED_VERIFIED | Constant `0x03` init; load rejects unless `==3`. |
| `0x01` | 1 | u8 | `G+6` | `0x08000388` | `0x0800083c` | `00` / `00` | CONFIRMED_STATIC | Current-slot index (init 0); used as `slot*0x80` selector. |
| `0x02` | 1 | u8 | `G+5` | `0x08000388` | `0x080008c0`, `0x080009c8` | `01` / `01` | CONFIRMED_STATIC | Init 1; passed to `FUN_0825b3f0` at boot. Meaning unknown. |
| `0x03` | 1 | u8 | `G+4` | `0x08000388` | `0x080008a8`, `0x080009c8` | `30` / `30` | CONFIRMED_STATIC | Init `0x30`; passed to `FUN_0828cf80`. Meaning unknown. |
| `0x04` | 1 | u8 | `G+3` | `0x08000388` | `0x08000890`, `0x080009c8` | `20` / `20` | CONFIRMED_STATIC | Init `0x20`; passed to `FUN_0828cc20`. Meaning unknown. |
| `0x05` | 1 | u8 flag | `G+2` | `0x08000388`, `0x08000874` | `0x08000884` | `00` / `01` | CONFIRMED_VERIFIED | Init 0; `FUN_08000874` writes constant 1 when `G+1` changes. Only mutated byte (PACKET probe `0x5`). |
| `0x06` | 1 | u8 index 0..2 | `G+1` | `0x08000388`, `0x08000874` | `0x08000850`, `0x0800085c`, `0x080009c8`, `0x08244d08` | `00` / `00` | CONFIRMED_STATIC | Selection index; indexes pointer table in `FUN_080009c8`; compared to 0..2 in `FUN_08244d08`. Exact meaning unproven. |
| `0x07` | 1 | u8 checksum | `G+0` | `0x08000770` | `0x080007bc` | `AB` / `AA` | CONFIRMED_VERIFIED | `~(sum G+1..G+7)&0xFF`; recomputed on header save (§4.3). |
| `0x0D` (+`0x80`/`0x100`) | 1 | u8 valid marker | `S+2` | `0x0800030c` | `0x08000240` | `01` all slots | CONFIRMED_VERIFIED | Init 1; load requires `==1` else slot re-init. |
| `0x0E` (slot-rel.) | 1 | u8 | `S+1` | `0x0800030c` | — | `FF` all slots | CONFIRMED_STATIC | Init `0xFF`. Meaning unknown. |
| `0x0F` (slot-rel. file `0x0F/0x8F/0x10F`) | 1 | u8 checksum | `S+0` | `0x08000240` | `0x08000240` | `FE` all slots | CONFIRMED_VERIFIED | `~(sum S+1..S+127)&0xFF` (§4.3). |
| slot `+0x0C` RAM (`~0x13` file, permuted) | 4 | u32_le | `S+0x0C` | `0x0800030c` (mask) | `0x0800083c` | `0` | HYPOTHESIS | First record word of current slot returned by `FUN_0800083c`. |
| slot `S+0x0C..0x5F` | 84 | bytes (21×4 records) | `S+0x0C` | `0x0800030c` (init mask only) | — | all `00` (empty) | HYPOTHESIS | Init masks `rec+0 &=0xF0`, `rec+1 &=0x80`. No gameplay writer in corpus; semantics unknown. |
| slot `S+0x08` (file slot base `+0x0F` byte) | 4 | u32_le | `S+8` | `0x0800030c` | — | `1` (RAM frame) | CONFIRMED_STATIC | Init `u32=1`. Meaning unknown. |
| slot `S+0x60..0x7F` | 32 | bytes | `S+0x60` | `0x0800030c` (zero-fill) | — | all `00` | UNKNOWN | Covered by checksum; never written by traced code. |
| `0x188–0x1FF` | 120 | bytes (erased) | — (none) | — | — | all `FF` | CONFIRMED_VERIFIED | Never written; geometry ends at `0x188`. |

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` states ship in this corpus (`states/` is empty), so each test is: edit `.sav`, cold-boot, observe title/menu + RAM (global/slot struct after `FUN_080006f4`), and diff the rewritten `.sav`. Checksum repair means restoring the `sum==0xFF` invariant (global: adjust file `0x07`; slots: recompute `~(sum of reversed-frame S+1..S+127)` into file `slot_base+7`).

| # | File offset(s) | Mutation | Checksum repair | Predicted observable effect |
|---|---|---|---|---|
| 1 | `0x05` | Flip `G+2` without repair | No | Header invalid → defaults rebuilt, EEPROM rewritten. Already corroborated by PACKET probe at `0x5`. |
| 2 | `0x05` | Set `G+2=0x02` | Yes (`0x07 -= 2`) | If header loads, `G+2` is a flag/counter value, not strict `==1`; watch RAM `G+2` and `FUN_08000884` consumers. Distinguishes flag vs counter. |
| 3 | `0x00` | Marker `0x03→0x04` | Yes | Header rejected despite valid checksum → defaults rebuilt. Proves marker independently enforced. |
| 4 | `0x06` | `G+1 = 0x01`, then `0x02` | Yes each time | Different `FUN_080009c8` table entry at boot (UI/language/settings delta); selection UI in `FUN_08244d08` follows. Identifies `G+1` semantics. |
| 5 | `0x03`/`0x04`/`0x02` | Change `G+4`/`G+3`/`G+5` singly (`0x30→0x31`, etc.) | Yes each time | Isolate which boot consumer (`FUN_0828cf80`/`0828cc20`/`0825b3f0`) changes behavior; map the three unknown globals. |
| 6 | `0x0D` | Clear slot0 valid marker `01→00` | Yes (slot0, file `0x0F`) | Slot0 re-initialized on load despite valid checksum; slots 1/2 untouched. Proves marker enforcement + slot independence. |
| 7 | `0x8F` | Corrupt slot1 checksum `+1` | No | Only slot1 re-initialized; global + slots 0/2 preserved. Proves no backup/mirror fallback. |
| 8 | `0x17` | Slot0 `S+8` byte `01→02` | Yes (slot0) | Loads (data) vs re-inits/changes behavior (structural). Constrains `u32@S+8` meaning. |
| 9 | record area (word-permuted `S+0x0C`) | Set record0 byte to `0x10`/`0x80` patterns | Yes (slot0) | Any progress/level UI change maps first record semantics; no change suggests records are progress-gated elsewhere. |
| 10 | `0x188` | Write `0x00` in erased tail | No (none exists) | Predicted: no observable change. Any change falsifies the `0x188` geometry. |

### Open questions

- Gameplay progress flush (RAM slot → EEPROM outside init/repair) and record writers at `S+0x0C` are absent from the trace corpus; a progressed save or fuller trace is required.
- Exact semantics of `G+1` (selection), `G+3=0x20`, `G+4=0x30`, `G+5=1`, `S+1=0xFF`, `u32@S+8=1`, and whether `G+2` is flag vs counter.
- Who flushes the global header after `FUN_08000874` mutates RAM (`FUN_08000770` is only called from `FUN_080007bc` in corpus), and who calls `FUN_080006f4`.
- Absolute EWRAM addresses of `G`/`S` structs (unresolved `_DAT_` literals) and EEPROM descriptor literals (word count / address bits).
