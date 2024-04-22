For Chatterbox's official documentation, click [here](https://www.jujuadams.com/Chatterbox).

## Config Edits

Replace these inside the `__ChatterboxConfig` script. 

| Macro                                          | Our Value     | Default Value  |
|------------------------------------------------|---------------|----------------|
| `CHATTERBOX_FUNCTION_ARRAY_ARGUMENTS`          | false         | true           |
| `CHATTERBOX_LOCALIZATION_ACKNOWLEDGE_WARNING`  | true          | false          |

**Note:** Remember to update these macros everytime you download a newer version of the lib.

## Adding Custom Functions 

To add a custom function to be used within Chatterbox and YarnScript, you'll have to call this Chatterbox function inside `obj_game`'s create event. 
> Search for the `CHATTERBOX INITIALIZE CUSTOMS` region.

```gml
ChatterboxAddFunction("customName", [TheFunctionCreatedInTheIDE]);
``` 

We already have a number of custom functions that can be called in the Yarn files.
You can see the implementations of these custom functions in `chatterbox_functions`.

## General Custom Functions

Here's comprehensive list with all of them:

- **AddAction**
  - Adds a certain number of actions
  - Format: `<<addAction(-1)>>`
  - Parameters: (int) number of actions to add (positive or negative)
  - Return type: no return type
  - Note: The value is optional; if not specified, the default is to add 1 action.

- **RouteAssign**
  - Assigns a character route
  - Format: `<<assignRoute("maple")>>`
  - Parameters: (string) name of character to assign route
  - Return type: no return type

- **BackToTitle**
  - Goes back to the title (returns to Title Screen and changes the Game State)
  - Format: `<<backTitle()>>`
  - Parameters: no parameters
  - Return type: no return type

- **BackgroundSetIndex**
  - Background change (does not change room, only changes the background index of the room)
  - Format: `<<bg(2)>>`
  - Parameters: (int) background index to change
  - Return type: no return type
  - Note: Not often used except for quick background changes or specific animations.

- **CharacterOnScreen**
  - Change character currently displayed on screen in a certain position. Supports 3 characters on screen at the same time.
  - Format: `<<chara("maple", 0)>>`
  - Parameters: (string) name of character to display, (int) position on screen
  - Return type: no return type
  - Note: To leave a position without a character, use: `<<chara("void", position)>>`
  - Note 2: Always use the lowest position number when adding a character (1 character: position 0, 2 characters: positions 0 and 1, etc.)
  - Note 3: You can omit the position parameter when using only one character on screen, the default value is 0.

- **CharacterExpressionOnScreen**
  - Expression change (of one character on the screen in a position).
  - Format: `<<emotion(2, 1)>>`
  - Parameters: (int) number of the expression, (int) position on screen
  - Return type: no return type
  - Note: See the number of each expression in the Expression Guide.
  - Note 2: You can omit the position parameter when using only one character on screen, the default value is 0.

- **DialogueWait**
  - Makes the Chatterbox wait for X seconds. Good to use with: transitions, animations, cutscenes, waiting for a long sound to play, etc.
  - Format: `<<dialogueWait(3)>>`
  - Parameters: (int) number of seconds to wait
  - Return type: no return type

- **SaveGame**
  - Saves the game (should be done at the end of every node).
  - Format: `<<save()>>`
  - Parameters: no parameters
  - Return type: no return type
  - Note: This function is in the `save_load_functions` script

- **ChangeRelationshipBar**
  - Adds or removes hearts to romanceable characters relationship bars (and player for now).
  - Format: `<<changeRelationship("name", [value])>>`
  - Parameters: (string) name of character or "player", (int) number of hearts to add or remove
  - Return type: no return type
  - Note: The value is optional; if not specified, the default is to add 1 heart. Negative values can also be added.

- **GetRelationshipBar**
  - Checks relationship bars of romanceable characters (and player for now).
  - Format: `<<getRelationship("name")>>`
  - Parameters: (string) name of character or "player"
  - Return type: (int) value of a certain character's relationship bar

- **NextDay**
  - Goes to the next day and changes the daytime to "Morning".
  - Format: `<<nextDay()>>`
  - Parameters: no parameters
  - Return type: no return type

- **NextDaytime**
  - Goes to the next time of the day.
  - Format: `<<nextDaytime()>>`
  - Parameters: no parameters
  - Return type: no return type

- **NextRoom**
  - Room change (differs from just changing the background).
  - Format: `<<nextRoom("rm_dormroom")>>`
  - Parameters: (string) name of room to change
  - Return type: no return type

- **DialogueTransition**
  - Makes the transition VFX
  - Format: `<<transition()>>`
  - Parameters: no parameters
  - Return type: no return type

- **BackgroundWaitTransition**
  - Change background using transition
  - Format: `<<bgTransition(2)>>`
  - Parameters: (int) background index to change
  - Return type: no return type

- **GetCurrentPlace**
  - Get current place
  - Format: `<<getPlace()>>`
  - Parameters: no parameters
  - Return type: (string) name of place

- **JukeboxPlayMusicFromString**
  - Play Music
  - Format: `<<playMusic("music_name")>>`
  - Parameters: (string) name of music
  - Return type: no return type

- **JukeboxPlaySFXFromString**
  - Play SFX
  - Format: `<<playSFX("SFX_name")>>`
  - Parameters: (string) name of SFX
  - Return type: no return type

## Flag Custom Functions
- **FlagSet**
  - Change the value of a flag.
  - Format: `<<setFlag("met_solanum", true)>>`
  - Parameters: (string) flag name, (bool) state to set the flag OR (int) value to add on flag
  - Return type: no return type

- **FlagGet**
  - Check the flag for use in if/else statements.
  - Format: `<<getFlag("met_solanum")>>`
  - Parameters: (string) flag name
  - Return type: (bool) flag state OR (int) flag value OR undefined if not found