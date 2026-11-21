> **[← Back to Save Formats Index](Save-Formats-Index)** | Release Key: `BBYX-r0-6ff7310164563ca8` | Community: `comm-003` | Confidence: `MEDIUM`

# Barnyard (Europe) (En,Fr,De,Es,It,Nl) — Clean-Room GBA Save Format Report

Release key: `BBYX-r0-6ff7310164563ca8`. ROM SHA-256: `6ff7310164563ca80d4b4df2da4dd9d638e77237715e141e146ca6503d3ff07f`. Game code `BBYX`, header family `BBY`, community `comm-003`.

All findings derive only from this workspace: the two `.sav` binaries in `saves/`, [the pre-computed hexdumps and diffs](saves/hexdump_and_diffs.txt), [the trace-guided Ghidra decompilation](ghidra/decompiled.c), [the pre-extracted save functions](ghidra/save_related_functions.c), and [the call graph](ghidra/callgraph.json), plus standard GBA hardware facts stated in `PACKET.md`.

## 1. Executive Summary & Overall Confidence

Overall confidence: **MEDIUM**.

Proven by both code and `.sav` bytes (`CONFIRMED_VERIFIED`):

- The save medium is an 8 KiB EEPROM (`EEPROM 64K`), filled with `0xFF` when erased.
- The EEPROM file image stores every 8-byte block byte-reversed relative to the game's RAM byte order. Reversing each block is required before any field or checksum interpretation. This is proven in §4.
- There are three game slots at EEPROM offsets `0x0000`, `0x0880`, and `0x1100`, each `0x880` bytes, plus one global/config block at `0x1980`.
- Every block starts with the 8-byte magic `bygba20\0` in RAM order. In file order it appears as `00 30 32 61 62 67 79 62`, i.e. `\0` followed by ASCII `02abgyb`.
- The integrity checksum is a custom rotate-left/add hash with seed `0xAA55A5A5`, stored little-endian at header offset `+0x0C`. It verifies exactly on both supplied global payloads. See §4 for the formula and the Python output.
- The boot-time caller chain in `FUN_0800023c` loads or recreates the global block, then loads or repairs all three slots.

Static-only facts (`CONFIRMED_STATIC`):

- The same checksum routine covers `0x800` bytes for a game slot, but no occupied slot exists in the samples, so that exact coverage is not byte-verified.
- A 12-byte secondary mirror check and five small summary-field comparisons exist in the slot loader. No occupied slot sample proves them.
- Most slot-payload and global-payload field meanings remain unknown. Only offsets, types, defaults, clamps, and mirror relationships are mapped.

Open items are listed in §5 and in the `open_questions` array of [save-format.json](save-format.json).

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | `eeprom8k` (EEPROM 64 Kbit) | `PACKET.md` §1; DMA3-to-`0x0D000000` driver in §3 |
| Total size | 8192 bytes (`0x2000`) | Both `.sav` files are 8192 bytes |
| Fill byte | `0xFF` | Dominant byte in both files; erased regions are all `0xFF` |
| SDK save tags | None detected | `PACKET.md` §1 |
| Block unit | 8 bytes | EEPROM read/write loops advance the RAM pointer by 8 and the EEPROM block address by 1 |
| File byte order | Each 8-byte block is byte-reversed vs. RAM | Proven by defaults and checksum in §4 |

Geometry, in EEPROM (file) offsets:

| Region | Offset | Size | Layout |
|---|---|---|---|
| Slot 0 | `0x0000` | `0x880` | Header `0x80` at `0x0000`, payload `0x800` at `0x0080` |
| Slot 1 | `0x0880` | `0x880` | Header `0x80` at `0x0880`, payload `0x800` at `0x0900` |
| Slot 2 | `0x1100` | `0x880` | Header `0x80` at `0x1100`, payload `0x800` at `0x1180` |
| Global block | `0x1980` | `0x680` to end of EEPROM | Header `0x80` at `0x1980`, payload at `0x1A00` |

The slot stride `0x880` is not a guess. The slot loader computes `param_1 * 0x880` for the header and `param_1 * 0x880 + 0x80` for the `0x800`-byte payload. The global offsets `0x1980` and `0x1A00` are literal call arguments. Only `0xE0` of the `0x600` bytes after the global header are read or written. The remaining bytes at `0x1AE0..0x1FFF` stay `0xFF` in both samples and are treated as reserved/unused.

Redundancy and selection rules:

