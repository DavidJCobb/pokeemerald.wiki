Pokemon Emerald features a wide variety of visual effects that stretch the limits of what a Game Boy Advance's hardware can achieve. Here are a few examples:

<img width="240" height="160" alt="The player stands in a dark cave after having used Flash. A vignette effect blacks out the edges of the screen, with the player able to see the map only through a circular hole in the darkness." src="https://github.com/user-attachments/assets/432fc92f-3be1-44e9-a5f3-9d37197f06f4" />

<img width="240" height="160" alt="The player begins a battle against Sidney, of the Elite Four. As part of the battle intro, the screen fades to white &mdash; not all at once, but rather with the fade spreading outward from the center of the screen." src="https://github.com/user-attachments/assets/8c05b49f-f169-4220-856d-de422acdbcd9" />

<img width="240" height="160" alt="The player gets into a wild battle while surfing through the seas. The screen is distorted with a wavy effect, as if the player is suddenly seeing the environment through turbulent water." src="https://github.com/user-attachments/assets/f6eaa7cc-db89-47f8-9a84-709597f0a8d4" />

The Game Boy Advance is capable of brightening or darkening rectangular areas of the screen by a flat brightness adjustment. How is the first screenshot darkening a non-rectangular area of the screen to a pitch-black shade? How is the second screenshot lightening parts of the screen based on how far they are from the center? And what is even happening in that third screenshot?

The short answer is that using clever programming trickery, it's possible to interrupt the Game Boy Advance while it's physically controlling the colors of pixels on the screen. Each row of pixels, or <dfn>scanline</dfn>, gives you a chance to run a small, fast piece of code. This code can change the screen configuration out from under the Game Boy Advance, allowing you to desynch the configurations for two different rows of pixels.

The long answer is the `scanline_effect.h` header in this repo, and the `scanline_effect.c` implementation.

## Scanline effects

It's possible to configure the Game Boy Advance's visual output using I/O registers, [as documented on GBATEK](https://problemkaputt.de/gbatek.htm#gbalcdvideocontroller). Normally, the effects of these registers apply to the entire screen.

It's also possible to configure the Game Boy Advance to run particular pieces of code in response to important hardware events. If the Game Boy Advance happens to be running any other code, that code will be completely paused &mdash; interrupted by the event handlers you've set. For that reason, these events are called <dfn>interrupts</dfn>. The two interrupts of note right now are "v-blank" and "h-blank."

The v-blank handler runs when the Game Boy Advance is about to start drawing a new frame to the screen &mdash; when it's about to start changing the colors of each physical pixel on the screen. The GBA changes pixels in row-major order &mdash; that is, row-by-row from top to bottom; within each row, left-to-right. The h-blank handler runs just before the GBA begins changing the pixels for each row.

The scanline effect system makes use of both of these interrupts. The code which wants to use the scanline effect system will pre-compute data for the scanline effect. During h-blank, the scanline effect system modifies the value of I/O registers based on that pre-computed data. During v-blank, the system resets the bookkeeping it relies on during h-blank, to keep track of which scanline it's currently processing during each h-blank. (An h-blank interrupt isn't told *which* row of pixels is being drawn, so the scanline effect system has to keep track of that.)

That's how all three of the screenshots above work:

