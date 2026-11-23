> **[← Back to EZ-Talk - Shokyuu Hen 1](EZ-Talk-Shokyuu-Hen-1)** · **[Save Data Index](Save-Data)** · Release Key: `A22J-r0-4b00b0e92b6fab65` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/ez-talk-shokyuu-hen-1/ez-talk-shokyuu-hen-1.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ez-talk-shokyuu-hen-1/save-format.json) (`gbakit-save-research/1`).

# EZ-Talk - Shokyuu Hen 1 (Japan) (A22J) — Clean-Room GBA Save Format Report

Release key: `A22J-r0-4b00b0e92b6fab65` · ROM SHA-256 `4b00b0e92b6fab65376c6c6731d94e68ea28491b88f2754422d79ff19ae447ed` · Community `comm-011`

Evidence used, and only this evidence: `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (147 functions), `ghidra/save_related_functions.c` (9 functions), `ghidra/callgraph.json` (147 nodes), plus standard GBA hardware addresses from the packet. No third-party game-specific source was used. Literal-pool values (`_DAT_0801xxxx`) are **not** present in the decompilation text, so any RAM address that Ghidra only references through a `_DAT_` symbol is reported as unresolved rather than invented.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven by both code and `.sav` bytes (`CONFIRMED_VERIFIED`):

- The save medium is byte-addressed SRAM at `0x0E000000`, total image size 32768 bytes (256 Kbit), erased/fill byte `0xFF`, SDK tag `SRAM_V110@4147608` (packet metadata).
- Exactly one contiguous 8192-byte (`0x2000`) block is ever transferred, at SRAM offset `0x0000`. The only SRAM-address literal in all 147 decompiled functions is the call `FUN_08015154(0xe000000, _DAT_0801a818, 0x2000)` in `FUN_0801a6a8` at decompiled.c:3980. No Flash `0x5555/0x2AAA` sequence, no EEPROM/DMA3 (`0x040000D4`) serial bitstream, and no other `0x0E000000` reference exists in the corpus (grep counts: `5555`=0, `2aaa`=0, `eeprom`/`flash`/`dma` string hits=0, `0e000000` literal=1 call site).
- `cap-00-future-0.sav` is a fully blank image: all 32768 bytes are `0xFF`. `cap-01-future-1.sav` differs in exactly the first `0x2000` bytes and is still all-`0xFF` from `0x2000` to `0x7FFF`. This matches a single 8 KiB transfer and no other written region.
- The populated block starts with the 16-byte ASCII magic `POKEMON_TAKASHI2` at offset `0x00`, followed by a mostly zero block: only 22 non-zero bytes exist in the whole 8 KiB (magic 16 bytes, `0x20`, `0x24`, and 4 bytes at `0x28`). 8170 of 8192 bytes are `0x00`.
- No checksum, CRC, sum, or XOR stored anywhere in the populated block matches any standard candidate computed over any tested range (Section 4, with Python output). No checksum-computing loop (CRC table, polynomial, accumulating sum over the save buffer) was found in the decompiled save cluster. The integrity mechanism, if any beyond the magic, is the SRAM read-back verify wrappers `FUN_0801cb44`/`FUN_0801ccbc`, not a stored digest.

Static-only (`CONFIRMED_STATIC`, code seen, byte-level effect not independently observable in the two samples):

- The boot-time caller chain `FUN_08000234 -> FUN_0801a6a8 -> FUN_08015154 -> FUN_0801520c -> FUN_0801cb44/FUN_0801ccbc -> FUN_0801cda4` and the sibling path `FUN_080151d0 -> FUN_0801cc1c + FUN_0801ccbc`.
- A descriptor struct of at least 4 words `{addr_a, addr_b, length, flag}` is used to parameterise the transfer (`FUN_08015154`, `FUN_080151d0`, `FUN_0801520c` all read the same three leading words).

Hypotheses / unknowns (`HYPOTHESIS` / `UNKNOWN`):

- Transfer direction of the RAM-copied payload `FUN_0801cda4` (its body is an unrecovered jumptable in Ghidra), hence whether `FUN_0801520c` is the read or the write primitive. Boot context strongly favours read-at-boot (Section 3.4).
- The exact RAM mirror address of the 8 KiB buffer: it is referenced only as `_DAT_0801a818`, whose value is not in the workspace files. It is in EWRAM or IWRAM (`0x02xxxxxx`/`0x03xxxxxx`); the exact address is `UNKNOWN`.
- Semantics of the three non-zero header words at `0x20`, `0x24`, `0x28`.
- Which gameplay trigger invokes the write path in normal play: no static caller of `FUN_080151d0` exists in `callgraph.json`; it is reachable only through the unrecovered jumptable dispatch used throughout this ROM, so its caller chain cannot be closed from the given files.
- Packet metadata mentions 6 `.sav` files in the profile summary, but only 2 are present in `saves/`; all byte-level claims here rest on those 2. The packet also reports a cold-reload probe in which the populated save was preserved on load (`save_preserved_on_load: true`, `reverted_to_blank_boot: false`), which is consistent with, but not proof of, the read-at-boot reading.

Why not HIGH: the populated sample is almost entirely zeros, so most of the 8 KiB field map is unobservable; the write-side caller chain is hidden behind unrecovered jumptables; and the RAM mirror address is unresolved. Why not LOW: media, geometry, magic, transfer size/address, boot chain, and absence of a stored checksum are each supported by at least two independent evidence types.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM (byte-wide, `0x0E000000`) | `FUN_08015154(0xe000000, ..., 0x2000)` at decompiled.c:3980; packet `SRAM 256K`, SDK tag `SRAM_V110@4147608` |
| Total image size | 32768 bytes (`0x8000`) | Both `.sav` files are 32768 bytes (verified with Python, Section 4) |
| Fill / erased byte | `0xFF` | `cap-00` is 32768 × `0xFF`; tail of `cap-01` is `0xFF` |
| Active span | `0x0000..0x1FFF` (8192 bytes), single range | Python scan of both files; `saves/hexdump_and_diffs.txt` agrees (1 active range) |
| Transfer unit | One 8192-byte block at SRAM offset 0 | Length literal `0x2000` at the sole SRAM call site |
| Slots / copies | 1 slot, 1 copy | No second transfer address/length anywhere in 147 functions; bytes `0x2000..0x7FFF` never written in either sample |
| Mirroring / redundancy | None observed | No duplicate block: the upper 24 KiB is untouched `0xFF` in the populated sample; there is no A/B copy to fall back to |
| Generation / sequence counter | None identified | The only candidate words (`0x20`, `0x24`) are both `1` in the single populated sample; with one sample and one copy, no increment/selection behaviour can be demonstrated |
| Selection rule | Trivial: the sole block at offset 0 is used; validity is presumably gated by the magic at `0x00` (hypothesis — the comparing code, `FUN_08019f1c`, is a string compare, see Section 3.3, but its save-side call arguments were dropped by Ghidra) | Code + bytes |

Geometry notes:

- SRAM on GBA is an 8-bit bus on a 16/32-bit-addressed window; the SDK (`SRAM_V110`) therefore moves data byte-by-byte. That is exactly the shape of `FUN_0801cc1c` (a byte copy loop, Section 3.2) and of the stack-copied payload used by `FUN_0801cb44`/`FUN_0801ccbc` (SRAM access routines are conventionally executed from RAM, which is why the code copies a halfword range `(_DAT_… ^ 1) .. _DAT_…` onto the stack and calls through it — the `^ 1` clears the Thumb bit to get a byte address).
- There is no erase operation: SRAM needs none, and none exists in the corpus. "Erasure" of a save would be indistinguishable from writing zeros/`0xFF` over the block; the blank sample is simply a never-written (or fully `0xFF`-written) image.
- WAITCNT-style setup is visible in `FUN_0801cb44`/`FUN_0801ccbc`: `*_DAT_… = *_DAT_… & (ushort)_DAT_… | 3;` before the transfer — a read-modify-write of a hardware register (address unresolved, consistent with `0x04000204` WAITCNT SRAM wait-state bits) performed on every transfer. This is `CONFIRMED_STATIC` for the pattern, `HYPOTHESIS` for the register identity.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Function inventory (every relevant function)

| Addr | Role (evidence) | Callers in callgraph.json | Key behaviour |
|---|---|---|---|
| `0x08000234` | Boot / reset entry | none (entry) | Calls `FUN_0801a6a8()` early, at decompiled.c:27, before `FUN_08002158`, `FUN_080003a4`, task registration via `FUN_080002d4` |
| `0x0801a6a8` | Boot save-load + subsystem init orchestrator (MMIO seed of `save_related_functions.c`) | none (called by `0x08000234` in code; callgraph lists no caller because the call is via `func_0x0801a6a8` spelling) | Zeroes a large work struct, calls `FUN_08015154(0xe000000, _DAT_0801a818, 0x2000)`, then initialises subsystems (below) |
| `0x08015154` | Transfer-descriptor setup + transfer + post-transfer string handling | `0x0801a6a8` | Stores `{param1, param2, param3}` into descriptor `*_DAT_080151bc`, calls `FUN_0801520c()`, then `FUN_08019f1c()` (strcmp); on non-zero result does `FUN_08019ee8(_DAT_080151c0, puVar1+4)` (strcpy into descriptor+0x10) and sets descriptor words `[0xc]=1, [0xd]=1`; finally re-stores params and sets `*(u16*)(puVar1+3)=1` |
| `0x0801520c` | Transfer via RAM-copied payload + verify | called by `0x08015154` (as `func_0x0801520c`, hence absent from callgraph callees) | `FUN_0801cb44(desc[0], desc[1], desc[2])`; then `i = FUN_0801ccbc(desc[1], desc[0], 0x94)`; if `i != 0`, stores `i` to `*piRam08015240` and strcpys an error label (`FUN_08019ee8(uRam08015244, piVar2+8)`) |
| `0x080151d0` | Sibling transfer via plain byte copy + verify | **none in callgraph.json** (jumptable-dispatched; see 3.5) | `FUN_0801cc1c(desc[1], desc[0], desc[2])` (byte copy desc[1] → desc[0]); then the same `FUN_0801ccbc(desc[1], desc[0], 0x94)` verify + error-label handling as `0x0801520c` |
| `0x0801cc1c` | Byte-copy primitive | `0x080151d0` (as `func_…`) | `while (i-- != -1) *dst++ = *src++;` with param1=src, param2=dst, param3=count — direction proven from its body at decompiled.c:5214 |
| `0x0801cb44` | SRAM transfer wrapper (RAM-copied code) | `0x0801520c` (as `func_…`) | Sets wait-state register (`& mask \| 3`), copies a halfword code range to the stack, calls `FUN_0801cda4(p1, p2, p3, stack+1)`, discards result |
| `0x0801ccbc` | SRAM transfer/verify wrapper (RAM-copied code) | `0x080151d0`, `0x0801520c` (as `func_…`) | Identical prologue to `0x0801cb44`, but **returns** the result of `FUN_0801cda4(p1, p2, p3, stack+1)` |
| `0x0801cda4` | RAM-copied payload (actual SRAM byte mover / comparer) | `0x0801cb44`, `0x0801ccbc` | Body not recovered (`UNRECOVERED_JUMPTABLE` only). Direction and compare-vs-copy semantics are `UNKNOWN` from the text alone |
| `0x08019ee8` | `strcpy` (returns length) | `0x08015154`, `0x080151d0`, `0x0801520c`, `0x08013a94`-cluster | Byte loop copying until NUL at decompiled.c:3631 |
| `0x08019f1c` | `strcmp`-like (0 = equal, 1 = differ) | `0x08015154` (arguments dropped by Ghidra) | Byte loop at decompiled.c:3648; sets result 0 only when both strings end together |
| `0x0801cf3c` | Generic `memcpy` (word-optimised) | none in save cluster | Present in corpus; **not** used by any save function — evidence the save path deliberately uses byte access, as SRAM requires |
| `0x0801cf9c` | Generic `memset` | none in save cluster | Same note as above |
| `0x08019774` | Sub-struct clearer called by `0x0801a6a8` | `0x0801a6a8` | Zeroes a 16×0x10-byte table in the work struct |
| `0x08019dd8` | Empty stub | `0x0801a6a8` | `return;` — a no-op hook in the boot sequence |
| `0x0801a3ac` | Init helper called by `0x0801a6a8` | `0x0801a6a8` | Calls BIOS SWI wrapper `FUN_0801caf4` (SWI 0x0C), zeroes `struct+0x30`, calls `FUN_0801b730` |
| `0x08013e38` | Init helper called by `0x0801a6a8` | `0x0801a6a8` | Calls `FUN_08013e80`, zeroes 0x10 words ×2 arrays + byte at `+0x84`, calls `FUN_08013ec4` |
| `0x08014028` | Init helper called by `0x0801a6a8` (with 0) | `0x0801a6a8` | With `param_1==0`: clears two bytes of a flag struct and returns 1. The `param_1!=0` branch is a display/DMA setup path, not taken at boot |
| `0x08015af0` | Init helper called by `0x0801a6a8` (with 0) | `0x0801a6a8` | `FUN_080152e8(param_1, 1, 4, 0x500)` tile/OAM-style setup; with 0 it skips the `FUN_0800226c(1)` branch |
| `0x0800310c` | Init helper called by `0x0801a6a8` (with 0) | `0x0801a6a8` | Zeroes 4-entry × 3-array table, sets fields on `param_1` struct at `+0x70/+0x74/+0x90` (with `param_1==0` these writes go through address 0-relative offsets as decompiled — the real base is a caller register Ghidra lost; treated as work-struct init, not save-buffer writes) |

Not save-related, despite living nearby: `FUN_080152e8`, `FUN_08015468`, `FUN_08015598`, `FUN_08015608`, `FUN_08015758`, `FUN_080158a8`, `FUN_08015b6c` operate on a struct with fields at `+0xc4/+0xc5/+0xc6/+0xdc/+0xe0`, use `0x06000000` (VRAM) address arithmetic (`* 0x800 + 0x6000000`, `* 0x4000 + 0x6000000`) and are graphics/sprite machinery. `FUN_0801a81c` likewise builds `0x06000000`-based addresses. They share the boot orchestrator's neighbourhood but never touch `0x0E000000`; including them as "save writers" would be an error. The generic allocator `FUN_080002d4` and task system are also unrelated.

### 3.2 Low-level hardware I/O driver

There is exactly one SRAM data path, in two flavours sharing one descriptor:

1. Descriptor setup — `FUN_08015154(addr_a, addr_b, len)` writes the three words into a RAM descriptor (`*_DAT_080151bc`) and sets a halfword flag at descriptor+0xC (`*(undefined2 *)(puVar1 + 3) = 1`). `FUN_080151d0`/`FUN_0801520c` read a descriptor from `_DAT_08015200`/`_DAT_0801523c`; whether these are the same RAM struct as `_DAT_080151bc` cannot be proven from the text (different literal symbols, values unavailable) — `HYPOTHESIS: same descriptor, set up once by FUN_08015154 and reused`.
2. Plain byte copy — `FUN_0801cc1c(src, dst, count)`: byte-at-a-time, exactly what an 8-bit SRAM bus needs. Used by `FUN_080151d0` as `FUN_0801cc1c(desc[1], desc[0], desc[2])`, i.e. copy **from desc[1] to desc[0]**. With the boot call's values (`desc[0]=0x0E000000`, `desc[1]=RAM buffer`), that flavour is a **write to SRAM** (RAM → cartridge).
3. RAM-copied payload — `FUN_0801cb44(a, b, n)` / `FUN_0801ccbc(a, b, n)`: both (a) read-modify-write a wait-state register with `| 3`, (b) copy a small halfword code block from ROM (`_DAT_… ^ 1` … `_DAT_…`) onto the stack, (c) tail-call `FUN_0801cda4(a, b, n, stack_code + 1)`. This is the classic SDK pattern of executing the SRAM byte-access routine from RAM. `FUN_0801ccbc` returns the payload's result; `FUN_0801cb44` discards it. In `FUN_0801520c` the sequence is `FUN_0801cb44(desc[0], desc[1], desc[2])` (move) then `result = FUN_0801ccbc(desc[1], desc[0], 0x94)` (second pass whose non-zero result is treated as an error and logged with a string label). The constant third argument `0x94` (148) in the second pass is **not** the transfer length (that is `desc[2]=0x2000` in the first pass); what 148 means to the payload — a compare length, a mode, or a mis-decompiled value — is `UNKNOWN`.

No Flash command sequence (`0x5555/0x2AAA` writes), no EEPROM DMA3 programming, and no DMA3 register writes (`0x040000D4`) appear in any of the 147 functions. The media identification as SRAM does not rest on the packet's say-so: it is the only mechanism the code implements, and it is byte-wide.

### 3.3 Serialization / deserialization & "checksum" routines

There is **no serialization layer and no checksum routine** in the save path:

- The transfer is a verbatim byte copy of a fixed 8192-byte RAM block to/from SRAM offset 0. The `.sav` layout is therefore the RAM struct layout, byte for byte. This is directly visible in the populated sample: a C-style header (16-byte ASCII magic, zero padding, three `u32` words) followed by a zeroed body — exactly what a zero-initialised RAM struct flushed verbatim looks like.
- `FUN_08019ee8` is `strcpy` and `FUN_08019f1c` is a `strcmp` (0 if equal). Their presence in `FUN_08015154` (after the transfer: if the compare differs, `strcpy` a string into descriptor+0x10 and set two descriptor words to 1) is consistent with a magic-string check around the transfer — e.g. comparing the block's leading string against an expected `POKEMON_TAKASHI2`-style constant and recording the outcome in the descriptor. Ghidra dropped the compare's arguments (`iVar4 = func_0x08019f1c();`), so this is `HYPOTHESIS`, but it is the only string machinery anywhere near the save path, and the magic is the only string in the save. No arithmetic checksum (sum/XOR/CRC) exists in the cluster; corpus-wide, the only CRC-like candidate would have to hide inside the unrecovered payload `FUN_0801cda4`, and Section 4 shows no stored value behaves like a digest.
- Verification after transfer is by **re-transfer/compare** (`FUN_0801ccbc` returning a status that both `FUN_080151d0` and `FUN_0801520c` test), i.e. read-back verification, not a stored integrity field. If the payload's second-pass result is a first-mismatch indicator, the "integrity algorithm" is byte-equality of the two copies — again, not a stored checksum.

### 3.4 Caller chains — how each caller was mapped, and how it mutates the RAM struct before a flush

Mapping method, applied uniformly: (1) start from the single MMIO seed `FUN_0801a6a8` in `ghidra/save_related_functions.c`; (2) take its callers/callees from `ghidra/callgraph.json`; (3) cross-check every edge against the actual call spelling in `ghidra/decompiled.c`, because the callgraph systematically **misses** edges spelled `func_0x…` (e.g. `FUN_08015154`'s call to `FUN_0801520c`, and `FUN_08000234`'s call to `FUN_0801a6a8`, are absent from the JSON but present in the C); (4) walk two hops out from the seed and read every reached body in full. Any caller reachable only through an `UNRECOVERED_JUMPTABLE` is reported as unclosable rather than guessed.

Chain A — boot load (the only fully closable chain):

```
FUN_08000234 (boot) 
  └─ FUN_0801a6a8                         [decompiled.c:27]
       ├─ FUN_08019774                    clear 16×16B table in work struct
       ├─ FUN_08015154(0x0E000000, RAM_BUF, 0x2000)
       │    ├─ FUN_0801520c
       │    │    ├─ FUN_0801cb44(SRAM, RAM_BUF, 0x2000)  → FUN_0801cda4 (RAM payload)
       │    │    └─ FUN_0801ccbc(RAM_BUF, SRAM, 0x94)    → verify pass, error label on failure
       │    ├─ FUN_08019f1c (strcmp-like; args dropped by Ghidra)
       │    └─ FUN_08019ee8 (strcpy into descriptor+0x10, on compare failure)
       ├─ FUN_08019dd8                    empty stub
       ├─ FUN_0801a3ac                    SWI 0x0C wrapper + struct+0x30 = 0 + FUN_0801b730
       ├─ FUN_08013e38                    FUN_08013e80 + zero two 0x10-word arrays, byte +0x84, FUN_08013ec4
       ├─ FUN_08014028(0)                 clear 2 flag bytes
       ├─ FUN_08015af0(0)                 FUN_080152e8(0,1,4,0x500) graphics-style setup
       └─ FUN_0800310c(0)                 zero 4×3 halfword table, FUN_0801900c, struct field inits
