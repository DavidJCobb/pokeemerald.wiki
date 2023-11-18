
Game Freak didn't want to have to directly manipulate the GBA's graphics at the hardware level in order to display their various menus and dialog boxes, so they wrote a large amount of code to try and move that stuff out of view and build things at a higher level of abstraction. However, they couldn't fully escape the GBA's hardware limitations. It takes at least a basic familiarity with GBA graphics programming in order to build menus without running headfirst into those limitations.

Here, we'll be focusing on how the GBA handles background layers and screen effects, as these are the graphics features you'll be working with the most when building menus. A lot of the game's menus don't use any sprites at all; just background layers.

## Background layers

The Game Boy Advance has four *background layers* and one *object layer*. The object layer is used for sprites, and the background layer is generally used for tiled graphics. The GBA can use up to sixteen palettes at a time for the background, each of which can have sixteen colors.

When you hear the word "tile," you likely think of the 16x16px grid cells that the overworld and its maps are divided into; these are the basic unit of measure for movement. In reality, however, tiles within the GBA's hardware are 8x8px. The overworld's 16x16px map tiles are displayed on two of the GBA's background layers, with four background tiles on each layer arranged to form a larger 16x16px square.

![An example of overworld tiles being composed of 8-by-8-pixel BG tiles. Overworld tiles use two layers, allowing Game Freak to avoid duplicating graphics for when things like treetops appear overtop of varying terrain.](https://github.com/DavidJCobb/pokeemerald/assets/831497/29994fd6-433f-4bbe-a913-d6c0aa2adb79)

Although hardware tiles are smaller than map tiles, they still work very similarly. Backgrounds consist of two main components: the **tileset**, which defines what tiles are available to draw, and the **tilemap**, which defines the background layer's actual content as a grid that tiles can be stamped into. Each entry in the tileset is a collection of pixel data, while each entry in the tilemap is the ID of a tileset entry along with some other information (e.g. what color palette to use for the tile; whether to flip the tile horizontally or vertically; etc.).

(Sometimes, including in Game Freak's code, the tileset is referred to as **character data** and its tiles as **characters**. The usual graphics mode &mdash; 16-color tiles &mdash; is sometimes called "text mode.")

VRAM can hold up to 1024 tile graphics in the tileset. The GBA's screen resolution is 240x160px, but background layers are typically 256x256px using Game Freak's settings.

* If you were to store a 256x256px image at four bits per pixel, it'd take up 32KB. Four such images would be 128KB.
* A tileset defining 1024 tile graphics, each 8x8px at four bits per pixel, is 32KB. A 256x256px tilemap (using two bytes per tile) is 2KB, so four such tilemaps is 8KB. This means that the GBA's VRAM layout can store four 256x256px images sharing a tileset using just 40KB, nearly a third of the space used by the non-tiled approach.

If you design your graphics right, you can pack a lot of artwork into a small amount of space! Here's the screen where you choose your starter: on the left, a full screen capture; on the right, just the background layers (excluding textboxes and similar); and on the bottom right, the tileset used for those graphics.

![An example of how tiles work via the starter Pokemon selection screen, as described.](https://github.com/DavidJCobb/pokeemerald/assets/831497/580e0f96-118a-4b41-9a75-cab13c59f4f3)

An interesting property of background layers is that even their smallest size is larger than the GBA's screen resolution. Why would there be room for things that get cut off the edge of the screen? Because background layers can actually be moved around the screen. If you think about a side-scrolling tile-based game like Super Mario Bros., the game will often update portions of the tilemap that are off-screen, and smoothly scroll the background layer as Mario walks forward. The GBA can do the same thing. Some of Game Freak's UI designs use this effect to smoothly animate tile-based widgets, such as by having them slide onto the screen instead of just popping into existence. Some other UI designs use background scrolling as a way to let Game Freak set up the graphics in a "fire and forget" sort of way; the main menu, for example, works by drawing all available menu items even if they blow past the screen bounds, and scrolling the menu works by just scrolling the background layer.


## DMA transfers and I/O registers

How does the game actually tell the GBA hardware to draw things?

In order to transfer graphics data to VRAM, the console needs to use DMA, or **direct memory access**. This is a specialized data transfer feature that temporarily shuts off the CPU (including its ability to respond to hardware events) in order to rapidly copy data to a target location, including locations in VRAM. When these copies are set up properly, they can be so fast as to let you modify background layer information *while the hardware is drawing the next frame*: you can modify things between each row of pixels, each "scanline," to do [effects like wavy distortions](https://github.com/pret/pokeemerald/blob/master/include/scanline_effect.h).

(If you've messed around with GameShark or Action Replay codes before, you may have heard of "DMA" as an anti-cheat measure applied to Pokemon GBA games. You've likely found "anti-DMA" codes that disable these protections in order to allow you to tamper with your savedata. These references to "DMA" are actually a misuse of the term, however. The anti-cheat measure in question would more accurately be called [ASLR](https://en.wikipedia.org/wiki/Address_space_layout_randomization), and it has nothing to do with DMA at all.)

We don't need to know terribly much about using DMA in order to make menus, but it's worth at least knowing the basic meaning of the term. Pokemon Emerald's code has functions we can use to send tile data to the screen without needing to know how to use DMA ourselves, but some of the game's menus use DMA function calls to clear VRAM when they're opened, so it's good to know what DMA is just so those calls aren't a complete mystery.

What's more important to understand are the GBA's **I/O registers**. These are special memory locations that can be used to communicate with the hardware directly. For example, memory location 0x04000010 is known as `BG0HOFS`, and controls the horizontal offset (shift in position) of background layer 0. Each register holds only a single number, but some registers encode multiple pieces of information, using individual bits in the stored number. We're going to be looking at some of these I/O registers in the next sections, in order to understand some of the visual effects that Game Freak uses in their menus. Most I/O registers are handled automatically by Game Freak's UI code, but there are some I/O registers that they use manually.


### Screen color effects

The GBA can perform two types of full-screen blending: brightness changes, and alpha transparency. It can only perform one screen effect at a time, and the effect is controlled through a handful of I/O registers.

The `BLDCNT` register allows us to choose the effect type, the destination layers, and (for alpha blending) the source layers. When using alpha blending, the `BLDALPHA` register controls the opacities of each layer. When using brightness changes, the `BLDY` reigster controls the brightness in increments of 16 RGB units (so, specifying 4 would brighten or darken the image by 64).

These effects can be useful. The Options menu, for example, uses a screen effect to darken the list of options, and then cuts a hole in the screen effect in order to highlight the option you currently have focused. But wait, how do we "cut a hole" into a full-screen blend effect?


### Screen windows

**TODO: WRITE ME**

**TODO:** Once we have this section written up, we'll have covered all of the most important GBA hardware-level stuff for background layers. Then, we can move on to Game Freak's abstractions: background templates and functions for manipulating background layers; windows (as in paint windows, not screen windows); and text printers. Those should all go in the next section. The section after that should be a tutorial on making a basic menu that just prints "Hello, World!" in a framed window. Said tutorial can go over the different setup and teardown steps for various menus, as well as how to listen for input.