- There is no duplicate/backup copy of any slot or of the global block. Each region exists once.
- There is no generation or sequence counter anywhere in the code or the samples. The header status word is the only selector.
- Header status at `+0x10` (RAM order, u32 LE) drives selection. `0` means empty. `1` means valid. `0xFFFFFFFF` (`-1`) means present-but-invalid in RAM after a failed check.
- Slot scan order is fixed: slot 0, then 1, then 2. `FUN_0800dea4` loads each slot and recreates it as empty when loading fails.
- The global block has no fallback. If its load fails at boot, `FUN_0800023c` calls the global factory-reset writer.
- In both samples all three slots are empty (status `0`, payload all `0xFF`) and the global block is valid (status `1`). The cold-reload probe in `PACKET.md` §1 mutated offset `0x1988`, which is inside the stored-checksum block, and the save reverted to blank. That matches the checksum failure path in §3.

Active (non-`0xFF`) file spans are identical in both samples except for five bytes. Each header occupies file offsets `+0x00..+0x27` with gaps of `0xFF`. The global payload is non-blank at `0x1A00..0x1ADF` only because its tail is zero-filled; zeros are data here, not fill.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level EEPROM driver (serial DMA3 bitstream)

The hardware layer is the Nintendo-style EEPROM access library. It talks to the EEPROM at `0x0D000000` through DMA3 registers at `0x040000D4`.

| Function | Role | Evidence |
|---|---|---|
| `FUN_08090934` at `0x08090934` | DMA3 transfer primitive. Writes source, destination, and `param_3 \| 0x80000000` to the DMA3 registers, then polls the busy bit `0x8000`. | [save_related_functions.c](ghidra/save_related_functions.c) |
| `FUN_080909b4` at `0x080909b4` | EEPROM read. Builds a read-command bitstream (start bit, read opcode, block address), DMAs it to `0x0D000000`, DMAs `0x44` halfwords back, then packs bits MSB-first into four halfwords (8 bytes). | [save_related_functions.c](ghidra/save_related_functions.c) |
| `FUN_08090a78` at `0x08090a78` | EEPROM write. Builds a write-command bitstream with 64 data bits (8 bytes), DMAs `address_bits + 0x43` halfwords to `0x0D000000`, then polls `uRam0d000000 & 1` for write completion with a timeout counter. | [save_related_functions.c](ghidra/save_related_functions.c) |
| `FUN_08090bd8` at `0x08090bd8` | Verify-after-write. Re-reads the block via `FUN_080909b4` and compares all four halfwords. Returns `0x8000` on mismatch. | [save_related_functions.c](ghidra/save_related_functions.c) |
| `FUN_08090c70` at `0x08090c70` | Single-block write wrapper. Skips the write when an EEPROM-type word equals `0x200`, otherwise calls `FUN_08090a78`. | [save_related_functions.c](ghidra/save_related_functions.c) |
| `FUN_08090ca8` at `0x08090ca8` | Retried block write. Up to 3 attempts of write-then-verify (`FUN_08090c70` + `FUN_08090bd8`). | [save_related_functions.c](ghidra/save_related_functions.c) |
| `FUN_08090df0` at `0x08090df0`, `FUN_08090f38` at `0x08090f38` | Signed/unsigned division helpers used by the library. Not save I/O. They were MMIO-adjacent seeds only. | [save_related_functions.c](ghidra/save_related_functions.c) |

The bit-level framing explains the file byte reversal. Data bits are shifted out and reassembled MSB-first inside each 8-byte block. The emulator `.sav` image preserves the serial order, so each block appears byte-reversed against the RAM buffer. §4 proves this with in-game default values.

### 3.2 Block transfer layer