```

Direction argument for Chain A: `FUN_0801a6a8` runs at boot, from the reset entry `FUN_08000234`, **before** any gameplay code. If its 8 KiB transfer wrote SRAM, every boot would overwrite the player's save with whatever the freshly zeroed work RAM contains — and the packet's cold-reload probe (`save_preserved_on_load: true`) shows the populated save survives a load. The coherent reading is: `FUN_0801cb44(desc[0]=SRAM, desc[1]=RAM, len)` **reads** SRAM into the RAM mirror at boot, and `FUN_0801ccbc` performs the SDK verify pass. Confidence: `CONFIRMED_STATIC` for the chain and call order; `HYPOTHESIS` (strong) for read-direction, because the payload body `FUN_0801cda4` is unrecovered and the decompiled text alone cannot exclude the reversed convention. How this caller mutates the in-RAM save struct before/after the transfer: before calling `FUN_08015154`, `FUN_0801a6a8` zeroes the head of its work struct (`*puVar1=0`, bytes at `+4,+5`, halfword at `+6`), writes `uRam04000000 = 0x1040` (a hardware register store, most plausibly DISPCNT-adjacent init, not a save field), zeroes ~24 scattered bytes at literal-derived offsets in the struct, and zeroes five 4-entry halfword arrays; after the transfer it lets the subsystem initialisers above run. **However:** the identity of this work struct (`_DAT_0801a7e4`) with the save RAM mirror (`_DAT_0801a818`) is not provable from the workspace files — the literal values are absent. The honest statement is: `FUN_0801a6a8` provably zeroes *a* large RAM work struct and provably loads the save; that the zeroed struct *is* the save mirror (cleared before the load fills it, the standard pattern) is `HYPOTHESIS`. No other caller is shown by the code to write any specific save field (offsets `0x20/0x24/0x28`) before a flush.

Chain B — write path (partially closable):

```
??? (gameplay trigger; no static caller in callgraph.json — jumptable dispatch)
  └─ FUN_080151d0
       ├─ FUN_0801cc1c(desc[1]=RAM_BUF, desc[0]=0x0E000000, desc[2]=0x2000)   byte copy RAM → SRAM
       └─ FUN_0801ccbc(desc[1], desc[0], 0x94)                                 verify; on failure store status + strcpy error label
