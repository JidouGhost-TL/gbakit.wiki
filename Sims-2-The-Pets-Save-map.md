> **[← Back to Sims 2, The - Pets](Sims-2-The-Pets)** · **[Save Data Index](Save-Data)** · Release Key: `B4OX-r0-ff7ba5c9a372373c` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sims-2-the-pets/sims-2-the-pets.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sims-2-the-pets/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — Sims 2, The - Pets (Europe) (En,Fr,De,Es,It,Nl)

Release key: `B4OX-r0-ff7ba5c9a372373c` · Game code: `B4OX` · ROM SHA-256: `ff7ba5c9a372373cf2c223fb87b00ddb8d1f3914a077c96076db1f594e4c0d9f`

Clean-room corpus used: `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav` (65536 bytes each), `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (275 functions), `ghidra/save_related_functions.c` (6 MMIO seeds, 9 functions), `ghidra/callgraph.json`, plus standard GBA hardware addresses from the packet (flash/SRAM window `0x0E000000`, EWRAM `0x02000000`). No third-party game-specific source was used. `states/` is empty (0 save states).

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven by both decompiled code and `.sav` bytes (`CONFIRMED_VERIFIED`):

- The active save is a single contiguous 15768-byte (`0x3D98`) image at flash offset 0: a 24-byte (`0x18`) global header followed by four independent 3936-byte (`0xF60`) slots. The rest of the 64 KiB flash (`0x3D98..0xFFFF`) is erased `0xFF` in both samples.
- Integrity is a plain 16-bit byte sum (`sum16`). `FUN_08054f18` at `0x08054f18` sums unsigned bytes modulo 65536. It protects the 24-byte header (stored at header `+0x00`, recomputed by `FUN_08054f6c` at `0x08054f6c`) and each 3936-byte slot separately (stored at header `+0x02 + i*2`, computed by `FUN_08054f44` at `0x08054f44`). Python recomputation matches every stored value in both files — all 2 header checksums and all 8 slot checksums (Section 4).
- The load-checked magic is the 4-byte ASCII `A2M7` at header offset `0x0A` (written by `FUN_08054f88` at `0x08054f88`, compared by `FUN_08054ec8` at `0x08054ec8`). The string `WAFFY` at slot `+0x5A0` is a default name string written by `FUN_08054a8c` at `0x08054a8c`, not a load-checked magic.
- Default slot contents are fully reconstructed for the nonzero fields: `0x640` (1600) at slot `+0x0C`, slot index at `+0x10`, `WAFFY` at `+0x5A0`, a 20-bit bitfield at `+0xF0C` (`46 3F F0 E2 C2`), and `0xFF` sentinel bytes at stride 4 from slot `+0xF4F`. The bitfield byte encoding was independently reconstructed in Python from the 20 `FUN_080356d8` call sites and matches exactly.
- The only difference between the two captures is 3 bytes: header byte `+0x13` (`0x00 -> 0xAB`) and the resulting header checksum (`0x067B -> 0x0726`, delta exactly `+0xAB`). This matches the packet cold-reload probe: mutating offset `0x0` breaks integrity and the game reverts to blank and rewrites the save.

Static-only (`CONFIRMED_STATIC`, code read but no differing `.sav` sample to exercise it):

- The full writer/reader architecture: boot load at `FUN_08054e50` (`0x08054e50`), blank reset at `FUN_08054fbc` (`0x08054fbc`), header-only flush at `FUN_08054d74` (`0x08054d74`), sector-buffered flash read/write at `FUN_08058bc4`/`FUN_08058cd4` (`0x08058bc4`/`0x08058cd4`), and the AgbFlash-style driver cluster at `0x0806dcb0..0x0806e3b8`.

Open (`HYPOTHESIS` / `UNKNOWN`):

- The absolute RAM mirror address. Every `_DAT_080xxxxx` literal in `ghidra/decompiled.c` is named by its literal-pool address; its value is not present in the corpus. `ram_addr` is therefore `null` in `save-format.json`. Only the layout (header at buffer start, slot *i* at `+0x18 + i*0xF60`) and the slot-0-relative pointer (`_DAT_08055010`, header at slot0 `-0x18`) are known.
- The meaning and writer of header byte `+0x13`, the upstream trigger of `FUN_08054d74`, and any gameplay (non-reset) slot writer. No textual or callgraph caller exists for them; entry is through an unrecovered jumptable.
- Most slot payload bytes are zero in both near-blank samples and remain unmapped.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | Flash 512K (`flash512`) | Packet observed media; `FUN_0806dcb0` at `0x0806dcb0` issues the flash ID unlock (`0xAA`/`0x55`/`0x90`, reset `0xF0`) in the `0x0E000000` window and `FUN_0806e18c` at `0x0806e18c` matches the ID against a chip table. No EEPROM DMA3 (`0x040000D4`) or SRAM byte-copy save path was found. |
| Total size | 65536 bytes (64 KiB) | Both `.sav` files are 65536 bytes. |
| SDK tags | None | Packet: `none detected`. No SDK tag string occurs in the save path. |
| Fill byte | `0xFF` | `0x3D98..0xFFFF` is uniformly `0xFF` in both files (verified in Python). |
| Active range | `0x0000..0x3D98` (15768 bytes) | Non-`0xFF` extent in both files; geometry `0x18 + 4*0xF60 = 0x3D98` exactly. |
| Global header | Offset 0, size `0x18` | `FUN_08054f88` memsets `0x18` bytes; `FUN_08054f6c` sums `0x18` bytes; `FUN_08054d74` writes `0x18` bytes. |
| Slots | 4 slots, offset `0x18 + i*0xF60`, size `0xF60` (3936) each | `FUN_08054f44` sums `0xF60` bytes per slot; `FUN_08054fbc` loop `uVar3 * 0xf60 + base` for `uVar3 < 4`; files are byte-identical across slots except the index field. |
| Mirroring / redundancy | None found | Slots are independent, not copies: each has its own checksum in the header and its own index. There is no primary/backup pair, no duplicate header, and no mirrored region. |
| Generation / sequence counters | None found | No monotonic counter exists in the header or slots. The slot `+0x10` field is the slot index (0,1,2,3), not a generation. Header byte `+0x13` changed `0x00 -> 0xAB` (delta `+0xAB`, not `+1`), so it is not proven to be a counter. |
| Selection rule | All-or-nothing validation | `FUN_08054e50` validates the header magic, the header checksum, then every slot checksum in order. Any failure (or flash identify/read failure) calls `FUN_08054fbc`, which re-initialises the header and all 4 slots to defaults and rewrites the whole image. There is no per-slot fallback or newest-wins selection. |

Slot geometry in the file (verified in both samples):

| Region | File offset | Size |
|---|---|---|
| Global header | `0x0000` | `0x18` |
| Slot 0 | `0x0018` | `0xF60` |
| Slot 1 | `0x0F78` | `0xF60` |
| Slot 2 | `0x1ED8` | `0xF60` |
| Slot 3 | `0x2E38` | `0xF60` |
| Unused (erased) | `0x3D98` | `0xC268` (`0xFF`) |

The RAM mirror has the same layout: `FUN_08054fbc` writes from `slot0_RAM - 0x18` (the header) and `FUN_08054e50` reads into the same buffer, so the in-RAM struct at `0x02xxxxxx`/`0x03xxxxxx` (absolute address unresolved) is a byte-for-byte image of the file's first `0x3D98` bytes. There is no separate serialisation format.

## 3. Save Writer, Reader & Caller-Chain Architecture

How callers were mapped: every function was located by exhaustive textual search of `ghidra/decompiled.c` for both `FUN_080xxxxx` definitions and `func_0x080xxxxx` call sites (Ghidra emits the latter for calls through recovered thunks), then cross-checked against `ghidra/callgraph.json`. The callgraph is incomplete for this cluster — for example it lists `FUN_08058bc4` at `0x08058bc4` with no callees beyond `FUN_08055794`/`FUN_08055870`, and `FUN_08054f6c` with only `FUN_08054fbc` as caller, while the text shows the additional `func_0x08054f6c()` call in `FUN_08054d74`. Textual call sites are therefore treated as authoritative and callgraph disagreements are noted per function. Calls that end in `(*UNRECOVERED_JUMPTABLE)` are indirect entries whose targets the corpus does not resolve; functions with no textual or callgraph caller are reported as jumptable entries, not invented callers.

### 3.1 Low-level hardware I/O driver (flash, `0x0E000000` window)

| Addr | Role | Evidence |
|---|---|---|
| `FUN_0806dcb0` at `0x0806dcb0` | Identify flash | Copies a relocatable stub via `FUN_0806dea0`, writes `0xAA` to the first unlock address, `0x55` to the second, `0x90` to the first (autoselect), reads two ID bytes through the `FUN_0806e610` stub (one at a table address, one at `0x0E000000`), then writes `0xF0` twice (reset) and returns `(id1 & 0xFF) << 8 \| id2 & 0xFF`. The exact `_DAT_` unlock addresses are unresolved, but the `0xAA/0x55/0x90/0xF0` sequence at `0x0E000000` is the standard Flash 512K/1M command set named in the packet. |
| `FUN_0806e18c` at `0x0806e18c` | Install chip descriptor | Sets WAITCNT-style flags (`& mask \| 3`), calls `FUN_0806dcb0`, walks a chip table comparing the returned ID to the short at entry `+0x28`, and on match copies the entry's fields (`+0x00,+0x04,+0x08,+0x0C,+0x10,+0x14` pointer) into the driver globals. Returns 0 on match, 1 on default. |
| `FUN_08058b78` at `0x08058b78` | Game-side flash init | Calls `FUN_0806e18c`; on success compares the descriptor short at `+0x14` against 5 table shorts and calls `FUN_0806dd74(1, out)` (mode/bank setter at `0x0806dd74`) for the matching type. Returns 0 on success, 1 otherwise. Sole caller: `FUN_08054e50`. |
| `FUN_0806dea0` at `0x0806dea0` | Relocate polling stub | Copies a `_DAT_`-bounded code range to `param + 1` and stores the destination. Called by `FUN_0806dcb0` and `FUN_0806e31c` before flash operations so polling does not execute from the flash being accessed. |
| `FUN_0806e31c` at `0x0806e31c` | Erase sector | For sector `< 0x10`: unlock `0xAA/0x55/0x80/0xAA/0x55`, write `0x30` at `(sector << descriptor_shift) + 0x0E000000`, relocate stub via `FUN_0806dea0`, wait through the `FUN_0806e608` stub. No traced caller (jumptable/driver-internal). |
| `FUN_0806e3b8` at `0x0806e3b8` | Program byte | Unlock `0xAA/0x55/0xA0`, copies `*param_1` to `*param_2`, waits/verifies through `FUN_0806e608`. No traced caller. |
| `FUN_0806df04` at `0x0806df04` | Sector core A | If chip size is `0x20000` (Flash 1M), bank-switches via `func_0x0806dc8c((addr>>4)&0xFF)` and masks the sector to `0xF`; builds a stack stub copy, then calls the `FUN_0806e608` stub with `flash_addr = (sector << shift) + offset + 0x0E000000`. Called only by `FUN_08058e0c`. |
| `FUN_0806e068` at `0x0806e068` | Sector core B | Same shape as `FUN_0806df04` with a different stub argument order. Called only by `FUN_08058e0c` in a 3-attempt loop. The read/program/verify split between `FUN_0806df04` and `FUN_0806e068` lives inside the unrecovered `FUN_0806e608` stub, so the exact division is `CONFIRMED_STATIC` for call position and `HYPOTHESIS` for core semantics. |
| `FUN_0806dfd0` at `0x0806dfd0` | Program sector core | Same bank-switch/stack-stub shape; passes the RAM buffer and computed `0x0E000000` address to the `FUN_0806e608` stub. Called only by `FUN_0806e100`. |
| `FUN_0806e100` at `0x0806e100` | Program sector with retry | Up to 3 attempts: `FUN_0806e604` verify stub, then `FUN_0806dfd0`; breaks when both return 0. Called only by `FUN_08058e68`. |
| `FUN_0806e5fc` / `FUN_0806e600` / `FUN_0806e604` / `FUN_0806e608` / `FUN_0806e60c` / `FUN_0806e610` at `0x0806e5fc..0x0806e610` | Unrecovered stubs | Single indirect jumps. `FUN_0806e608` is the relocated flash wait/program loop, `FUN_0806e610` is a byte read, `FUN_0806e604` is a verify entry. Their bodies are not in the corpus. |
| `FUN_0806f034` at `0x0806f034`, `FUN_0806f0ac` at `0x0806f0ac`, `FUN_0806ea6c` at `0x0806ea6c` | Division/modulo helpers | Software divide/modulo used by `FUN_08058bc4`/`FUN_08058cd4`/`FUN_08058e0c` to split a flash offset into sector + intra-sector offset. Not save-specific. |

### 3.2 Sector-buffered transport (game flash abstraction)

| Addr | Role | Behaviour |
|---|---|---|
| `FUN_08055794` at `0x08055794` / `FUN_08055870` at `0x08055870` | EWRAM alloc/free | Heap over `0x02000000`-based addresses (pointers stored as `(addr>>2)` with `+0x2000000` reconstruction). Used to allocate the temporary sector buffer; not part of the on-flash format. |
| `FUN_08058e0c` at `0x08058e0c` | Load sector to buffer | Computes the sector via `FUN_0806f034(offset, sector_size)`, calls `FUN_0806df04`, then retries `FUN_0806e068` up to 3 times until it returns 0. Callers: `FUN_08058bc4`, `FUN_08058cd4`. |
| `FUN_08058e68` at `0x08058e68` | Flush buffer to flash | Calls `FUN_0806e100(sector, buffer)`; on failure invokes the `FUN_0806e600` error stub and retries once. Sole caller: `FUN_08058cd4`. |
| `FUN_08058bc4` at `0x08058bc4` | Read bytes | `Read(RAM_dst, flash_offset, length)`: bounds-checks against the chip size (infinite loop on overflow — a trap, not error handling), then per sector loads the sector buffer (`FUN_08058e0c`) and byte-copies the requested slice into RAM. Sole save caller: `FUN_08054e50` at flash offset 0. |
| `FUN_08058cd4` at `0x08058cd4` | Write bytes | `Write(RAM_src, flash_offset, length)`: per sector, loads the sector (`FUN_08058e0c`), byte-copies RAM into the buffer (read-modify-write, so bytes outside the written range in the same sector are preserved), then flushes (`FUN_08058e68`). Save callers: `FUN_08054d74` (24 bytes at offset 0) and `FUN_08054fbc` (whole image at offset 0). |

### 3.3 Serialisation, checksums and save-manager functions

There is no separate serialiser: the RAM buffer is the file image. The save manager at `0x08054a60..0x08054fbc` only initialises defaults, checksums, validates and flushes.

| Addr | Role | Behaviour and RAM fields mutated |
|---|---|---|
| `FUN_08054f18` at `0x08054f18` | Checksum | `s = 0; for (i = 0; i < (len & 0xFFFF); i++) s = (s + (u8)buf[i]) & 0xFFFF; return (s16)s;` Callers (textual): `FUN_08054e50`, `FUN_08054ec8`, `FUN_08054f44`, `FUN_08054f6c`. |
| `FUN_08054f44` at `0x08054f44` | Slot checksum store | `*(u16*)(header + 2 + (index & 0xFF)*2) = FUN_08054f18(slot, 0xF60)`. Sole caller: `FUN_08054fbc`. |
| `FUN_08054f6c` at `0x08054f6c` | Header checksum store | `*header = 0; *header = FUN_08054f18(header, 0x18)`. Callers: `FUN_08054d74` (textual `func_`), `FUN_08054fbc`. |
| `FUN_08054f88` at `0x08054f88` | Header init | `memset(header, 0, 0x18)` via `FUN_0806dbfc`; `memcpy(header+0x0A, expected_magic, 4)` via `FUN_0806db98` (writes `A2M7`); `header[0x11] = header[0x12] = 0xFF`. Leaves `+0x13` and `+0x14..0x17` zero. Sole caller: `FUN_08054fbc`. |
| `FUN_08054a8c` at `0x08054a8c` | Default slot init | Mutates one slot in RAM: `memset` slot and a second buffer; `slot[+0x10] = index` (the `param_2` byte, stored as u32); `*(u32*)(slot+0x04) = 0`; `*(u32*)(slot+0x0C) = 0x640`; calls `FUN_080171b8(0,9,0)`/`FUN_080171a4` (time-style init, not save I/O); sets 20 bits through `FUN_080356d8` on the bitfield at slot `+0xF0C` (indices 10,11,12,13,2,6,1,20,21,22,25,29,23,30,31,8,9,33,38,39 in call order); writes `0xFF` at slot `+base + i*4` for `i<4` (base inferred as `+0xF4F` from the `.sav`); zeroes `0x47` u32s at an unresolved slot offset; writes `W`,`A`,`F`,`F`,`Y` at slot `+0x5A0..+0x5A4`. Callers: `FUN_08054a60` (slot pointer from `_DAT_08054a74`, index 0) and `FUN_08054fbc` (each slot, index = loop counter). |
| `FUN_080356d8` at `0x080356d8` | Set bit | `byte_at(ptr + (i>>3)) \|= 1 << (i & 7)`. Only save caller: `FUN_08054a8c`. |
| `FUN_08054ec8` at `0x08054ec8` | Header verify | Returns 1 on mismatch: compares 4 bytes at `header+0x0A` against an expected 4-byte source (`A2M7`), then saves `*header`, zeroes it, recomputes `FUN_08054f18(header, 0x18)` and compares. Sole caller: `FUN_08054e50`. |
| `FUN_08054e50` at `0x08054e50` | Load + validate | If `FUN_08058b78()` fails, or `FUN_08058bc4(header_RAM, 0, length)` fails, or `FUN_08054ec8()` reports mismatch, calls `FUN_08054fbc`. Otherwise loops `i = 0..3`: `psVar3` starts at `header + 0x18` (slot 0) and advances `0x7B0` shorts (`0xF60` bytes); the stored-checksum pointer is pre-incremented in the loop condition, so slot *i* is compared against `*(u16*)(header + 2 + i*2)`; any mismatch calls `FUN_08054fbc` and breaks. Caller: `FUN_08054a60` (textual `func_`). The read length and slot-check length are unresolved `_DAT_`/`uRam` literals; `0x3D98`/`0xF60` are inferred from `FUN_08054f44` and the file geometry. |
| `FUN_08054fbc` at `0x08054fbc` | Blank reset + full write | `FUN_08054f88()`; for `i = 0..3`: `memset(slot_i, 0, 0xF60)`, `FUN_08054a8c(slot_i, i)`, `FUN_08054f44(i, slot_i)`; then `FUN_08054f6c()`; then `FUN_08058cd4(header_RAM, 0, length)` with `header_RAM = slot0_RAM - 0x18`. Callers: `FUN_08054e50` (two sites). |
| `FUN_08054d74` at `0x08054d74` | Header-only flush | `FUN_08054f6c()` then `FUN_08058cd4(header_RAM, 0, 0x18)` and returns whether the write returned 0. **No caller** was found by textual search or in `callgraph.json`; it is a jumptable/function-pointer entry. This is the only 24-byte write in the corpus and is the natural flush for a header-only mutation such as the observed `+0x13` change. |
| `FUN_08054a60` at `0x08054a60` | Boot save entry | `FUN_08054a8c(slot_buffer, 0)` (pre-defaults slot RAM), then `FUN_08054e50()` (load/validate, overwriting RAM on success). Sole caller: `FUN_0805b0d0`. |
| `FUN_0805b0d0` at `0x0805b0d0` | Boot init sequence | Calls `FUN_08054a60()` at `decompiled.c:5348` among roughly 25 subsystem init calls. No caller in the corpus (top-level init). |
| `FUN_0806db98` at `0x0806db98` / `FUN_0806dbfc` at `0x0806dbfc` | memcpy / memset | Word-optimised copy and byte-replicated fill. Save callers as listed under `FUN_08054f88`/`FUN_08054a8c`/`FUN_08054fbc`; many non-save callers exist. |

### 3.4 Caller chains (summary)

1. Boot/load: `FUN_0805b0d0` → `FUN_08054a60` → `FUN_08054a8c` (default slot RAM) + `FUN_08054e50` → `FUN_08058b78` → `FUN_0806e18c` → `FUN_0806dcb0`; read via `FUN_08058bc4` → `FUN_08058e0c` → `FUN_0806df04`/`FUN_0806e068`; validate via `FUN_08054ec8` + per-slot `FUN_08054f18`.
2. Blank reset (any load failure): `FUN_08054e50` → `FUN_08054fbc` → `FUN_08054f88` + 4× (`memset`, `FUN_08054a8c`, `FUN_08054f44`) → `FUN_08054f6c` → `FUN_08058cd4` → `FUN_08058e0c` + `FUN_08058e68` → `FUN_0806e100` → `FUN_0806dfd0`.
3. Header-only flush (trigger unknown): unknown jumptable entry → `FUN_08054d74` → `FUN_08054f6c` → `FUN_08058cd4` (24 bytes). Before this flush, the unknown caller must have mutated the RAM header (the observed case: byte `+0x13`); `FUN_08054f6c` then repairs the checksum at `+0x00`. No slot bytes are touched by this chain, matching the cap-00 → cap-01 diff exactly.
4. No gameplay slot-flush chain exists in the traced corpus: the only `FUN_08058cd4` call sites are `FUN_08054d74` (header) and `FUN_08054fbc` (full reset). A normal in-game slot save either goes through an untraced jumptable path or reuses the full-image write; this is an open question, not a gap filled by invention.



## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signatures

| Offset | Bytes | Meaning | Code proof | `.sav` proof |
|---|---|---|---|---|
| Header `0x0A` (file `0x0A`) | `41 32 4D 37` = `A2M7` | Load-checked magic | `FUN_08054f88` at `0x08054f88` copies 4 bytes to `header+0x0A` from the expected source; `FUN_08054ec8` at `0x08054ec8` compares `header+0x0A..0x0D` byte-by-byte against the same source and fails validation on any difference | `A2M7` at `0x0A` in both files (only occurrence) |
| Slot `+0x5A0` (file `0x5B8 + i*0xF60`) | `57 41 46 46 59` = `WAFFY` | Default name string, **not** a load magic | `FUN_08054a8c` at `0x08054a8c` writes `0x57,0x41,0x46,0x46,0x59` byte-by-byte at `+0x5A0..+0x5A4`. No comparison against `WAFFY` exists in the loader | `WAFFY` followed by `0x00` at slot `+0x5A0` in all 4 slots in both files (4 occurrences per file) |

### 4.2 Checksum algorithm (exact)

One primitive protects everything, `FUN_08054f18` at `0x08054f18` (`ghidra/decompiled.c:1678-1697`):

```c
short FUN_08054f18(int buf, uint len) {
    short s = 0; uint i = 0;
    if ((len & 0xffff) != 0)
        do { s = s + (ushort)*(byte *)(buf + i); i = (i + 1) & 0xffff; }
        while (i < (len & 0xffff));
    return s;
}
```

- Algorithm class: `sum16` — sum of unsigned bytes, modulo 65536. No seed, no complement, no XOR, no CRC, no word-wise addition. The stored field is the low 16 bits, written little-endian.
- Header instance: `FUN_08054f6c` at `0x08054f6c` zeroes the stored field first (`*hdr = 0`), then stores `FUN_08054f18(hdr, 0x18)`. Covered range is therefore header bytes `[0x00, 0x18)` with bytes `0x00..0x01` taken as zero — equivalently the sum of header bytes `0x02..0x17`. Stored at file offset `0x00`, size 2.
- Slot instance: `FUN_08054f44` at `0x08054f44` stores `FUN_08054f18(slot, 0xF60)` at `header + 2 + index*2`. Covered range is the whole 3936-byte slot. Stored at file offsets `0x02, 0x04, 0x06, 0x08` for slots 0..3 (contiguous 8-byte array at header `+0x02`). Because the header checksum covers the slot-checksum array, any slot repair must also repair the header checksum (order in `FUN_08054fbc`: slots first via `FUN_08054f44`, header last via `FUN_08054f6c`).
- Verification on load: `FUN_08054ec8` recomputes the header sum the same way (save stored value, zero, recompute, compare) and `FUN_08054e50` recomputes each slot sum and compares against `header+2+i*2`.

A brute-force search over all contiguous byte intervals in the active save also independently located the header checksum: the only interval family matching both files is `[0x02, 0x14)` up to trailing zero bytes `[0x02, 0x24)`, which is exactly the code-covered `[0x00,0x18)` with the field zeroed — the code and the bytes agree, and zero padding is the only ambiguity.

### 4.3 Python verification output (actual run against `saves/`)

Script: `sum16(d,a,b) = sum(d[a:b]) & 0xFFFF`, header computed with bytes 0..1 zeroed, slots computed over their full `0xF60`. Output:

```text
== saves/cap-00-future-0.sav sha256=394efff74340ae752d75a946bb3a76fc1738ef1c165884b7ced5f55fa16f4e39
 size=65536 active_end=0x3D98 tail_all_FF=True
 header stored=0x067B computed(sum16 hdr[0:0x18],ck=0)=0x067B match=True
 header bytes: cksum=7b06 slotcks=['0x8d8', '0x8d9', '0x8da', '0x8db'] magic=b'A2M7' f10=00 ff ff 00 reserved=0000/00000000
 slot0 @0x0018 stored=0x08D8 computed=0x08D8 match=True f@0x0C=0x0640(1600) idx@0x10=0 name=b'WAFFY\x00\x00\x00' bits=463ff0e2c2 bits_match_356d8=True FFstride=[255, 255, 255, 255]
 slot1 @0x0F78 stored=0x08D9 computed=0x08D9 match=True f@0x0C=0x0640(1600) idx@0x10=1 name=b'WAFFY\x00\x00\x00' bits=463ff0e2c2 bits_match_356d8=True FFstride=[255, 255, 255, 255]
 slot2 @0x1ED8 stored=0x08DA computed=0x08DA match=True f@0x0C=0x0640(1600) idx@0x10=2 name=b'WAFFY\x00\x00\x00' bits=463ff0e2c2 bits_match_356d8=True FFstride=[255, 255, 255, 255]
 slot3 @0x2E38 stored=0x08DB computed=0x08DB match=True f@0x0C=0x0640(1600) idx@0x10=3 name=b'WAFFY\x00\x00\x00' bits=463ff0e2c2 bits_match_356d8=True FFstride=[255, 255, 255, 255]
