Assets, scripts and objects are all organized inside specific folders.
 
In the root of the project, you'll find the following folders: 

### Root

| Folder                      | Description                                                                                            |                      
|-----------------------------|--------------------------------------------------------------------------------------------------------|
| Persistent Objects          | Game managers.                                                                                         |                                
| Scripts                     | All the global scripts used in the game.                                                               |                          
| Rooms                       | All the rooms used in the game.                                                                        |                         
| Assets                      | Contains subfolders for the various game assets.                                                       | 
| Systems                     | Contains subfolders for the various game systems.                                                      |
| Libraries                   | Libraries used in the game: Chatterbox and Scribble.                                                   |                                          

From the aforementioned, there are two main folders that contain various subfolders: Assets & Systems.

### Assets 

| Folder             | Description                                                                                                  
|--------------------|--------------------------------------------------------------------------------------------------------------|
| Fonts              | Contains all the fonts.                                                                                      |
| Sprites            | Contains all the sprites.                                                                                    |
| Sequences          | Contains all the animated sequences.                                                                         |
| Sounds             | Contains all the sounds.                                                                                     |

### Systems

| Folder             | Description                                                                        
|--------------------|--------------------------------------------------------------------------------------------------------------|
| Cutscenes          | Everything that makes the cutscenes in game, each subfolder is a different cutscene.                         |
| Dialogue System    | Objects and code used in the Dialogue System. The brain of this system is `obj_node_controller`.             |
| Map                | Everything that makes the map system work.                                                                   |
| Save&Load          | Save & Load system.                                                                                          |
| Stats              | Objects and code related to the Relationship System (status).                                                |
| UI                 | Everything that makes the UI elements in game, each subfolder is a different UI system.                      |