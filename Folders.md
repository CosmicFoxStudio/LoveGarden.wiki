Assets, scripts and objects are organized in folders like this:

| Folder             | Description                                                                                                                      |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Cutscenes          | Everything that makes the cutscenes in game, each subfolder is a different cutscene                                              |
| Dialogue System    | Objects and code used in the Dialogue System, the brain of this system is `obj_node_controller`                                  |
| Fonts              | All fonts used in the game                                                                                                       |
| Libraries          | Libraries used in the game: Chatterbox and Scribble                                                                              |
| Map                | Everything that makes the map work                                                                                               |
| Persistent Objects | Objects that are instantiated only once and stay present even when there is a room change                                        |
| Rooms              | All [rooms](https://github.com/CosmicFoxStudio/LoveGarden/wiki/Project-Organization#rooms) used in the game                      |
| Save&Load          | All logic and objects for the Save System                                                                                        |
| Scripts            | Scripts that are not tied to objects, see [Global Scripts](https://github.com/CosmicFoxStudio/LoveGarden/wiki/Global-Scripts)    |
| Sequences          | Animation objects like transitions                                                                                               |
| Sounds             | All sound effects and music used in game                                                                                         |
| Sprites            | All sprites used in game                                                                                                         |
| UI                 | Objects that are related to the User Interface                                                                                   |
| Utils Objects      | Objects that have useful general purposes like a timer                                                                           |