| Function | Role | Behaviour |
|---|---|---|
| `FUN_0808bc3c` at `0x0808bc3c` | Block read loop | For each 8-byte block: calls the EEPROM read with block address `(offset >> 3) + block_index`, advances the RAM pointer by 8. Wraps the loop with `FUN_0808ba38`/`FUN_0808ba44` thunks and a guard toggle via `FUN_0807fa84`. |
| `FUN_0808bce8` at `0x0808bce8` | Block write loop | Same geometry as the read loop, calling the retried write `FUN_08090ca8` per block. Maps library error codes into the caller's status word. |
| `FUN_0808bbe0` at `0x0808bbe0` | Guarded read entry | Returns `0xFFFFFFFF` when the EEPROM-present flag word is zero; otherwise forwards to `FUN_0808bc3c`. |
| `FUN_0808bc04` at `0x0808bc04` | Guarded write entry | Returns `0xFFFFFFFF` when the EEPROM-present flag word is zero; otherwise forwards to `FUN_0808bce8`. |
| `FUN_0808bbb4` at `0x0808bbb4` | EEPROM init | Sets the present flag to `1` and calls `FUN_0808bc28`, which calls the identify routine `func_0x080908ec(0x40)`. Called once from the boot function. |
| `FUN_0808bbc8` at `0x0808bbc8`, `FUN_0808bbd4` at `0x0808bbd4` | Lock/unlock thunks | Called before and after every save-manager transfer. Their leaf bodies were not recovered beyond empty thunks `FUN_0808bc34`/`FUN_0808bc38`, so their exact effect is `UNKNOWN`. |

Mapping method: `ghidra/callgraph.json` records no callers for `FUN_0808bc3c`/`FUN_0808bce8` because the save manager calls them through the guarded wrappers `FUN_0808bbe0`/`FUN_0808bc04` as `func_0x…` indirect references. The mappings above come from reading the bodies in [decompiled.c](ghidra/decompiled.c), not from graph edges alone.

### 3.3 Checksum, string, and memory helpers

| Function | Role | Behaviour |
|---|---|---|
| `FUN_08087c68` at `0x08087c68` | Checksum | Custom rotate-left/add hash. Full formula in §4. |
| `FUN_08086b48` at `0x08086b48` | Magic compare wrapper | Returns `1`/`2` for null arguments, otherwise forwards to the string compare. Used as `== 0` (equal) against the magic string. |
| `FUN_0809299c` at `0x0809299c` | `strcmp` | Byte-wise string compare leaf reached through `FUN_08086bdc`. |
| `FUN_08086af4` at `0x08086af4` | Magic copy wrapper | Forwards through `FUN_08086b98` to `FUN_080929f8`. |
| `FUN_080929f8` at `0x080929f8` | `strcpy` | Copies the NUL-terminated magic string into the header buffer. |
| `FUN_0809289c` at `0x0809289c` | `memset` | Zero-fills the global payload template in `FUN_0800d838`. |
| `func_0x08092af0` at `0x08092af0` | Probable `memcmp` | Called once with `(payload + 0x40, header + 0x20, 0xC)`. Its body is not present as a `FUN_` entry in the decompilation, so the identification is `CONFIRMED_STATIC` by call shape only. |
| `FUN_0800e318` at `0x0800e318` | Force-fail flag getter | Returns the byte at a RAM flag. When non-zero, loaders mark otherwise-plausible blocks invalid. Its writers were not traced. |

Exact RAM addresses of the save buffers are `UNKNOWN`. The decompilation names buffer pointers only as `_DAT_0800…` literal slots, and the literal values are not included in the workspace files. No `0x02xxxxxx`/`0x03xxxxxx` mirror address is therefore claimed anywhere in this report.

### 3.4 Save-manager functions (all callers traced)

| Function | Role | Callers (mapping method) |
|---|---|---|
| `FUN_0800023c` at `0x0800023c` | Boot / main entry | Root; no callers. Text-read in [decompiled.c](ghidra/decompiled.c). |
| `FUN_0800de34` at `0x0800de34` | Count valid slot headers | Boot function (`func_0x0800de34()` call). Text search. |
| `FUN_0800d8c4` at `0x0800d8c4` | Load global block | Boot function. Text search; graph shows no edge due to indirect call. |
| `FUN_0800d838` at `0x0800d838` | Create/reset global block | Boot function, on global load failure. Text search. |
| `FUN_0800dea4` at `0x0800dea4` | Load-or-repair all slots | Boot function. Text search plus call-graph edge to its callees. |
| `FUN_0800dd30` at `0x0800dd30` | Load one slot | `FUN_0800dea4`. Call-graph edge and text call. |
| `FUN_0800db98` at `0x0800db98` | Create/erase one slot (header only) | `FUN_0800dea4`. Call-graph edge and text calls. |
| `FUN_0800e2a8` at `0x0800e2a8` | Save global block | **No caller found.** Neither the call graph nor a text search finds a call site. It is reachable only via an unrecovered jump table or function pointer. This is a named gap. |

How each caller mutates the in-RAM structs before flushing:

