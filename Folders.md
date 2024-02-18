Assets, scripts and objects are all organized inside specific folders.
 
In the root of the project, you'll find the following folders: 

### Root

| Folder                      | Description                                                                                            |                      
|-----------------------------|--------------------------------------------------------------------------------------------------------|
| Persistent Objects          | Game managers.                                                                                         |                                
| Scripts                     | All the global scripts used in the game.                                                               |                          
| Rooms                       | All the rooms used in the game.                                                                        |                         
| Systems                     | Contains subfolders for the various game systems.                                                      |
| Assets                      | Contains subfolders for the various game assets.                                                       |               
| Libraries                   | Libraries used in the game: Chatterbox and Scribble.                                                   |                                          

From the aforementioned, there are two main folders that contain various subfolders: Assets & Systems.

### Assets 

| Folder             | Description                                                                                                  
|--------------------|--------------------------------------------------------------------------------------------------------------|
| Fonts              | All the fonts used in the game                                                                               |
| Sprites            | |
| Sequences          | |
| Sounds             | |

### Systems

| Folder             | Description                                                                        
|--------------------|--------------------------------------------------------------------------------------------------------------|
| Cutscenes          | Everything that makes the cutscenes in game, each subfolder is a different cutscene                          |
| Dialogue System    | Objects and code used in the Dialogue System, the brain of this system is `obj_node_controller`              |
| Map                | Everything that makes the map work                                                                           |
| Save&Load          | |
| Stats              | |
| UI                 | |