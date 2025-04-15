
* You can create tilemapped graphics using Tilemap Studio.

* The palette to use, and the base tile ID (relative to the `charMapBase`), must be embedded in the tilemap graphic itself. These cannot be controlled by code at run-time. (The `baseTile` setting on BG layers only applies to `LoadBgTiles`, which loads uncompressed tiles. We're generating compressed tilemaps.)

  * Incidentally, this also means that if you want multiple tilemapped graphics to exist in the same `charMapBase` (and doing it any other way would be wasteful), then the process within Tilemap Studio becomes a bit cumbersome:

    * When generating a tilemap from an image ("Image to Tiles"), set the "Start at ID" to the hexadecimal tile ID (within the current `charMapBase` to start from. This of course means that if you want two tilemaps to appear one after the other in VRAM, you'll need to use Tilemap Studio to check how many tiles are in the first of them.

    * After initial generation, Tilemap Studio will display the image as if the tiles were numbered from 0x00, but it *will* have honored the settings you chose: if you save the tilemap and reload it, Tilemap Studio will then load the tiles to 0x00, but the tilemap itself will reference the shifted indices, resulting in a garbled display. You can use `Tools > Shift Tileset...` to shift the loaded tileset so that it lines up with what the tilemap expects.

* Tilemap Studio mangles palettes for all graphics you pass into it, and this must be corrected manually:

  * When using "Image to Tiles" to convert a PNG, etc., to a tilemap, the program sorts all palette colors by brightness, optionally allowing you to force a specific color to the start of the palette (which is necessary for you to control transparency). Therefore, you *must* export a palette file when using "Image to Tiles" (the bottom options control palette export).

  * The exported palette file must be JASC-PAL, but Tilemap Studio incorrectly generates 256-color files. You can hand-edit the files -- change the color count at the top from `256` to `16`, and then delete all but the last 16 colors in the file.

* Tilemap Studio appears to be abandonware. Don't bet on any of this ever being fixed.

* Hand-editing color palettes: the GBA uses 15-bit colors (i.e. 5-bit color channels), so all color channel values must be multiples of 8 at run-time. The tools that generate/convert/compile/etc. your graphics for you will round colors as needed.

* Loading tilemapped graphics: Code like the following will pull the data into your source file: `scaninc`, part of the build process, will detect the `.lz` paths and LZ4-compress your graphics for you. You can then load the graphics into VRAM via `LZ77UnCompVram(sTitleScreenArtBgFrontGfx, some_pointer)` where `some_pointer` is the raw memory address (which must be in VRAM) to load to.

  Using my VRAM helpers, generally `(void*) (BG_VRAM + offsetof(VRAMTileLayout, back_tiles))` works for tiles. Remember that you need to load both the tile graphics and the tilemap this way.

```c
static const u32 sTitleScreenArtBgFrontGfx[]     = INCBIN_U32("graphics/lu/title_screen/art_front_tiles.4bpp.lz");
static const u32 sTitleScreenArtBgFrontTilemap[] = INCBIN_U32("graphics/lu/title_screen/art_front_tiles.bin.lz");
```

* You also need to load the palette: `LoadPalette(sPokemonLogoPalette, BG_PLTT_ID(0), sizeof(sPokemonLogoPalette))`.

  * For loading multiple palettes, `INCBIN_U16` and friends can accept a comma-separated list of file paths, and it'll arrange the data consecutively. You can then call e.g. `LoadPalette(sMyPalettes, BG_PLTT_ID(5), 2 * PLTT_SIZE_4BPP)` to load the two palettes at `sMyPalettes` to BG palettes 5 and 6.

## Title screen

* The Pokemon logo on the title screen is a 256-color affine BG. It being 256 colors means that its tile graphics are double-sized (the tilemap is normal-sized), and it being "affine" means that it can be translated, rotated, and scaled. (In practice, Game Freak just translates it. Seems pointless, but eh.) You can't set any individual BG layer as affine; rather, there's a console-wide "BG mode" which indicates whether BG2 is affine and BG3 is forcibly disabled, or whether BG2 and BG3 are both affine. (The same "BG mode" also allows for displaying full bitmaps instead of tile-based BG layers, but we don't really care for that right now.)

  * Fortunately for us, this particular graphic doesn't actually *use* all 256 colors, or it'd consume the entirety of the BG palette space!

* The copyright notice, game sub-title ("Emerald Version"), and "Press Start" are all sprites -- multiple sprites for each, arranged in tandem, since there are limits on how big a sprite can be.

## Effects

* You can replace a single palette in memory using code like the following. The vanilla title screen uses it to animate Rayquaza's glowing markings via color cycling. We are here overwriting color #15 in palette #14.

```c
u16 color = RGB(r, g, b);
LoadPalette(&color, BG_PLTT_ID(14) + 15, sizeof(color));
```

* The title screen writes a 16-bit color to `gPlttBufferFaded[0]` to forcibly paint a solid color over the whole BG, as part of flashing color effects as the Pokemon logo enters the view. I am not altogether sure what makes this work, or what makes it *stop* working once it's time for the effect to be finished.

  * In general, a lot of title screen machinery was written without using most of Game Freak's BG library, among other struggles.