- `FUN_0800d838` (global factory reset). It zeroes a `0xE0`-byte RAM payload with `memset`, then writes field defaults: u16 at payload `+0` from a ROM literal, u16 `1` at `+2`, u32 `0xC0` at `+4`, u32 `0x100` at `+8`, and u32 `0` at payload byte offset `0xCC`. It copies the magic into the header with `strcpy`, sets header status (`+0x10`) to `1`, computes the checksum over the payload into header `+0x0C`, then writes header (`0x80` bytes to `0x1980`) and payload (`0xE0` bytes to `0x1A00`).
- `FUN_0800e2a8` (global save). It refreshes two payload dwords from ROM literals (`*(payload + 4)` and `*(payload + 8)` through its `_DAT` pointers), sets header status to `1`, copies the magic, recomputes the checksum into header `+0x0C`, and writes header and payload to `0x1980`/`0x1A00`. It ends with `FUN_0800a558(0)`, an unidentified post-save hook.
- `FUN_0800db98` (slot create/erase). It zeroes the header summary fields (dword at `+8`, checksum at `+0x0C`, status at `+0x10`, bytes at `+0x18..+0x1D`, byte at `+0x20`), copies the magic, and writes only the `0x80`-byte header to `slot * 0x880`. The payload region is left untouched (still `0xFF`). When the slot index came from a previously playable profile (`FUN_0801e7fc` returns non-zero), it also refreshes the global block exactly like `FUN_0800e2a8` and calls `FUN_0800a558(0)`.
- `FUN_0800d8c4` (global load). It reads header and payload, checks the magic with `strcmp`, requires status `< 2`, then compares header `+0x0C` against `FUN_08087c68(payload, 0xE0)`. On success it clamps payload fields in RAM: the signed u16 at payload `+2` to `0..2`, a signed u16 (through the `psRam0800d974` pointer, payload-adjacent) to `0..5`, and two dwords to `0..0x100`. It does not write EEPROM on success.
- `FUN_0800dd30` (slot load). It reads the header, checks magic and status. Status `0` returns success immediately (empty slot, no payload read). Status `1` reads the `0x800`-byte payload, runs the 12-byte mirror compare (`payload + 0x40` vs `header + 0x20`), compares the five summary fields listed in §5, and compares the payload checksum (`0x800` bytes) against header `+0x0C`. Any mismatch sets status to `0xFFFFFFFF` in RAM. It never writes EEPROM.
- `FUN_0800dea4` (slot load-or-repair). It zeroes a `0x180`-byte RAM area (`0x120 + 3 × 0x80` header slots region) with `FUN_0807db48`, loads each slot with `FUN_0800dd30`, and calls `FUN_0800db98` for any slot that fails, recreating its header as empty.
- `FUN_0800de34` (slot count). It reads each slot header, counts those whose magic compares equal, and stores the count in a RAM byte. Read-only against EEPROM.
- `FUN_0800023c` (boot). It initialises EEPROM (`FUN_0808bbb4`), counts slots, loads the global block, calls the factory reset on failure, then runs `FUN_0800dea4`. Later boot code consumes the clamped global fields (for example `FUN_0808b788`/`FUN_0808b994` receive values derived from the global header pointer). No other boot code writes the save regions.

No other function in the decompilation writes EEPROM offsets `0x0000`, `0x0880`, `0x1100`, `0x1980`, or `0x1A00`. A text search for `0x880` and for the literal offsets confirms the save manager above is the only writer/reader set.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

- RAM order (8 bytes): `62 79 67 62 61 32 30 00`, ASCII `bygba20` plus a NUL terminator.
- File order (as stored in the `.sav`): `00 30 32 61 62 67 79 62`, i.e. `\0` followed by ASCII `02abgyb`. This is the `ascii_magic_strings` value `02abgyb` reported in `PACKET.md`.
- Location: offset `+0` of every `0x80`-byte header (slots at `0x0000`/`0x0880`/`0x1100`, global at `0x1980`).
- Verified in code: yes. Writers copy it with `strcpy` (`FUN_08086af4` → `FUN_080929f8`); loaders compare it with `strcmp` (`FUN_08086b48` → `FUN_0809299c`) and require a zero (equal) result.
- Verified in `.sav`: yes, present at all four headers in both samples, in file order.

### 4.2 Block byte-reversal (required pre-processing)