== saves/cap-01-future-1.sav sha256=ab3413b53d2895e4cae8977c8b8be78e958195a270441a2cc9b0117d68c03d20
 size=65536 active_end=0x3D98 tail_all_FF=True
 header stored=0x0726 computed(sum16 hdr[0:0x18],ck=0)=0x0726 match=True
 header bytes: cksum=2607 slotcks=['0x8d8', '0x8d9', '0x8da', '0x8db'] magic=b'A2M7' f10=00 ff ff ab reserved=0000/00000000
 slot0 @0x0018 stored=0x08D8 computed=0x08D8 match=True f@0x0C=0x0640(1600) idx@0x10=0 name=b'WAFFY\x00\x00\x00' bits=463ff0e2c2 bits_match_356d8=True FFstride=[255, 255, 255, 255]
 slot1 @0x0F78 stored=0x08D9 computed=0x08D9 match=True f@0x0C=0x0640(1600) idx@0x10=1 name=b'WAFFY\x00\x00\x00' bits=463ff0e2c2 bits_match_356d8=True FFstride=[255, 255, 255, 255]
 slot2 @0x1ED8 stored=0x08DA computed=0x08DA match=True f@0x0C=0x0640(1600) idx@0x10=2 name=b'WAFFY\x00\x00\x00' bits=463ff0e2c2 bits_match_356d8=True FFstride=[255, 255, 255, 255]
 slot3 @0x2E38 stored=0x08DB computed=0x08DB match=True f@0x0C=0x0640(1600) idx@0x10=3 name=b'WAFFY\x00\x00\x00' bits=463ff0e2c2 bits_match_356d8=True FFstride=[255, 255, 255, 255]
