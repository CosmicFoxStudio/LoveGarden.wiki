## Name Conventions

### Assets

All asset names should be written in `snake_case` and use prefixes.

This includes: objects, rooms, sprites, sequences, sounds, etc.

| Type       | Prefix   | Example       |
|------------|----------|---------------|
| Objects    | `obj_`   | `obj_timer`   |
| Sprites    | `spr_`   | `spr_button`  |
| Rooms      | `rm_`    | `rm_init`     |
| Scripts    | `scr_`   | `scr_utility` |
| Sequences  | `seq_`   | `seq_intro`   |
| Sounds     | `snd_`   | `snd_click`   |
| Music      | `mus_`   | `mus_theme`   |
| Shaders    | `shd_`   | `shd_effect`  |
| Fonts      | `fnt_`   | `fnt_dialog`  |

**Exception:** Global scripts that store many associated functions like `chatterbox_functions`, `input_functions`, etc.

### Variables

- All variables should be written in `camelCase`.

### Constants (macros)

- All macros must be written in `UPPER_CASE_WITH_UNDERSCORES`.

### Functions

- Custom functions should be written in `PascalCase`, to differentiate from GM's native functions.
- Function arguments must be written with a `_` prefix.

### Enumerators

- Enums must be written with a `e_` prefix.

### Arrays

- Arrays must be written in `camelCase` and preferably contain the word `List` in their names.
- Example: `global.dialogueList`

## Name Conventions for YARN Files

### Structure

Every YARN file should follow this same name structure:

`[Prefix]_[SceneID]_[Descriptor]_[*Modifier].yarn`

> Notice the use of `snake_case` for the file naming.

Examples:
* `main_scene1_initial.yarn`
* `chara_scene2_unicorridor.yarn`
* `main_scene5-2_dormroom_afternoon.yarn`

### Prefix

- Either one of these:
- `main`: Files belonging to the main storyline.
- `chara`: Files specific to a character's route.

### Scene ID

- Identifies the specific scene within the main storyline or character route.
- `sceneX`: For a specific scene.
- `sceneX-X`: Used for branching scenes.

### Descriptors

Describe the scene using a keyword of relevance.

### Modifier

Optional modifiers for scenes that may require additional information for clarity.