```

`FUN_0801cc1c`'s direction is proven from its own body (param1 is read, param2 is written), so *if* the descriptor holds the boot call's values, `FUN_080151d0` is a verbatim flush of the RAM mirror to SRAM. Who sets the descriptor for this path, who calls it, and what gameplay event triggers it (lesson completion, menu save, auto-save) are all `UNKNOWN` from the given files: `callgraph.json` lists no caller, and the ROM's habit of ending nearly every function with an unrecovered jumptable call means the trigger is inside one of those dispatches. The descriptor-setup helper `FUN_08015154` is itself only called at boot, which suggests (hypothesis) the descriptor is set up once and both directions reuse it.

Chain C — non-boot callers of the helpers: none. Every save-cluster function's only static caller is in Chain A, except `FUN_080151d0` (none) and the generic `FUN_08019ee8`/`FUN_0801cf3c`/`FUN_0801cf9c`, whose other callers are unrelated string/memory utilities. There is no second SRAM entry point hiding elsewhere in the 147 functions: the `0x0E000000` literal occurs exactly once in the corpus.

### 3.5 How the in-RAM struct is mutated before flushing — summary

- Proven: at boot the work struct is zeroed at many offsets and defaults are installed (`FUN_0801a9a4`, called via `func_0x0801a9a4()` inside `FUN_0801a6a8`, writes `0x100`/`0` patterns into a 16-halfword window). A zeroed RAM struct is consistent with the populated `.sav` being 8170/8192 zero bytes.
- Proven: the flush, when it happens, is verbatim — no field packing, byte swapping, or encoding step exists between RAM and SRAM in either flavour of the path.
- Not proven / unknown: any gameplay-side writer of header words `0x20`, `0x24`, `0x28`. No function in the corpus can be tied to those offsets, because without the RAM mirror's base address, struct-relative writes elsewhere in the ROM cannot be matched to save offsets. This is the single biggest open item (Section 6 of the JSON: `open_questions`).

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic

- Bytes (hex): `50 4f 4b 45 4d 4f 4e 5f 54 41 4b 41 53 48 49 32` = ASCII `POKEMON_TAKASHI2`, offset `0x00`, length 16, no NUL terminator within the field (offset `0x10` onwards is zero padding in the populated sample, so as a C string in RAM it would be NUL-terminated by the following zeros).
- Verified in `.sav`: yes — present verbatim in `cap-01-future-1.sav`, absent (all `0xFF`) in the blank `cap-00-future-0.sav`. The blank image would therefore fail any magic gate, which is the expected "no save" state.
- Verified in code: partially. The string literal itself does not appear in the decompiled text (Ghidra corpus contains no string literals at all). The code-side evidence is circumstantial but real: the only string compare in the save cluster (`FUN_08019f1c`, strcmp-like) is invoked by `FUN_08015154` immediately after the transfer, with a `strcpy` fallback into the descriptor on mismatch. `verified_in_code` is therefore recorded as `false` in the JSON (argument recovery failed), with the hypothesis noted. Honest classification: magic is `CONFIRMED_VERIFIED` as a byte pattern in the save; its role as the load-time validity gate is `HYPOTHESIS`.

### 4.2 Checksum — exhaustive negative result

Candidate stored field: the only non-trivial word in the block is the `u32` at `0x28` (`0x084A1097`). Every standard candidate was computed over the full block and over sub-ranges, in Python, against both real files:

```
saves/cap-00-future-0.sav 32768 2d864c0b789a43214eee8524d3182075125e5ca2cd527f3582ec87ffd94076bc
 magic: b'\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff' u32@20/24/28: ['0xffffffff', '0xffffffff', '0xffffffff']
 bytes not 0/FF in 8K: []
 zero_count_8K: 0 FF_count_8K: 8192 tail_all_FF: True
  sum8=0x00000000 eq_stored_u32@0x28? False
  sum16=0x0000e000 eq_stored_u32@0x28? False
  sum32=0x001fe000 eq_stored_u32@0x28? False
  xor8=0x00000000 eq_stored_u32@0x28? False
  crc32=0xb4293435 eq_stored_u32@0x28? False
  crc32_excl_28_2C=0xe1174f33 eq_stored_u32@0x28? False
  sum_u16le=0x0000f000 eq_stored_u32@0x28? False
  sum_u32le=0xfffff800 eq_stored_u32@0x28? False
