This page provides an overview of the `MACROS.gml` script, which contains important macro definitions for the project. 

These macros define various constants and settings used throughout the game.

## Macro Definitions

### Debugging

| Name         | Our Value | Description                                                                       |
|--------------|-----------|-----------------------------------------------------------------------------------|
| `DEBUGGING`  | true      | Enables or disables debug mode. For building the game, it must be set to `false`. |

### Dimensions and Coordinates

| Name            | Our Value | Description                                         |
|-----------------|-----------|-----------------------------------------------------|
| `SCREEN_WIDTH`  | 640       | Width of the game screen in pixels.                 |
| `SCREEN_HEIGHT` | 360       | Height of the game screen in pixels.                |
| `TEXT_WIDTH`    | 400       | Width in pixels of the text area inside a textbox.  |               
| `ORIGIN_X`      | 0         | X-coordinate of the origin point.                   |
| `ORIGIN_Y`      | 0         | Y-coordinate of the origin point.                   |
 
> **Note**: You are not required to use the origin constants, but it helps a lot to do Find & Replace within the IDE.

### Frame Rate

| Name              | Our Value | Description                                                               |
|-------------------|-----------|---------------------------------------------------------------------------|
| `DT`              | 60        | Delta Time, equivalent to 60 frames per second (FPS) or the `room_speed`. |

### Sequence Animation Frame

| Name               | Our Value | Description                                                        |
|--------------------|-----------|--------------------------------------------------------------------|
| `SEQ_MIDDLE_FRAME` | 30        | Frame number representing the middle of a sequence.                |

### Colors

| Name           | Hex Code    | Description                                          |
|----------------|-------------|------------------------------------------------------|
| `LIGHT_BLUE`   | #11ccff     | Light blue color.                                    |
| `LIGHT_GREEN`  | #afff50     | Light green color.                                   |
| `CYAN`         | #00eaff     | Cyan color.                                          |
| `TEXT_GREEN`   | #b6db89     | Light green color used in dialogue text.             |
| `TEXT_BROWN`   | #5c4033     | Alternate brown color value used in text.            |
