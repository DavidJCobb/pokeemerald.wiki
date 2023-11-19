In the last part of this guide, we covered the basic concepts that come into play when displaying the kinds of GBA graphics that Game Freak uses in their menus. Now, it's time to review the systems that Game Freak has built on top of those.

## Backgrounds

We know that there are four background layers, each with its own tilemap. We also know that background layers can be moved around the screen. What other attributes can a background layer have? Here's a few:

* Different layer sizes, up to 512x512px for the background mode Game Freak uses
* Priority values, to control which layers go overtop of which other layers
* The ability to have 256-color background layers, though such layers' tilemaps would consume more space in VRAM
* An optional offset, which is applied when the tilemap specifies a tile ID from the tileset (the offset is added)
* The location of the tilemap itself within VRAM
* Whatever "mosaic" is supposed to be

All of this information would have to be communicated to the GBA via I/O registers. Ditto for which layers are even visible right now, and for their positions on-screen. Using I/O registers is a bit of a clunky way to handle all of this, however. What's more: I/O registers are write-only, so there's no way to see what values are already in them. This is why Game Freak built [a collection of structs and functions](https://github.com/pret/pokeemerald/blob/master/gflib/bg.h) that they use to manage the background layers and their tilesets.

You'll generally start by defining an array of `BgTemplate` structs, which you'll use to configure the background layers you plan on using. Here's the list for the options menu, with some formatting added:

```c
static const struct BgTemplate sOptionMenuBgTemplates[] =
{
    {
        .bg = 1,
        .charBaseIndex = 1,
        .mapBaseIndex  = 30,
        .screenSize    = 0,
        .paletteMode   = 0,
        .priority      = 0,
        .baseTile      = 0
    },
    {
        .bg = 0,
        .charBaseIndex = 1,
        .mapBaseIndex  = 31,
        .screenSize    = 0,
        .paletteMode   = 0,
        .priority      = 1,
        .baseTile      = 0
    }
};
```

You'll notice that they're not actually defined in order. The definition for background layer 0 comes after the definition for background layer 1; that's what that `bg` field indicates. Here are all of the possible fields:

<dl>
   <dt><code>bg</code></dt>
      <dd>The background layer that this template is for. Must be in the range [0, 3].</dd>
   <dt><code>charBaseIndex</code></dt>
      <dd>A value in the range [0, 3]; this specifies which of the four background tilesets this background layer should use. Actually, that's not <em>entirely</em> true. A background tileset can have 512 entries, but a tile in the tilemap can specify tile IDs in the range [0, 1023], so this specifies the <em>two</em> tilesets that this background layer can use.</dd>
   <dt><code>mapBaseIndex</code></dt>
      <dd>This controls where in VRAM this layer's tilemap is located, in increments of 2KB (so, a value of <code>2</code> is an offset of 4KB).</dd>
   <dt><code>screenSize</code></dt>
      <dd>An enum defining the background size. When the GBA is set to use text mode for backgrounds, as it is for most of Pokemon's gameplay, then 0 means 256x256px, 1 means 512x256px (tall), 2 means 256x512px (wide), and 3 means 512x512px.</dd>
   <dt><code>paletteMode</code></dt>
      <dd>A value of 0 indicates a 16-color background layer, which is usually what we want. A value of 1 indicates a 256-color background layer.</dd>
   <dt><code>priority</code></dt>
      <dd>A value in the range [0, 3]; this controls the order in which background layers display. Lower values display on top of higher values.</dd>
   <dt><code>baseTile</code></dt>
      <dd>This is a convenience value used by Game Freak's background layer functions. When you use those functions like `LoadBgTiles` to load tiles into a layer's tileset(s), those functions need to be told where in the tileset to place the new tiles... and whatever value you pass, the layer's <code>baseTile</code> will be added to it.</dd>
</dl>

There are some important considerations to be aware of.

The <code>mapBaseIndex</code> needs to be chosen so that your different background layers don't try to put their tilemaps in the same place; otherwise, one layer's tilemap will accidentally overwrite the other layer's tilemap. If you leave the layer sizes all at 256x256px (<code>screenSize</code> set to <code>0</code>), as Game Freak generally does, then avoiding that problem is as easy as just giving each background layer a different number for <code>mapBaseIndex</code>, counting up from 0; this is because <code>mapBaseIndex</code> is in increments of 2KB, and a 256x256px layer's tilemap takes up exactly 2KB of space. However, doubling the layer size (to tall or wide) will double the tilemap size, so you'll need to adjust the <code>mapBaseIndex</code> values to compensate for that. For example, if layer 0 is 256x512px (double-size) and layer 1 is 256x256px (single-size), then you'll need to use map base indices 0 and 2, skipping 1, because that first layer will take up two spots.

Looking back at the options menu's <code>BgTemplate</code>s, we see that they define two different layers with different <code>mapBaseIndex</code> values. Layer 1 is set to display overtop of layer 0, but otherwise, there's not much that differs between the two.

### Functions that manipulate backgrounds

Here are some commonly used functions for manipulating backgrounds that have been set up through Game Freak's systems.

<dl>
   <dt><code>void ShowBg(u8 bg)</code> and <code>void HideBg(u8 bg)</code></dt>
      <dd>These show or hide the specified BG layer.</dd>
   <dt><code>void InitBgsFromTemplates(u8 bgMode, const struct BgTemplate *templates, u8 numTemplates)</code>
      <dd>Uses a list of <code>BgTemplate</code>s to set up the GBA's background layers. You'll want to pass <code>0</code> for <code>bgMode</code>. The <code>templates</code> argument should be the name of your list variable; no ampersand needed. If your list variable is named <code>sMyCoolBackgroundList</code>, then <code>numTemplates</code> should be <code>ARRAY_COUNT(sMyCoolBackgroundList)</code>.</dd>
   <dt><code>s32 ChangeBgX(u8 bg, s32 value, u8 op)</code> and <code>ChangeBgY</code></dt>
      <dd>These functions allow you to move the background around. The <code>op</code> should be <code>BG_COORD_SET</code>, <code>BG_COORD_ADD</code>, or <code>BG_COORD_SUB</code>. I/O registers are read-only, but these functions remember the values they've written in, so as long as you use them, you can read, add, or subtract the background's coordinates. Of course, even some of Game Freak's code ignores these functions and writes to the I/O registers directly, so when your menu opens, you should begin by using <code>BG_COORD_SET</code> to force each of your background layers to position (0, 0). The options menu does that for all four menus even though it only uses two of them.</dd>
</dl>


## Windows

Not to be confused with the GBA's hardware-level screen windows, Game Freak has a "window" system that allows you to draw arbitrary graphics, most notably text.

Think about text in the Pokemon GBA games versus text in the classic Game Boy and Game Boy Color games. The old games used a monospaced font where each symbol fit exactly inside of an 8x8px tile, so they could just load the character set into the VRAM tileset and then reference characters within the tilemap. However, the GBA games were the first to use a proportional font, where the width of each symbol varies, and they didn't burn an entire tile on each character: a lowercase I and a lowercase L would appear flush against each other, sharing on-screen tiles if necessary. This of course means that wherever text is being drawn, every tilemap entry needs its own, unique, tileset entry: if you take a screenshot of some text from Pokemon Emerald and cut out a random 8x8px tile, odds are you're going to end up with a unique fragment of sliced letters that isn't repeated anywhere else on-screen. If you're displaying text in a 5x2-tile region, you'll need 5 times 2 = 10 tiles in the tileset to draw that text onto.

That is the problem that Game Freak's window system is meant to solve. A window defines a rectangular area in a background layer where Game Freak plans on drawing text or similarly arbitrary graphics, and the window system will reserve as many tiles as that rectangular area needs.