For Chatterbox's official documentation, click [here](https://www.jujuadams.com/Chatterbox).

## Config Edits

Replace these inside the `__ChatterboxConfig` script. 

| Macro                                          | Our value     | Default Value  |
|------------------------------------------------|---------------|----------------|
| `CHATTERBOX_FUNCTION_ARRAY_ARGUMENTS`          | false         | true           |
| `CHATTERBOX_LOCALIZATION_ACKNOWLEDGE_WARNING`  | true          | false          |

**Note:** Remember to update these macros everytime you download a newer version of the lib.

## Custom Functions 

To add a custom function to be used within Chatterbox and YarnScript, you'll have to call this Chatterbox function inside `obj_game`'s create event. 
> Search for the `CHATTERBOX INITIALIZE CUSTOMS` region.

```gml
ChatterboxAddFunction("customName", [TheFunctionCreatedInTheIDE]);
``` 

We already have a number of custom functions that can be called in the Yarn files.
You can see the implementations of these custom functions in `chatterbox_functions`.

Here's comprehensive list with all of them:

- **GameAddAction**
  - Adds +1 action
  - Format: `<<addAction()>>`
  - Return type: undefined

- **RouteAssign**
  - Assigns a character route
  - Format: `<<assignRoute("maple")>>`
  - Return type: undefined

- **GameBackToTitle**
  - Goes back to the title (returns to Title Screen and changes the Game State)
  - Format: `<<backTitle()>>`
  - Return type: undefined

- **BackgroundSetIndex**
  - Background change (does not change room, only changes the background index of the room)
  - Format: `<<bg(2)>>`
  - Return type: undefined
  - Note: Not often used except for quick background changes or specific animations.

- **CharacterOnScreen**
  - Character change.
  - Currently only supports one character at a time.
  - Format: `<<chara("maple")>>`
  - Return type: undefined
  - Note: To leave the screen without a character, use: <<chara("void")>>

- **CharacterShadowOnScreen**
  - Character change, but the sprite appears only as a silhouette.
  - Format: `<<shadow("maple")>>`
  - Return type: undefined
  - Note: To leave the screen without a character, use: <<chara("void")>>

- **CharacterExpressionOnScreen**
  - Expression change (of the character on the screen).
  - Format: `<<emotion(2)>>`
  - Return type: undefined
  - Note: Changes to the third expression of the character.
  - Number of each expression per character: Expression Guide

- **DialogueWait**
  - Makes the Chatterbox wait for x seconds. Good to use with: transitions, animations, cutscenes, waiting for a long sound to play, etc.
  - Format: `<<dialogueWait(3)>>`
  - Return type: undefined

- **CollectReward**
  - Call this function at the end of every event.
  - Format: `<<reward()>>`
  - Return type: undefined

- **SaveGame**
  - Saves the game (should be done at the end of every node).
  - Format: `<<save()>>`
  - Return type: undefined

- **StatsChangeBlossom**
  - Adds blossom stats to romanceable characters.
  - Format: `<<changeBlossom("name", [value])>>`
  - Note: The value is optional; if not specified, the default is to add 1 blossom. Negative values can also be added.
  - Return type: undefined

- **StatsGetBlossom**
  - Checks blossom stats of romanceable characters.
  - Format: `<<getBlossom("name")>>`
  - Return type: Real

- **StatsGetGrowth**
  - Checks player's growth stats.
  - Format: `<<growth()>>`
  - Return type: Real

- **StatsGetWilting**
  - Checks player's wilting stats.
  - Format: `<<wilting()>>`
  - Return type: Real

- **NextDay**
  - Goes to the next day and changes the day's turn to "Morning".
  - Format: `<<nextDay()>>`
  - Return type: undefined

- **NextDaytime**
  - Goes to the next turn of the day.
  - Format: `<<nextDaytime()>>`
  - Return type: undefined

- **NextRoom**
  - Room change (differs from just changing the background).
  - Format: `<<nextRoom("rm_dormroom")>>`
  - Return type: undefined


## Flags
- **FlagSet**
  - Change the value of a flag.
  - Return type: undefined
  - Format: `<<setFlag("met_solanum", true)>>`
  - Examples:
    - Set the flag `"gazebo_visited"` as false
      - `<<setFlag("gazebo_visited", false)>>`
    - Increment the flag `"met_solanum"` by 3
      - `<<setFlag("met_solanum", 3)>>`
    - Decrement the flag `"met_solanum"` by 1
      - `<<setFlag("met_solanum", -1)>>`

- **FlagGet**
  - Check the flag for use in if/else statements.
  - Return type: Real or boolean
  - Format: `<<getFlag("met_solanum")>>`