## Name Conventions for Project Files

### Folders

All folders must have a simple and clear name that represents what their contents are for.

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

**Exception:** Global scripts that store many associated functions like `chatterbox_functions` and `input_functions` should end in `_functions` and not use `scr_` in the beginning.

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

Every YARN file that is a **mandatory event** should follow this same name structure:

```
[Prefix]_[Day]_[Location].yarn
```

Every YARN file that is a **bonus event** should follow this same name structure:

```
[Prefix]_[Day]_bonus.yarn
```
> Notice the use of `snake_case` for the file naming in both cases.

Examples:
- `main_day0_test.yarn`
- `chara_day3_ecopark.yarn`
- `main_day1_bonus.yarn`

### Prefix

Either one of these:
- `main`: Files belonging to the main storyline.
- `chara`: Files specific to a character's route.

### Day

Identifies the specific day in which the scene takes place.

### Location

Identifies the specific location in which the scene takes place.