The emulator `.sav` stores each 8-byte EEPROM block byte-reversed relative to RAM. Proof without any checksum assumption: the factory-reset defaults in `FUN_0800d838` (u16 `1` at payload `+2`, u32 `0xC0` at `+4`, u32 `0x100` at `+8`) appear in the samples only after reversing each 8-byte block. For example, file `cap-01` payload block 0 is `00 00 00 c0 00 01 00 00` in file order and `00 00 01 00 c0 00 00 00` in RAM order. All offsets in §5 are given in file offsets, with RAM-order interpretation stated where it matters.

### 4.3 Checksum formula

Decompiled proof, from `FUN_08087c68` in [decompiled.c](ghidra/decompiled.c):

```c
void FUN_08087c68(byte *param_1, int param_2) {
  uint uVar2 = _DAT_08087c84;              // seed, solved below as 0xAA55A5A5
  for (; param_2 != 0; param_2 = param_2 + -1) {
    if ((uVar2 & 0x80000000) == 0) iVar1 = uVar2 << 1;
    else                          iVar1 = uVar2 * 2 + 1;
    uVar2 = iVar1 + (uint)*param_1;
    param_1 = param_1 + 1;
  }
  return uVar2;
}
```

The branch is a 32-bit rotate-left by 1: `rol32(h,1)` in both cases. The exact algorithm is therefore:

- `h = 0xAA55A5A5` (seed; the `_DAT_08087c84` literal value, recovered by inversion — see below).
- For each byte `b` of the covered range, in RAM byte order: `h = rol32(h, 1) + b (mod 2^32)`.
- Classification: `custom` (rotate/add hash; not a sum, XOR, or CRC).
- Stored as u32 little-endian at header offset `+0x0C`.
- Covered ranges: global payload, `0xE0` bytes at EEPROM `0x1A00` (calls in `FUN_0800d838`, `FUN_0800d8c4`, `FUN_0800e2a8`, `FUN_0800db98`); slot payload, `0x800` bytes at `slot * 0x880 + 0x80` (call in `FUN_0800dd30`). The slot coverage is `CONFIRMED_STATIC`; the global coverage is `CONFIRMED_VERIFIED`.

Seed recovery: the loop is invertible (`h_prev = ror32(h_next - b)`). Running the inversion from each stored checksum over its RAM-order payload yields the identical required seed `0xAA55A5A5` for both files. That cross-file agreement is the seed proof; no other seed fits both samples.

### 4.4 Python verification output (actual run in this workspace)

Script (run as `python3 /tmp/verify_save.py`; the same logic is reproduced inline below):

```python
import struct
datas=[open(f'saves/cap-0{i}-future-{i}.sav','rb').read() for i in (0,1)]
def ram(d,s,l):
    out=bytearray()
    for o in range(s,s+l,8): out+=d[o:o+8][::-1]
    return bytes(out)
def ck(data,seed=0xAA55A5A5):
    h=seed
    for b in data: h=((((h<<1)&0xffffffff)|(h>>31))+b)&0xffffffff
    return h
for i,d in enumerate(datas):
    hdr=ram(d,0x1980,0x80); pay=ram(d,0x1a00,0xe0)
    stored=struct.unpack('<I',hdr[12:16])[0]
    print(f"cap-0{i}: stored=0x{stored:08x} computed=0x{ck(pay):08x} match={stored==ck(pay)}")
```

Observed output:

```
cap-00: stored=0x0a95a66b computed=0x0a95a66b match=True
cap-01: stored=0xca95a5ab computed=0xca95a5ab match=True
```

Stored file bytes at `0x1988..0x198B` are `0a 95 a6 6b` (cap-00) and `ca 95 a5 ab` (cap-01); after block reversal they are the little-endian dwords above. The five-byte diff between the samples (file offsets `0x1988`, `0x198A..0x198B`, `0x1A06..0x1A07`) maps to RAM payload u16 at `+0` changing `0xFFFF → 0x0000` plus the resulting checksum update. Without block reversal, no seed fits both files (checked by exhaustive inversion); with reversal, one seed fits both. The cold-reload probe result in `PACKET.md` (mutation at `0x1988` reverts the save to blank) is consistent: corrupting a stored-checksum byte makes `FUN_0800d8c4` fail and triggers factory reset.

## 5. Complete Field Map Table