* The first screenshot, showing the cave darkness/flash effect, takes advantage of the hardware-level ability to [lighten or darken rectangular areas of the screen via I/O registers](https://problemkaputt.de/gbatek.htm#lcdiowindowfeature). The overworld code [defines a scanline effect](https://github.com/pret/pokeemerald/blob/9c8cfe3b7586471958c9b90a04e0fab65f04a37a/src/overworld.c#L306) and [generates suitable data for it](https://github.com/pret/pokeemerald/blob/9c8cfe3b7586471958c9b90a04e0fab65f04a37a/src/field_screen_effect.c#L985C19-L985C19), to move and resize the areas to darken on a per-scanline basis. Ultimately, this data is written to the I/O register `WIN0H`: the scanline effect changes this one single register, defining the left and right edges of the area to darken.

* The second and third screenshot are *similar*... They're both battle transitions, and the code for those doesn't actually rely on the scanline effect system. Battle transitions prefer to do the work themselves: they co-opt the storage locations for pre-computed scanline data, but they use their own h-blank and v-blank code to update the I/O registers based on that precomputed data.

  * The second screenshot, showing the Elite Four battle transition, takes advantage of the hardware-level ability to lighten parts of the screen; but this time, instead of changing the areas, it changes the brightness by way of the `BLDY` I/O register. The value it wants to transfer is updated [during v-blank](https://github.com/pret/pokeemerald/blob/9c8cfe3b7586471958c9b90a04e0fab65f04a37a/src/battle_transition.c#L2563C27-L2563C27) after being decided upon [by the battle transition's animation code](https://github.com/pret/pokeemerald/blob/9c8cfe3b7586471958c9b90a04e0fab65f04a37a/src/battle_transition.c#L2473). The actual h-blank transfer is queued [by the transition itself](https://github.com/pret/pokeemerald/blob/9c8cfe3b7586471958c9b90a04e0fab65f04a37a/src/battle_transition.c#L2570C6-L2570C6).

  * The third screenshot is similar: it co-opts the scanline effect system's data buffers, but [performs the actual h-blank updates itself](https://github.com/pret/pokeemerald/blob/9c8cfe3b7586471958c9b90a04e0fab65f04a37a/src/battle_transition.c#L2143). This time, it's shifting the vertical position of the three background layers used for the overworld, by writing to `REG_BG1VOFS`, `REG_BG2VOFS`, and `REG_BG3VOFS`.

### Controlling the effect

A scanline effect has to prep the data for a given frame of animation in advance. This data is double-buffered, with `gScanlineEffectRegBuffers` holding the two buffers used. Each buffer holds 960 bytes, or six bytes per scanline.

`gScanlineEffect` stores the configuration and state of the current scanline effect:

| Field | Description |
| :- | :- |
| `dmaSrcBuffers`       | The source to copy from per scanline. Scanline effects are double-buffered, so this field is two pointers: one destination per buffer. |
| `dmaDest`             | The destination to copy to per scanline. |
| `dmaControl`          | A value to use for the `DMA0CNT_H` I/O register. The scanline effects header provides constants `SCANLINE_EFFECT_DMACNT_16BIT` and `SCANLINE_EFFECT_DMACNT_32BIT` for copying a 16-bit value or a 32-bit value per scanline. |
| `setFirstScanlineReg` | **Internal.** A function pointer used to update the first scanline. The scanline effect system queues DMA transfers from v-blank, so those transfers don't actually run until the *second* h-blank for a frame; for the first scanline, data must be transferred manually during v-blank. This function pointer carries out that transfer, using different functions for transferring a 16-bit value versus a 32-bit value. |
| `srcBuffer`           | **Internal.** Scanline effects are double-buffered. This value indicates which buffer is being used for the current frame. |
| `state`               | The current state of the scanline effect. 0 means the effect is disabled. 1 means the effect should start up. 3 means the effect is queued to stop. |
| `waveTaskId`          | **Internal.** The scanline effect system offers a helper function, `ScanlineEffect_InitWave`, for sine-wave effects. This function is fire-and-forget, creating a [task](https://github.com/pret/pokeemerald/wiki/Overview%E2%88%B6-The-Task-System) that belongs to the scanline effect system. The task ID is stored here. |

You can set the `dmaDest`, `dmaControl`, and `state` by calling `ScanlineEffect_SetParams`.

The `ScanlineEffect_InitHBlankDmaTransfer` function should be called during a VBlank handler. No other DMA0 transfers should be run during the current frame.

## TODO

* Why is DMA used when updating the scanline buffers? [The battle transitions show](https://github.com/pret/pokeemerald/blob/9c8cfe3b7586471958c9b90a04e0fab65f04a37a/src/battle_transition.c#L2143) that it's not needed for updating the actual I/O registers.