```

Differential check: `0x0726 - 0x067B = 0xAB`, exactly the delta of the single changed covered byte at `0x13` (`0x00 -> 0xAB`). All other covered bytes are identical between the files, so the two captures cross-verify the formula, the covered range (must include `0x13` and the slot region is excluded from the header sum), and the additive nature of the checksum. Slot sums differ by exactly the slot index (2264, 2265, 2266, 2267), confirming the slots are otherwise byte-identical.

## 5. Complete Field Map Table

RAM Mirror Addr is `null` (shown as `—`) for every field: the absolute save-buffer address is not recoverable from the corpus (Section 1). Offsets below are file offsets; slot fields are given for slot 0 and slot *i* adds `i*0xF60`. "Writers/Callers" lists the function that writes the field and, where different, its traced caller.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` | 2 | u16_le | — | `FUN_08054f6c` at `0x08054f6c` (callers `FUN_08054d74`, `FUN_08054fbc`) | `FUN_08054ec8` at `0x08054ec8` | cap-00 `0x067B`, cap-01 `0x0726` | CONFIRMED_VERIFIED | Zeroed, then `sum16(header,0x18)` stored before each flush. Python matches both files. |
| `0x0002` | 8 | u16_le ×4 | — | `FUN_08054f44` at `0x08054f44` (caller `FUN_08054fbc`) | `FUN_08054e50` at `0x08054e50` | `0x08D8, 0x08D9, 0x08DA, 0x08DB` in both files | CONFIRMED_VERIFIED | `header+2+i*2 = sum16(slot_i, 0xF60)`. All 8 stored values match Python. |
| `0x000A` | 4 | ascii | — | `FUN_08054f88` at `0x08054f88` (memcpy) | `FUN_08054ec8` at `0x08054ec8` | `A2M7` in both files | CONFIRMED_VERIFIED | Written at header init; byte-compared on load. |
| `0x000E` | 2 | u16_le | — | `FUN_08054f88` (memset) | — | `0x0000` in both files | CONFIRMED_STATIC | Zeroed at header init; no other traced writer. Reserved. |
| `0x0010` | 1 | u8 | — | `FUN_08054f88` (memset) | — | `0x00` in both files | UNKNOWN | Zero in both samples. Grouping with `0x11..0x13` as a u32 is possible but unproven. |
| `0x0011` | 1 | u8 | — | `FUN_08054f88` (explicit `= 0xFF`) | — | `0xFF` in both files | CONFIRMED_STATIC | Set after memset (`header[0x11]=0xFF`). Inside the header, so not flash fill. Sentinel semantics unknown. |
| `0x0012` | 1 | u8 | — | `FUN_08054f88` (explicit `= 0xFF`) | — | `0xFF` in both files | CONFIRMED_STATIC | As `0x0011`. |
| `0x0013` | 1 | u8 | — | Unknown upstream writer via `FUN_08054d74` flush (inferred) | Via header checksum in `FUN_08054ec8` | cap-00 `0x00`, cap-01 `0xAB` | HYPOTHESIS | Sole gameplay diff. Mutated in RAM, checksum recomputed by `FUN_08054f6c`, header flushed. Meaning unknown; not a +1 counter. |
| `0x0014` | 4 | bytes | — | `FUN_08054f88` (memset) | — | `00 00 00 00` in both files | CONFIRMED_STATIC | Reserved tail of the 24-byte header. |