saves/cap-01-future-1.sav 32768 990bb388f1f752db6af6aa63ec33dffce51851a5d27d011fd38b75ad684f7b61
 magic: b'POKEMON_TAKASHI2' u32@20/24/28: ['0x1', '0x1', '0x84a1097']
 bytes not 0/FF in 8K: [('0x0', '0x50'), ('0x1', '0x4f'), ('0x2', '0x4b'), ('0x3', '0x45'), ('0x4', '0x4d'), ('0x5', '0x4f'), ('0x6', '0x4e'), ('0x7', '0x5f'), ('0x8', '0x54'), ('0x9', '0x41'), ('0xa', '0x4b'), ('0xb', '0x41'), ('0xc', '0x53'), ('0xd', '0x48'), ('0xe', '0x49'), ('0xf', '0x32'), ('0x20', '0x1'), ('0x24', '0x1'), ('0x28', '0x97'), ('0x29', '0x10'), ('0x2a', '0x4a'), ('0x2b', '0x8')]
 zero_count_8K: 8170 FF_count_8K: 0 tail_all_FF: True
  sum8=0x000000aa eq_stored_u32@0x28? False
  sum16=0x000005aa eq_stored_u32@0x28? False
  sum32=0x000005aa eq_stored_u32@0x28? False
  xor8=0x000000b8 eq_stored_u32@0x28? False
  crc32=0x47f0d428 eq_stored_u32@0x28? False
  crc32_excl_28_2C=0x411a96a0 eq_stored_u32@0x28? False
  sum_u16le=0x00005954 eq_stored_u32@0x28? False
  sum_u32le=0x207838dd eq_stored_u32@0x28? False
