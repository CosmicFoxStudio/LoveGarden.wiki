Here you can find a list of the objects that exist in game and a brief description of what they do. They are categorized based on what folder they are in.

## Cutscenes

### Dream

- `obj_player_creator`: Responsable for collecting `global.playerName` and `global.pronouns` at the start of the game in the first cutscene.

- `obj_dream`: Responsable for making the first cutscene actually happen, creates the background and instantiate `obj_intro` and `obj_player_creator`.

- `obj_intro`: Where the text of the first cutscene actually is.

- `obj_rect`: Rectangle used as "button" to the elements in `obj_player_creator`.

## Dialogue System

- `obj_characters`: Draw a character on screen based on the variables that choose the sprite (`chara`) and the expression (`characterExpression`).

- `obj_node_controller`: The brain of the Dialogue System, the place where the magic happens, here the `.yarn` files are read and the text and/or options are shown to the player.