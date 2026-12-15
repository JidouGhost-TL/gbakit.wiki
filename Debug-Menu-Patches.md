# How Debug-Menu Micro-Patches Work

> **Authoritative 90-Title Registry:** For the complete alphabetical catalog of all **90 clean-room verified debug-menu micro-patches** (Waves 1–15) plus 9 Ghidra-verified on-screen assertion/error handlers, see **[Debug Menus](Debug-Menus)**.

The `gbakit` project (`gba-patches`) embeds **90 clean-room verified debug-menu micro-patches** across retail Game Boy Advance software. Every patch is reverse-engineered strictly from local retail ROM binaries and static Ghidra control-flow analysis — never external decompile repositories or proprietary SDKs — and verified live in headless mGBA with exact frame stepping, RGB palette checks, and gamepad input responsiveness tests.

---

## CLI Usage

```bash
# List all 90 embedded verified debug-menu micro-patches:
gbakit patch list-debug-menus [--json]

# Dry-run / verify compatibility (checks ROM game code, revision, and expected original bytes):
gbakit patch test zelda_alttp.gba [--json]

# Auto-detect cartridge game code from the AGB header and apply the micro-patch:
gbakit patch debug-menu castlevania_aos.gba -o castlevania_aos_debug.gba
```

*(Need to install `gbakit` first? See **[Getting Started](Getting-Started)**.)*

---

## Re-Enablement Hook Techniques

GBA developers used a handful of recurring ARM/Thumb architecture patterns to hide or disable debug menus before retail release. Because the underlying menu code and tile assets usually remain intact in the ROM, re-enabling them typically requires only a **2-to-12-byte** change (14–55 bytes as an IPS patch):

| Hook Type | Mechanism | Typical Payload | Engine Example |
| --- | --- | --- | --- |
| `thumb_imm_scene_override` | Override initial scene ID register (`movs r0, #debug_scene`) | 2 bytes | Konami (*Castlevania: Aria of Sorrow*, *Harmony of Dissonance*), Rocket Company (*Dino Device 2*), Nintendo/Capcom (*The Legend of Zelda: ALttP*, *Super Mario Advance*, *WarioWare*) |
| `thumb_imm_mode_override` | Override initial boot mode index (`movs r0, #debug_mode`) | 2 bytes | Konami (*ESPN Golf*), Taito / Jupit (*Jurassic Park Tour*), Nintendo (*Metroid: Zero Mission*) |
| `thumb_branch_nop_override` | Replace conditional branch (`beq`/`bne`) with Thumb `nop` (`0x46C0` / bytes `C0 46`) | 2 bytes | Nintendo / AlphaDream (*Hamtaro: Rainbow Rescue* `A84E`) |
| `thumb_branch_bypass` | NOP conditional developer-check branch (`bne` → `nop`) to fall through into a debug proc | 2 bytes | Intelligent Systems (*Fire Emblem: The Sacred Stones* `BE8E`) |
| `thumb_branch_override` | Force unconditional branch (`b`) or NOP a developer flag check | 2 bytes | *American Bass Challenge* (`AABE`), Intelligent Systems (*Advance Wars 2* `AW2E`, *Fire Emblem* `AE7E`) |
| `thumb_bl_redirect` | Redirect a Thumb `bl` boot-initializer call to the debug launcher | 4 bytes | *Dragon Ball Z: The Legacy of Goku II*, *Oriental Blue*, *Wade Hixton's Counter Punch* |
| `task_descriptor_override` | Redirect root scene/task descriptor table pointer | 2–4 bytes | Matrix / TOSE (*Final Fantasy IV Advance*), Digital Eclipse (*Spyro: Season of Ice*) |
| `func_ptr_table_triplet` | Replace a 12-byte function-pointer triplet `{init, tick, draw}` | 12 bytes | Natsume (*Car Battler Joe*) |
| `thumb_bl_ewram_script_patch` | Hook an LZ77 script-loader `bl` to flip a retail debug-flag gate in EWRAM after decompression | ~30–40 bytes | *Samurai Evolution* (`AECJ`), *Beast Shooter* (`AH5J`) |

### Anatomy of a 2-Byte Thumb Micro-Patch

In Thumb-1 machine code (little-endian 16-bit instructions), loading an immediate into `r0` is `movs r0, #imm8` (`0x2000 | imm8`), and a `nop` is `mov r8, r8` (`0x46C0`, stored as bytes `C0 46`). For example:

- **Scene override (`AZLE`, *The Legend of Zelda: ALttP*):** At file offset `0x0000B1BE`, replacing `ldrb r0, [r0]` (`00 78`) with `movs r0, #3` (`03 20`) boots straight into Mode 3.
- **Branch override (`AE7E`, *Fire Emblem*, `thumb_branch_override`):** At file offset `0x000125FC`, replacing `bne +6` (`03 D1`) with `nop` (`C0 46`) falls through into the developer debug proc.
- **Branch bypass (`BE8E`, *Fire Emblem: The Sacred Stones*, `thumb_branch_bypass`):** At file offset `0x00009A10`, replacing the conditional `bne` guard with `nop` (`C0 46`) forces `Proc_Goto(proc, 0x12)` into the developer debug menu.

Because `gbakit patch test` checks the **expected original bytes** at every patch offset before applying, it will safely refuse mismatched ROM revisions or already-patched dumps instead of corrupting the image.

---

## See Also

- **[Debug Menus](Debug-Menus)** — complete authoritative 90-title catalog (Waves 1–15) + 9 Ghidra-verified assertion/error handlers.
- **[Button-Combo Cheats](Button-Combo-Cheats)** — 193 counterfactually verified retail button-combo cheats (no patching required).
- **[Interactive Debug Gallery ↗](https://jidoughost-tl.github.io/gbakit/debug-menus.html)** — screenshots and metadata for all 90 verified debug menus.