```

(All values above were recomputed from the `.sav` files with Python in this session, not copied from the pre-computed hexdump.)

Additional ranges tested in the same session (full block, `0x10..0x2000`, `0x20..0x2000`, `0x2C..0x2000`, `0x00..0x28`, each with sum16 and CRC32): no candidate equals `0x084A1097`, nor does any candidate appear stored at any other offset — there is no other non-zero, non-magic byte in the block that a digest could hide in. Two structural observations clinch the negative:

1. A digest over a block that is 99.7% zeros would be a near-constant function of the 22 non-zero bytes; the value at `0x28` has its top byte `0x08`, the signature of a GBA ROM address (`0x08000000` window: `0x084A1097` = ROM offset `0x4A1097`), not of an arithmetic checksum. The overwhelmingly likely reading is that the RAM struct at `+0x28` holds a **pointer into ROM** (e.g. to a data table or script) that was incidentally persisted by the verbatim flush. Persisted pointers are a hallmark of raw struct dumps.
2. The code side agrees: no checksum loop exists in the save cluster, and the post-transfer integrity step is a second transfer pass (`FUN_0801ccbc`) whose result is treated as a status/error, i.e. read-back verification.

Conclusion: **algorithm = none (no stored checksum)**. Formula, covered range, and stored offset are all "not applicable". Any fuzzing (Section 6) therefore needs **no checksum repair** — only the magic must remain intact, which is itself a testable hypothesis. Confidence: `CONFIRMED_VERIFIED` that none of sum8/sum16/sum32/xor8/CRC32 (full-block and tested sub-ranges, with and without the candidate word) is stored at `0x28`; `HYPOTHESIS` that no exotic/custom digest exists elsewhere (it cannot, observably — there is nowhere for it to be stored in this sample — but a custom digest that is only computed and compared in RAM during the unrecovered payload cannot be excluded from the payload's unseen body; if it existed and mattered, corrupted saves would be rejected, which Section 6 tests).

### 4.3 Decompiled proof excerpts

Descriptor setup and transfer (`FUN_08015154`, decompiled.c:2357):

```c
puVar1 = _DAT_080151bc;
*_DAT_080151bc = param_1;  puVar1[1] = param_2;  puVar1[2] = param_3;
func_0x0801520c();
iVar4 = func_0x08019f1c();              // strcmp-like, args dropped by Ghidra
if (iVar4 != 0) { func_0x08019ee8(uVar2, puVar1 + 4); puVar1[0xc] = 1; puVar1[0xd] = 1; }
*puVar1 = param_1; puVar1[1] = param_2; puVar1[2] = param_3;
*(undefined2 *)(puVar1 + 3) = 1;
```

Transfer + verify (`FUN_0801520c`, decompiled.c:2426; `FUN_080151d0` at :2399 is identical except for using `FUN_0801cc1c`):

```c
func_0x0801cb44(*_DAT_0801523c, _DAT_0801523c[1], _DAT_0801523c[2]);   // move desc[2] bytes
iVar3 = func_0x0801ccbc(puVar1[1], *puVar1, 0x94);                    // verify pass
if (iVar3 != 0) { *piRam08015240 = iVar3; func_0x08019ee8(uRam08015244, piVar2 + 8); }
```

Byte copy (`FUN_0801cc1c`, decompiled.c:5214): `*puStack_10 = *puStack_14;` in a count loop — param1 is the source, param2 the destination.

## 5. Complete Field Map Table

RAM Mirror Addr is `null`/unresolved for every field: the mirror base is `_DAT_0801a818`, whose value is not in the workspace. Offsets below are `.sav` file offsets (= SRAM offsets = RAM struct offsets, since the flush is verbatim). "Writers/Callers" names the transfer-level writer; field-level gameplay writers are unknown for the reasons in Section 3.5.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` | 16 | ascii | null (unresolved `_DAT_0801a818`+0) | Transfer path `0x08015154→0x0801520c→0x0801cb44`; field-level writer unknown (presumed struct initialiser / constant copy in RAM before flush via `0x080151d0→0x0801cc1c`) | Boot load `0x0801a6a8→0x08015154`; presumed magic gate via `0x08019f1c` (args unrecovered) | `cap-00`: `FF`×16 (absent); `cap-01`: `POKEMON_TAKASHI2` | `CONFIRMED_VERIFIED` (bytes); role as validity gate `HYPOTHESIS` | Mapped by direct byte inspection of both samples + sole SRAM transfer covering offset 0. Updated only by a full-block flush; never partially written (transfer is whole-block) |
| `0x0010` | 16 | bytes (zero padding) | null | Same transfer path | Boot load | Both samples: `00`×16 in `cap-01`; `FF`×16 in `cap-00` | `CONFIRMED_STATIC` | Zero in the only populated sample; plausibly the NUL terminator + reserved tail of the magic string field. Updated by full-block flush |
| `0x0020` | 4 | u32_le | null | Transfer path; field-level writer unknown | Boot load | `cap-01`: `0x00000001`; `cap-00`: `0xFFFFFFFF` (blank) | `CONFIRMED_VERIFIED` (value); semantics `UNKNOWN` | Direct `struct.unpack('<I')` of the sample. Candidates: format version (=1 is the classic version word) or a "save present/initialised" flag. Cannot be distinguished with one populated sample |
| `0x0024` | 4 | u32_le | null | Transfer path; field-level writer unknown | Boot load | `cap-01`: `0x00000001`; `cap-00`: `0xFFFFFFFF` | `CONFIRMED_VERIFIED` (value); semantics `UNKNOWN` | As above. Candidates: second version/flag word, slot state, or a boolean stored as u32. Not a generation counter on present evidence (no second sample showing an increment, and no backup copy for a counter to select between) |
| `0x0028` | 4 | u32_le (pointer-like) | null | Transfer path; field-level writer unknown (a RAM-side struct field holding a ROM address at flush time) | Boot load (would be reloaded into RAM and, if dereferenced, must point at ROM again — consistent with a persistent ROM pointer) | `cap-01`: `0x084A1097`; `cap-00`: `0xFFFFFFFF` | `CONFIRMED_VERIFIED` (value); "ROM pointer" reading `HYPOTHESIS`; "checksum" reading **rejected** (Section 4.2) | Value's top byte `0x08` places it in the GBA ROM window `0x08000000..0x09FFFFFF` (ROM offset `0x4A1097`). All checksum candidates computed in Python fail to match it. Updated by full-block flush of the RAM struct |
| `0x002C` | 8148 (`0x1FD4`) | bytes (zero body) | null | Transfer path | Boot load | `cap-01`: all `0x00` (8170 zero bytes in the block, of which this range is the bulk); `cap-00`: all `0xFF` | `CONFIRMED_VERIFIED` (observed zeros); internal field structure `UNKNOWN` | This is the unobserved payload region: lesson/progress/settings fields presumably live here as RAM struct members, but in this sample every one of them is at its zero value, so no sub-field can be delineated. Any finer claim would be fabrication. Updated by full-block flush |
| `0x2000` | 24576 (`0x6000`) | bytes (unused) | — (never transferred) | None | None | Both samples: all `0xFF`, never written | `CONFIRMED_VERIFIED` | Outside the sole `0x2000`-byte transfer. Reserved/unused SRAM space; a second slot could physically fit three more 8 KiB blocks here, but no code references them |