Slot template (slot 0 offsets; slot *i* at `+i*0xF60`):

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0018` (slot `+0x00`) | 12 | bytes | — | `FUN_08054fbc`/`FUN_08054a8c` memset | Via slot checksum | All `0x00`, all slots, both files | UNKNOWN | Zeroed region; sub-fields unmapped. |
| `0x0024` (slot `+0x0C`) | 4 | u32_le | — | `FUN_08054a8c` at `0x08054a8c` | Via slot checksum | `0x00000640` (1600), all slots | CONFIRMED_STATIC | `*(u32*)(slot+0x0C) = 0x640` in default init. Semantics unknown. |
| `0x0028` (slot `+0x10`) | 4 | u32_le | — | `FUN_08054a8c` (index arg) | Via slot checksum | 0,1,2,3 by slot position | CONFIRMED_VERIFIED | Reset loop passes loop counter; value equals position in both files. Identity field, not a counter. |
| `0x002C` (slot `+0x14`) | 1420 | bytes | — | memset + default zero loops in `FUN_08054a8c` (unresolved offsets) | Via slot checksum | All `0x00`, all slots | UNKNOWN | Bulk payload; no nonzero byte in either sample. |
| `0x05B8` (slot `+0x5A0`) | 5 | ascii | — | `FUN_08054a8c` (byte writes) | Via slot checksum | `WAFFY` + `0x00` terminator at `+0x5A5`, all slots | CONFIRMED_VERIFIED | Bytes `57 41 46 46 59` written at `+0x5A0..0x5A4`. Buffer length beyond terminator unknown. Default name. |
| `0x05BD` (slot `+0x5A5`) | 2407 | bytes | — | — | Via slot checksum | All `0x00`, all slots | UNKNOWN | Bulk payload after the name field. |
| `0x0F24` (slot `+0xF0C`) | 5 | bitflags | — | `FUN_08054a8c` via `FUN_080356d8` at `0x080356d8` (20 calls) | Via slot checksum | `46 3F F0 E2 C2`, all slots | CONFIRMED_VERIFIED | Bits 1,2,6,8,9,10,11,12,13,20,21,22,23,25,29,30,31,33,38,39 set; `byte[i>>3] \|= 1<<(i&7)`. Python reconstruction matches exactly. Base `+0xF0C` inferred from the matching bytes (only nonzero candidate). Individual bit meanings unknown. |
| `0x0F29` (slot `+0xF11`) | 62 | bytes | — | — | Via slot checksum | All `0x00`, all slots | UNKNOWN | Gap between bitfield and the stride-4 array. |
| `0x0F67` (slot `+0xF4F`) | 17 | bytes (stride-4 sentinels) | — | `FUN_08054a8c` (`0xFF` loop, `i*4`) | Via slot checksum | `FF` at `+0xF4F,+0xF53,+0xF57,+0xF5B`; other bytes `0x00` | CONFIRMED_VERIFIED | Loop writes `(u8)0xFF` 4 times at stride 4; base `+0xF4F` inferred from sav. Likely 4 records with a sentinel byte; record semantics unknown. |
| `0x3D98` | 47768 | bytes | — | None (erased) | None | All `0xFF` to `0xFFFF`, both files | CONFIRMED_VERIFIED | Never read or written by traced paths. Slots 1–3 start at `0x0F78`, `0x1ED8`, `0x2E38` (stride `0xF60`); active image ends at `0x3D98` = slot 3 end. Control region for fuzzing. |

Notes on confidence: `CONFIRMED_VERIFIED` requires both a code site and a matching `.sav` observation; `CONFIRMED_STATIC` is code-only (the value never varies in the samples); bulk zero regions are `UNKNOWN` even though they are checksum-covered, because no writer or sample variation identifies sub-fields.

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states exist in this workspace (`states/` is empty), so the packet's state-paired reload is replaced with cold `.sav` reload: place a mutated `.sav` next to the ROM in an emulator with Flash 512K save type, boot, and observe (a) whether the save is accepted or reverted to blank, (b) whether the `.sav` file is rewritten on boot/next save, and (c) the in-game value tied to the mutated field. Checksum repair procedure for a mutated covered byte: recompute the slot sum (`sum16` over the slot's `0xF60` bytes) into `header+2+i*2` if a slot byte changed, then recompute the header sum with the checksum field zeroed into `header+0x00`. Mutations that predict "blank reset" are expected to produce the packet probe signature: boot to a blank/new save, visual delta on load, and the `.sav` rewritten to the default image (header checksum `0x067B` pattern, all slots default).

| # | Offset (file) | Mutation | Checksum repair | Predicted observable |
|---|---|---|---|---|
| 1 | `0x0000` (size 1) | `0x7B -> 0x7C`, nothing else | None | Header sum mismatch in `FUN_08054ec8` → `FUN_08054fbc` blank reset; save rewritten. Replicates the packet probe at offset `0x0` (already observed: reverted to blank, rewritten). Control for the harness. |
| 2 | `0x000A` (size 1) | `A -> X` in `A2M7` | Repair header sum at `0x0000` only | Isolates the magic check: valid checksum but bad magic still resets to blank in `FUN_08054ec8`. If it instead loads, the magic compare is not load-critical and Section 4 must be revised. |
| 3 | `0x0002` (size 2) | Stored slot-0 checksum `0x08D8 -> 0x08D9` | Repair header sum at `0x0000` only | Slot-0 recomputed sum (`0x08D8`) != stored → whole-save blank reset (no per-slot recovery). Tests the all-or-nothing selection rule. |
| 4 | `0x0013` (size 1) | `0x00 -> 0xAB` (replay cap-01), then `0x00 -> 0x01` and `0x00 -> 0xFF` variants | Repair header sum | Accepted (cap-01 already proves `0xAB` loads). Compare gameplay/UI/global state across values to identify the field; if `0x01` behaves like a counter step and `0xAB` like a set value, it is a value/seed, not a counter. Watch RAM header byte during play to find its writer. |
| 5 | `0x05B8` (slot 0 `WAFFY`, size 1) | `W -> M` | Repair slot-0 sum at `0x0002`, then header sum | If the name is displayed (pet/Sim/household name), `MAFFY` appears where `WAFFY` was. No reset if repairs are correct; a reset means the slot checksum store location is wrong. |
| 6 | `0x0F24` (slot 0 bitfield, size 1) | `0x46 -> 0x44` (clear bit 1), then single-bit variants for each of the 20 set bits | Repair slot-0 sum, then header sum | One default flag cleared per variant; observe which unlock/feature/state disappears. Maps individual bit meanings. A crash/reset on any variant indicates the bitfield is structural, not flags. |
| 7 | `0x0024` (slot 0 `+0x0C`, size 4) | `0x640 -> 0x641`, then `-> 0x0` | Repair slot-0 sum, then header sum | Tests the constant-1600 field: watch any numeric UI (funds/points/score) tied to slot 0. No change suggests a fixed capacity/length constant rather than a balance. |
| 8 | `0x0028` (slot 0 `+0x10`, size 4) | Index `0 -> 1` (duplicating slot 1) | Repair slot-0 sum, then header sum | If the loader/UI trusts the index, slot identity/order confusion; if position wins, no effect. Distinguishes index-as-identity from index-as-data. |
| 9 | `0x0F67` (slot 0 stride array, size 1) | First `0xFF -> 0x00` | Repair slot-0 sum, then header sum | Tests the 4 sentinel records near slot end: observe the corresponding list/entry becoming present/absent. |
| 10 | `0x3D98` (size 1) | `0xFF -> 0x00` in the unused tail | None | Predicted no effect: never read, never checksummed. Negative control — any effect means the load length exceeds `0x3D98` and the geometry is wrong. |
| 11 | `0x0018` (slot 0 first byte, size 1) | `0x00 -> 0x01` without repair | None (deliberate) | Slot checksum mismatch → blank reset. Confirms slot coverage starts at slot `+0x00`. Pair with a repaired variant (`0x01` + slot/header repair, predicted: loads) to bound the covered range from below. |
| 12 | Whole file | Truncate to `0x3D98` bytes exactly; separately, zero the entire `0x0000..0x3D98` region | None | Truncated file predicted to load identically (tail is fill). Zeroed image predicted to fail magic (`A2M7` absent) → blank reset and rewrite to the 15768-byte default image. |

RAM-side predictions to check while reloading: on a successful load the RAM mirror (header at the save buffer, slot *i* at `+0x18 + i*0xF60`) must equal the file's first `0x3D98` bytes; on any predicted reset the RAM buffer must equal the default image (`FUN_08054f88` header plus 4× `FUN_08054a8c` slots) before the flash rewrite completes. Header byte `+0x13` in RAM is the highest-value watchpoint: whichever code writes it during play is the missing upstream caller of `FUN_08054d74`.

### Open questions carried forward

1. Absolute RAM mirror address (all `ram_addr` are null) — needs one resolved `_DAT_` literal or a RAM watchpoint hit.
2. Semantics and writer of header byte `+0x13`; trigger of `FUN_08054d74`; existence of a gameplay slot-flush outside the traced corpus.
3. Exact bodies of the `FUN_0806e604/0806e608/0806e610` stubs and the chip descriptor's sector size/shift, which set the physical sectoring under `FUN_08058bc4`/`FUN_08058cd4`.
4. Sub-field layout of the zero bulk regions inside each slot (only observable with a non-blank, progressed save sample).
