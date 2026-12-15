# Hardware PPU X-Ray (`gbakit ppu split`)

> **[← Home](Home)** · **[Translation Starter Guide](Translation-Starter-Guide)** · **[Browser Workbench Guide](Workbench-Guide)** · **[Hardware MMIO](Ghidra-Hardware-MMIO)**

**`gbakit ppu split`** takes a live snapshot of GBA video memory (**VRAM**, **PRAM**, **OAM**, and **LCD I/O**) from an emulator and renders each hardware PPU layer (**`BG0`–`BG3`** and **`OBJ` sprites**) into its own transparent RGBA PNG alongside the full composited `240 × 160` frame.

---

## 1. How the GBA PPU Composites a Frame

The Game Boy Advance Picture Processing Unit (`240 × 160` native resolution) builds every frame from four memory-mapped regions:

| Memory Region | Bus Address | Size | Hardware Role |
| --- | --- | ---: | --- |
| **LCD I/O Registers** (`io.bin`) | `0x04000000` | `1 KiB` (`0x400`) | Display mode (`REG_DISPCNT`), layer enables (`BG0`–`BG3`, `OBJ`), `BGxCNT` tile/map base & priority, `BGxHOFS`/`BGxVOFS` scroll offsets, affine parameters, windows, and color blending |
| **Palette RAM / PRAM** (`pram.bin`) | `0x05000000` | `1 KiB` (`0x400`) | 512 **BGR555** colors: 256 BG colors (`0x05000000..0x050001FF`, 16 banks of 16 colors in 4bpp) + 256 OBJ sprite colors (`0x05000200..0x050003FF`) |
| **Video RAM / VRAM** (`vram.bin`) | `0x06000000` | `96 KiB` (`0x18000`) | `64 KiB` BG tile/screenblock data (`0x06000000..0x0600FFFF`) + `32 KiB` OBJ sprite tile data (`0x06010000..0x06017FFF`), or bitmap framebuffers in Modes 3–5 |
| **Object Attribute Memory / OAM** (`oam.bin`) | `0x07000000` | `1 KiB` (`0x400`) | Up to **128 hardware sprites** (coordinates, size/shape, flip, priority, palette bank, tile index) interleaved with 32 affine rotation/scaling matrices |

Capturing these four regions on any frame gives `gbakit ppu split` everything needed to reconstruct the exact hardware frame and isolate each layer with true alpha transparency.

---

## 2. Step 1 — Capture a Snapshot from mGBA

### Option A: Copy-Paste mGBA Lua Script (Fastest & Exact)

1. Open your `.gba` ROM in **mGBA** and advance to the exact screen (title screen, HUD, dialogue box, or boss fight) you want to inspect.
2. Open **Tools → Scripting…**, paste the script below into a file (e.g., `dump_gba_ppu.lua`), and click **File → Load Script…**:

```lua
-- dump_gba_ppu.lua
-- Captures GBA VRAM (96 KiB), PRAM (1 KiB), OAM (1 KiB), and LCD I/O (1 KiB) on the next frame.

local done = false

local function writeBin(path, data)
  local f = assert(io.open(path, "wb"))
  f:write(data)
  f:close()
end

callbacks:add("frame", function()
  if done then
    return
  end
  done = true

  writeBin("io.bin",   emu:readRange(0x04000000, 0x00400)) -- 1 KiB LCD I/O
  writeBin("pram.bin", emu:readRange(0x05000000, 0x00400)) -- 1 KiB Palette RAM
  writeBin("vram.bin", emu:readRange(0x06000000, 0x18000)) -- 96 KiB VRAM
  writeBin("oam.bin",  emu:readRange(0x07000000, 0x00400)) -- 1 KiB OAM

  console:log("Captured GBA PPU snapshot: vram.bin (96 KiB), pram.bin (1 KiB), oam.bin (1 KiB), io.bin (1 KiB)")
end)
```

mGBA writes `vram.bin`, `pram.bin`, `oam.bin`, and `io.bin` into its current working directory on the very next frame.

### Option B: Manual Dump via *Tools → View Memory* (No Scripting)

If you prefer mGBA's GUI without Lua:

1. Pause emulation on your target frame (**Emulation → Pause**).
2. Open **Tools → View Memory…**.
3. Use **Save…** (or select region + export) for each of the four regions:
   - **I/O:** Start `0x04000000`, Size `0x400` → save as `io.bin`
   - **Palette RAM:** Start `0x05000000`, Size `0x400` → save as `pram.bin`
   - **VRAM:** Start `0x06000000`, Size `0x18000` → save as `vram.bin`
   - **OAM:** Start `0x07000000`, Size `0x400` → save as `oam.bin`

---

## 3. Step 2 — Split Layers with `gbakit ppu split`

Pass your four dumps into `gbakit ppu split`:

```bash
gbakit ppu split \
  --vram vram.bin \
  --pram pram.bin \
  --oam oam.bin \
  --io io.bin \
  -o layers/ --force --json
```

*(`--io` is optional, but strongly recommended so `gbakit` reads the exact `REG_DISPCNT` mode, `BGxCNT` tile/screen bases, scroll registers, and layer enables.)*

### Output Files in `layers/`

| Output File | Contents | Alpha / Transparency |
| --- | --- | --- |
| `layers/composite.png` | Full `240 × 160` PPU-composited frame matching hardware layer priorities | Opaque backdrop color (`PRAM[0]`) + all enabled layers |
| `layers/bg0.png` | `BG0` background layer rendered with its tile/map base, scroll, and palette | True hardware transparency where color index `0` or disabled |
| `layers/bg1.png` | `BG1` background layer | True hardware transparency |
| `layers/bg2.png` | `BG2` background layer (text, affine, or bitmap depending on `DISPCNT` mode) | True hardware transparency |
| `layers/bg3.png` | `BG3` background layer | True hardware transparency |
| `layers/obj.png` | Active `OAM` hardware sprites rendered with flips, sizes, and OBJ palettes | True hardware transparency everywhere no opaque sprite pixel is drawn |

Because every layer PNG preserves **true hardware alpha**, you can stack `bg0.png`..`bg3.png` and `obj.png` directly in GIMP, Aseprite, Photoshop, or a visual diff tool without manual chroma-keying.

---

## 4. Common Uses in Translation & Modding

- **Find out whether UI text is a BG tilemap or OAM sprites:** Before hunting in the ROM for a menu label or title logo, split the frame to see immediately whether the text lives on `bg0.png`..`bg3.png` or `obj.png`.
- **Visual QA after patching:** Capture a before/after snapshot of your translated dialogue box or title screen and diff the exact layer (`bg0.png` or `obj.png`) to confirm zero stray pixels, palette glitches, or shared-tile corruption.
- **Verify runtime palettes & priorities:** Confirm which 16-color BGR555 sub-palette bank a HUD or sprite actually uses at runtime before running `gbakit gfx replace --palette-offset ...`.

---

## Related

- **[Translation Starter Guide](Translation-Starter-Guide)** — full workflow including `assets tile-usage` and `ppu split` QA
- **[Browser Workbench Guide](Workbench-Guide)** — preview palettes, 4bpp/8bpp tilesets, and composite tilemaps in your browser
- **[Hardware MMIO](Ghidra-Hardware-MMIO)** — reference table of GBA `REG_DISPCNT`, `BGxCNT`, DMA, and PPU registers
