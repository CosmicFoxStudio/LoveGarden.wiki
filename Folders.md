Assets, scripts and objects are all organized inside specific folders.
 
In the root of the project, you'll find the following folders: 

### Root

| Folder                      | Description                                                                                            |                      
|-----------------------------|--------------------------------------------------------------------------------------------------------|
| Persistent Objects          | |                                
| Scripts                     | |                          
| Rooms                       | |                         
| Assets                      | Contains subfolders for the various game assets.                                                       | 
| Systems                     | Contains subfolders for the various game systems.                                                      |
| Libraries                   | Libraries used in the game: Chatterbox and Scribble.                                                   |                                          

From the aforementioned, there are two main folders that contain various subfolders: Assets & Systems.

### Assets 

| Folder             | Description                                                                                                  
|--------------------|--------------------------------------------------------------------------------------------------------------|
| Fonts              | Contains all the fonts.                                                                                      |
| Sprites            | |
| Sequences          | |
| Sounds             | |

### Systems

| Folder             | Description                                                                        
|--------------------|--------------------------------------------------------------------------------------------------------------|
| Cutscenes          | Everything that makes the cutscenes in game, each subfolder is a different cutscene.                         |
| Dialogue System    | Objects and code used in the Dialogue System. The brain of this system is `obj_node_controller`.             |
| Map                | Everything that makes the map system work.                                                                   |
| Save&Load          | |
| Stats              | Objects and code related to the Relationship System (status).                                                |
| UI                 | |