Field-map caveats that must not be lost: (a) with a single populated, near-empty sample, fields `0x20`/`0x24`/`0x28` are the *only* delineable payload fields — the report deliberately does not invent lesson-score/progress fields inside the zero body; (b) endianness is GBA-native little-endian, confirmed by the pointer-like word (`97 10 4A 08` reads as `0x084A1097` LE; BE would give `0x97104A08`, outside every GBA address window); (c) the header layout (magic, padding, then aligned u32s at `0x20`) is exactly a C struct with a 32-byte header, which corroborates the raw-struct-dump model.

## 6. Save Fuzzing & Counterfactual Verification Plan

General protocol for every target: copy `cap-01-future-1.sav` to a scratch image, apply exactly one mutation, load in the emulator from the paired save-state/boot flow, and record (i) whether the game boots to its normal state (compare against the packet's cold-reload baseline: populated save preserved, no revert to blank boot), (ii) any visible UI/lesson-state difference, (iii) whether the game re-writes SRAM (dump `.sav` after the session and diff — a byte-identical re-dump proves the mutated block was accepted and re-flushed verbatim; a reversion to the original bytes proves an in-RAM source of truth overrode it; a blanking proves rejection). **No checksum repair is required for any target** (Section 4.2: no stored checksum exists) — if any mutation below *is* rejected, that falsifies the no-checksum conclusion and the rejecting field must be re-investigated first. No paired `.ss` states exist in this workspace (`states/` is empty), so "reload from the paired save state" means cold-boot reload of the mutated `.sav`; that limitation is noted, not papered over.

| # | Offset | Size | Mutation | Checksum repair | Predicted observable effect (falsifiable) |
|---|---|---|---|---|---|
| F1 | `0x00` | 1 | Change `P` (`0x50`) → `Q` (`0x51`) in the magic | None (restore magic to revert) | If the magic is the validity gate (via `FUN_08019f1c` in `FUN_08015154`): save treated as absent — game boots as if blank, and a subsequent save re-creates the header. If boot behaviour is unchanged, the magic is decorative/a save-format marker only and the gate hypothesis is falsified |
| F2 | `0x00` | 16 | Fill magic with `0xFF` (blank header, body intact) | None | Stronger F1: fully "erased-header" save. Prediction: same as F1. If the game still loads progress (once progress exists), validity must be gated elsewhere (e.g. word at `0x20`) |
| F3 | `0x20` | 4 | `1` → `0`, then `1` → `2`, then `1` → `0xFFFFFFFF` (three separate runs) | None | If it is a version word: `2` or `0xFFFFFFFF` may be rejected/migrated (boot-as-blank or a version prompt), `0` may be treated as uninitialised. If it is a present-flag: `0` boots as no-save while `2` loads normally. Any run that changes lesson availability identifies the semantics |
| F4 | `0x24` | 4 | `1` → `0`, then `1` → `2` | None | Distinguishes flag vs. counter vs. second version word. If progress state (in a future non-empty save) follows this word, it is a state/mode field. No visible change in the current near-empty save is itself the prediction for a pure flag |
| F5 | `0x28` | 4 | `0x084A1097` → `0x08000000`, then → `0x00000000`, then → `0x084A1096` (−1) | None | If it is a dereferenced ROM pointer: `0x00000000` or an unaligned/wrong target should crash, hang, or corrupt the first screen/data that uses it; `0x08000000` (ROM start/header) should change behaviour (wrong data read). If nothing changes across all three, the word is never dereferenced after load (dead/persisted-by-accident field) and the pointer hypothesis weakens to "opaque persisted word" — but it remains *not* a checksum unless F1–F4-style rejection is also observed |
| F6 | `0x2C` | 8148 | Fill the whole zero body with `0xFF`; separately, fill with a repeating `0x01` pattern | None | If body fields are range-checked at load: `0xFF` fill may unlock/corrupt lesson state or be sanitised (watch the post-session re-dump: sanitisation shows the game clamping fields in RAM and re-flushing). If the game boots identically and re-dumps the mutated body verbatim, the body is trusted blindly — evidence for the raw-struct model |
| F7 | `0x1000` | 16 | Write ASCII `SECOND_SLOT_TEST` at the block midpoint | None | Tests whether the 8 KiB is one struct or two 4 KiB sub-blocks: if a later in-game save overwrites only half the block, the re-dump will show which half. Prediction under the single-block model: the marker survives a load untouched (never read as a field) and is wiped only in the sense that a flush rewrites the whole block from RAM (marker gone after any save) |
| F8 | `0x2000` | 8192 | Write a full copy of the populated block (magic included) at `0x2000` | None | Tests the no-second-slot conclusion: prediction — completely ignored at load (game still reads offset 0) and never written by any save. If the game instead finds/uses it after F1 corrupts slot 0's magic, a fallback slot exists and Section 2 must be revised |
| F9 | `0x0000` (whole file) | 32768 | Use the blank `cap-00` image, play, trigger any save opportunity, dump | None | Establishes the write trigger that static analysis could not close: the post-play dump shows whether/when `FUN_080151d0`'s flush fires, which fields leave zero, and whether header words `0x20/0x24` change — converting today's `UNKNOWN` field semantics into observed ones. This is the highest-value experiment in the plan |
| F10 | `0x20` | 4 | In a save produced by F9 with non-zero body: increment the word at `0x20` by 1 per boot cycle (edit, boot, dump; repeat ×3) | None | Directly tests the generation-counter hypothesis: if the game itself increments/compares this word across saves, selection or migration behaviour will show it; if the word is rewritten to a constant on every flush, it is a version/flag, case closed |

Predictions about RAM (for anyone with a debugger/emulator RAM watch, since the mirror address is unresolved): after boot load, an 8 KiB RAM region will contain `POKEMON_TAKASHI2` at its start — searching EWRAM/IWRAM for that ASCII string after boot directly yields the mirror base (`_DAT_0801a818`'s value), closing the report's main unknown in one step. A write breakpoint on SRAM `0x0E000000` during gameplay will likewise name the write trigger's call stack and close Chain B.