Offsets are file (EEPROM) offsets. Multi-byte values are little-endian in RAM order (apply the §4.2 block reversal first). RAM mirror addresses are unknown throughout (see §3.3), so the `RAM Mirror Addr` column states that honestly instead of inventing addresses.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` (also `0x0880`, `0x1100`, `0x1980`) | 8 | `ascii` + NUL | unknown (literal-pointer only) | `FUN_0800db98`, `FUN_0800d838`, `FUN_0800e2a8` via `FUN_08086af4` | `FUN_0800dd30`, `FUN_0800d8c4`, `FUN_0800de34` via `FUN_08086b48` | File bytes `00 30 32 61 62 67 79 62` (`\0` + `02abgyb`); RAM `bygba20\0`; identical in all headers, both files | `CONFIRMED_VERIFIED` | `strcpy` on every header write; `strcmp == 0` required on every load |
| Header `+0x08` (`0x0008`/`0x0888`/`0x1108`/`0x1988`) | 4 | `u32_le` (reserved; contains stored-checksum high bytes only through block reversal — see note) | unknown | `FUN_0800db98` zeroes the RAM dword at `+8` for slots | None traced | RAM dword `0x00000000` in empty slots; `0xFFFFFFFF` in the occupied global header | `HYPOTHESIS` | Note: the stored checksum dword straddles this field in file order only because of block reversal. In RAM order the checksum is at `+0x0C`. This `+8` dword itself has no traced reader. |
| Header `+0x0C` (`0x000C`/`0x088C`/`0x110C`/`0x198C`) | 4 | `u32_le` checksum | unknown | `FUN_0800d838`, `FUN_0800e2a8`, and global refresh inside `FUN_0800db98` | `FUN_0800d8c4` (global), `FUN_0800dd30` (slot) | RAM `0x0a95a66b` (cap-00), `0xca95a5ab` (cap-01) for global; `0x00000000` in empty slots | `CONFIRMED_VERIFIED` (global); `CONFIRMED_STATIC` (slot) | Recomputed with `FUN_08087c68` over the payload on every save; compared on every load |
| Header `+0x10` (`0x0010`/`0x0890`/`0x1110`/`0x1990`) | 4 | `u32_le` status enum (`0` empty, `1` valid, `-1` invalid) | unknown | `FUN_0800db98` (writes `0`), `FUN_0800d838`/`FUN_0800e2a8` (write `1`), loaders (set `-1` in RAM only) | `FUN_0800dd30`, `FUN_0800d8c4` | `1` in global header; `0` in all slot headers, both files | `CONFIRMED_VERIFIED` | Written on EEPROM only by creators/savers. Loaders mutate only the RAM copy. |
| Header `+0x18` (slot headers only) | 1 | `u8` summary mirror of slot payload `+5` | unknown | `FUN_0800db98` zeroes bytes `+0x18..+0x1D` on erase | `FUN_0800dd30` compares against payload | `0x00` in all (empty) slot headers | `CONFIRMED_STATIC` | Compared byte-wise after payload load; mismatch invalidates the slot. The writer that sets it on a real save was not recovered (no slot-save function found). |
| Header `+0x19` | 1 | `u8` summary mirror of slot payload `+4` | unknown | Same as above | `FUN_0800dd30` | `0x00` in empty slots | `CONFIRMED_STATIC` | Same as above |
| Header `+0x1A` | 2 | `u16_le` summary mirror of slot payload u16 at `+0x34` | unknown | Same as above | `FUN_0800dd30` | `0x0000` in empty slots | `CONFIRMED_STATIC` | Same as above |
| Header `+0x1C` | 1 | `u8` summary mirror of slot payload `+0x36` | unknown | Same as above | `FUN_0800dd30` | `0x00` in empty slots | `CONFIRMED_STATIC` | Same as above |
| Header `+0x1D` | 1 | `i8` summary mirror of slot payload i32 at `+0xD0` | unknown | Same as above | `FUN_0800dd30` (sign-extends the header byte) | `0x00` in empty slots | `CONFIRMED_STATIC` | Same as above |
| Header `+0x20` (slot headers only) | 12 | `bytes` mirror of slot payload `+0x40..+0x4B` | unknown | `FUN_0800db98` zeroes byte `+0x20` on erase; full writer not recovered | `FUN_0800dd30` via `func_0x08092af0` (probable `memcmp`, `0xC` bytes) | RAM: `00` then `0xFF` padding in empty slots (never written) | `CONFIRMED_STATIC` | Compared after payload load; mismatch invalidates the slot |
| Header `+0x2C..+0x7F` | 84 | `bytes` (untouched padding) | unknown | None | None | `0xFF` in all headers, both files | `CONFIRMED_VERIFIED` | Never written by any traced code; remains at fill value |
| Slot payload `+0x00` (`0x0080`/`0x0900`/`0x1180`) | `0x800` | `bytes` (game state, unmapped) | unknown | No slot-payload writer was recovered in the decompilation | `FUN_0800dd30` (whole-buffer checksum + mirrors) | All `0xFF` in both files (all slots empty) | `UNKNOWN` | Only its checksum coverage (`0x800` bytes) and the summary mirrors at `+4`, `+5`, `+0x34`, `+0x36`, `+0x40`, `+0xD0` are known |
| Global payload `+0x00` (`0x1A00`) | 2 | `u16_le` | unknown | `FUN_0800d838` sets it from a ROM literal; `FUN_0800e2a8` does not refresh it | `FUN_0800d8c4` (via checksum only) | RAM `0xFFFF` (cap-00) → `0x0000` (cap-01). This is the only payload field that changed between captures | `CONFIRMED_VERIFIED` (offset/type/change); meaning `UNKNOWN` | Written at factory reset; later updates come from an untraced caller of the global saver |
| Global payload `+0x02` (`0x1A02`) | 2 | `i16_le`, clamped `0..2` on load | unknown | `FUN_0800d838` sets `1` | `FUN_0800d8c4` clamps the signed value to `0..2` | `0x0001` in both files | `CONFIRMED_STATIC` | Default `1`; out-of-range values are clamped in RAM at load, not rewritten to EEPROM |
| Global payload `+0x04` (`0x1A04`) | 4 | `u32_le`, default `0xC0`, clamped `0..0x100` on load | unknown | `FUN_0800d838` sets `0xC0`; `FUN_0800e2a8` refreshes it from a ROM literal | `FUN_0800d8c4` clamps a payload dword to `0..0x100` | `0x000000C0` in both files | `CONFIRMED_STATIC` | The clamp target is reached through the `psRam0800d974` pointer arithmetic, so the exact payload offset of the second/third clamps is `HYPOTHESIS`; `+4` is the best-supported mapping |
| Global payload `+0x08` (`0x1A08`) | 4 | `u32_le`, default `0x100`, clamped `0..0x100` on load | unknown | `FUN_0800d838` sets `0x100`; `FUN_0800e2a8` refreshes it from a ROM literal | `FUN_0800d8c4` clamps | `0x00000100` in both files | `CONFIRMED_STATIC` | Same caveat as `+4` |
| Global payload `+0x0C..+0xCB` (`0x1A0C`) | 192 | `bytes` (unmapped) | unknown | `FUN_0800d838` zeroes the whole payload before setting defaults | Checksum only | All `0x00` in both files | `UNKNOWN` | Covered by the checksum; no field structure recovered |
| Global payload `+0xCC` (`0x1ACC`) | 4 | `u32_le` | unknown | `FUN_0800d838` writes `0` (as `*(puVar1 + 0x66)` on a u16 pointer) | Checksum only | `0x00000000` in both files | `CONFIRMED_STATIC` | Set only at factory reset |
| Global payload `+0xD0..+0xDF` (`0x1AD0`) | 16 | `bytes` (unmapped tail) | unknown | `memset` in `FUN_0800d838` | Checksum only | All `0x00` in both files | `UNKNOWN` | End of the `0xE0`-byte covered payload |
| Global reserved (`0x1AE0..0x1FFF`) | `0x520` | `bytes` (unused) | — | None | None | All `0xFF` in both files | `CONFIRMED_VERIFIED` | Beyond the `0xE0`-byte read/write length; never transferred |

## 6. Save Fuzzing & Counterfactual Verification Plan

There are no paired `.ss` save states in this workspace (`states/` is empty), so every prediction below is stated for a cold reload of a mutated `.sav` (the same protocol as the verified probe in `PACKET.md`). Each mutation lists the checksum repair needed, if any. To repair the global checksum after mutating the global payload: reverse each 8-byte block of file `0x1A00..0x1AE0` into RAM order, run `h = 0xAA55A5A5; for b in payload: h = rol32(h,1) + b`, store `h` little-endian at RAM header `+0x0C`, then re-reverse the header block into file order at `0x1980`. To repair a slot checksum, do the same over the `0x800`-byte payload at `slot * 0x880 + 0x80`.

| # | Mutation (file offset) | Checksum repair | Predicted observable effect on reload |
|---|---|---|---|
| 1 | Flip one byte of the stored global checksum, e.g. `0x1988 ^= 0xFF` | None (this is the fault) | Global load fails in `FUN_0800d8c4`; boot calls factory reset `FUN_0800d838`. Save returns to defaults (global payload u16 at `+2` back to `1`, dwords `0xC0`/`0x100`). Already confirmed by the probe in `PACKET.md` §1. |
| 2 | Flip one byte of the global magic, e.g. `0x1981 ^= 0xFF` (file order) | None | `strcmp` fails before the checksum is checked. Same factory-reset outcome as #1. Distinguishes magic failure from checksum failure only by code path, not by visible result. |
| 3 | Set global status (RAM header `+0x10`; file block at `0x1990` after reversal) to `2` | None (status is outside the covered payload) | Loader requires status `< 2`, so the block is treated as invalid and factory-reset, even with a correct checksum. Tests that status is an independent gate. |
| 4 | Change global payload u16 at RAM `+0` (file `0x1A06..0x1A07` after reversal) to `0x0001` | Repair global checksum | Save must still load (status stays `1`, no reset). Any visible/settings difference vs. `0x0000`/`0xFFFF` isolates the meaning of this field. This is the exact field that changed between the two captures. |
| 5 | Change global payload i16 at RAM `+2` to `3`, then to `-1` (`0xFFFF`) | Repair global checksum each time | Load succeeds but the RAM copy is clamped to `2` (for `3`) or `0` (for `-1`). Observable only through whichever setting this field drives; EEPROM bytes stay as written until the next save. Tests the clamp in `FUN_0800d8c4`. |
| 6 | Change global payload dwords at RAM `+4` / `+8` to `0x101` and to `0xFFFFFFFF` | Repair global checksum | Values clamp to `0x100` / `0` in RAM at load. If these are volume-type settings (defaults `0xC0` and `0x100` suggest ranges), the audible/UI effect should saturate instead of wrapping. |
| 7 | Zero the global payload byte at RAM `+0x40` region only (file `0x1A40` block) without repair | None | Checksum mismatch → factory reset. Proves the covered range really extends to `0xE0` bytes and is not truncated at the first non-zero field. |
| 8 | Mutate one byte in the reserved tail, e.g. `0x1B00 = 0x00` | None | No effect at all. The tail is never read. Save loads unchanged. This is the negative control for #7. |
| 9 | Hand-craft an occupied slot: write status `1` (slot header `+0x10`), fill the slot payload with zeros, set header mirrors (`+0x18..+0x1D`, `+0x20..+0x2B`) from payload bytes `+5`, `+4`, `+0x34`, `+0x36`, `+0x40`, `+0xD0`, and repair the slot checksum over `0x800` bytes | Repair slot checksum (custom seed/rotate algorithm above) | If the geometry and mirrors are right, `FUN_0800dea4` accepts the slot (no recreate) and the slot count/menu reflects one occupied slot. Any single mirror mismatch should invalidate it (status `-1` in RAM, header recreated empty). This tests the whole §5 slot model, which is currently static-only. |
| 10 | As #9, but corrupt only header mirror byte `+0x18` after repairing the checksum | Slot checksum does not cover the header, so no repair masks this | Slot must be rejected by the summary compare in `FUN_0800dd30` despite a valid payload checksum. Proves the mirror check is an independent integrity layer. |
| 11 | As #9, but corrupt only the 12 mirror bytes at payload `+0x40` (and fix nothing else) | Repair slot checksum (payload changed) | Slot must be rejected by the `memcmp(payload + 0x40, header + 0x20, 0xC)` layer even though the checksum now matches. Separates the mirror layer from the checksum layer. |
| 12 | Flip one data bit through the low-level path only: change a single byte inside one 8-byte file block without reversing (e.g. `0x1A03 ^= 0x01`) | Repair global checksum in RAM order, then re-reverse | After correct repair the save loads; the changed RAM byte is payload `+3` (the high byte of the i16 at `+2`). Confirms the block-reversal model end-to-end: a naive (non-reversed) repair must fail. |

Predictions use only the traced loader logic. No gameplay/UI claim is made for unmapped fields beyond "loads vs. factory-resets vs. clamps", because the workspace contains no save states and no field-meaning evidence.

---

*Deliverable B is [save-format.json](save-format.json), generated from the same evidence.*
