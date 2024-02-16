For Scribble's official documentation, click [here](https://www.jujuadams.com/Scribble).

## Config Edits

Replace these inside the `__scribble_config_behaviours` script. 

| Macro                                  | Value In Game | Original Value |
|----------------------------------------|---------------|----------------|
| `SCRIBBLE_ALLOW_TEXT_GETTER`           | true          | false          |
| `SCRIBBLE_ALLOW_GLYPH_DATA_GETTER`     | true          | false          |

**Note:** Remember to update these macros everytime you download a newer version of the lib.

### Scribble Colors
| Color Name                    | Color Function                    | Role
|-------------------------------|-----------------------------------|--------------------------------------
| `c_text_green`                | `scribble_rgb_to_bgr(TEXT_GREEN)` | Dialogue default text color          

## Formatting Tags

| Tag       | Behaviour                                                                                                                         |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| `[/]`                  | Reset formatting to defaults                                                                                                      |
| `[/page]`               | Manual page break                                                                                                                 |
| `[<name of font>]`      | Set font                                                                                                                           |
| `[/font]` `[/f]`          | Reset font                                                                                                                         |
| `[region,<name>]`       | Creates a region of text that can be detected later. Useful for tooltips and hyperlinks                                            |
| `[/region]`             | Ends a region                                                                                                                      |
  
## Color and Alpha

| Tag       | Behaviour                                                                                                                         |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| `[<name of colour>]`    | Set colour. Colour names are defined in `__scribble_config_colours()`                                                                |
| `[#<hex code>]`        | Set colour via a hexcode. Format controlled by macro `SCRIBBLE_BGR_COLOR_HEX_CODES`                                                 |
| `[d#<decimal>]`         | Set colour via a decimal integer, using GameMaker’s BGR format                                                                    |
| `[/colour]` `[/color]` `[/c]` | Reset colour                                                                                                                     |
| `[alpha,<value>]`       | Sets the alpha blending value for the following text. A value from 0 to 1 should be used, with 0 being invisible and 1 being fully visible |
| `[/alpha]`              | Resets the alpha value to 1, fully visible                                                                                        |

## Sprites, Surfaces, Sounds

| Tag       | Behaviour                                                                                                                         |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| `[<name of sprite>]`    | Insert an animated sprite starting on image 0 and animating using `SCRIBBLE_DEFAULT_SPRITE_SPEED`                                    |
| `[<name of sprite>,<image>]` | Insert a static sprite using the specified image index                                                                           |
| `[<name of sprite>,<image>,<speed>]` | Insert animated sprite using the specified image index and animation speed                                                        |
| `[surface,<surfaceID>]` | Insert surface with the associated index                                                                                          |
| `[<name of sound>]`     | Insert sound playback event. Sounds will only be played when using Scribble’s typewriter feature                                  |

## Alignment

| Tag       | Behaviour                                                                                                                         |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| `[fa_left]`             | Horizontally align this line of text to the left of the `.draw()` coordinate                                                         |
| `[fa_center]` `[fa_centre]` | Horizontally align this line of text centrally at the `.draw()` coordinate                                                            |
| `[fa_right]`            | Horizontally align this line of text to the right of the `.draw()` coordinate                                                        |
| `[fa_top]`              | Vertically align all text to the top of the `.draw()` coordinate                                                                    |
| `[fa_middle]`           | Vertically align all text to the middle of the `.draw()` coordinate                                                                 |
| `[fa_bottom]`           | Vertically align all text to the bottom of the `.draw()` coordinate                                                                 |
| `[pin_left]`            | Horizontally align this line of text to the left of the entire textbox                                                             |
| `[pin_center]` `[pin_centre]` | Horizontally align this line of text centrally versus the entire textbox                                                           |
| `[pin_right]`           | Horizontally align this line of text to the right of the entire textbox                                                            |
| `[l2r]`                 | Provides a hint at the direction of text. Useful at the start of strings or adjacent to punctuation to fix minor issues in text layout |
| `[r2l]`                 | Provides a hint at the direction of text. Useful at the start of strings or adjacent to punctuation to fix minor issues in text layout |

## Typewriter Control

| Tag       | Behaviour                                                                                                                         |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| `[<event name>,<arg0>,<arg1>...]` | Trigger an event with the specified arguments. See `scribble_typist_add_event()`                                                  |
| `[delay,<milliseconds>]` | Delay the typewriter by the given number of milliseconds. If no time value is given then the delay with defaults to the macro: `SCRIBBLE_DEFAULT_DELAY_DURATION` |
| `[pause]`               | Pause the typewriter. The typewriter can be unpaused by calling `.unpause()`                                                       |
| `[sync,<seconds>]`      | Timecode to wait for in sound playback. See method: `.sync_to_sound()`                                                             |
| `[speed,<factor>]`      | Sets the speed of the typewriter by multiplying the value set by .in() by `<factor>`. A value of 2.0 will be twice as fast, etc.  |
| `[/speed]`              | Resets the speed of the typewriter to the value set by `.in()`                                                                      |
| `[typistSound,...]`     | Sets the sound of the typewriter by replicating the behaviour of the `.sound()` typist                                              |
| `[typistSoundPerChar,...]` | Sets the sound of the typewriter by replicating the behaviour of the `.sound_per_char()` method                                    |

## Effects

| Tag       | Behaviour                                                                                                                         |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| `[wave]` `[/wave]`        | Set/unset text to wave up and down. Modified by `scribble_anim_wave()`                                                              |
| `[shake]` `[/shake]`      | Set/unset text to shake. Modified by `scribble_anim_shake()`                                                                        |
| `[wobble]` `[/wobble]`    | Set/unset text to wobble by rotating back and forth. Modified by `scribble_anim_wobble()`                                           |
| `[pulse]` `[/pulse]`      | Set/unset text to shrink and grow rhythmically. Modified by `scribble_anim_pulse()`                                                 |
| `[wheel]` `[/wheel]`      | Set/unset text to circulate around their origin. Modified by `scribble_anim_wheel()`                                                |
| `[jitter]` `[/jitter]`    | Set/unset text to scale erratically. Modified by `scribble_anim_jitter()`                                                          |
| `[blink]` `[/blink]`      | Set/unset text to flash on and off. Modified by `scribble_anim_blink()`                                                              |
| `[rainbow]` `[/rainbow]`  | Set/unset rainbow colour cycling. Modified by `scribble_anim_rainbow()`                                                              |
| `[cycle,<hue1>,<hue2>,<hue3>,<hue4>]` | Set a custom HSV colour cycle using the specified hues. Up to four hues may be specified. Saturation and value are controlled using `scribble_anim_cycle()` |
| `[/cycle]`              | Unset colour cycling                                                                                                               |
                                                                                                       