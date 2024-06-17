Assets, scripts and objects are all organized inside specific folders.

### Folder Structure

#### Root
In the root of the project, you'll find the following folders: 

| Folder                      | Description                                                                                            |                      
|-----------------------------|--------------------------------------------------------------------------------------------------------|
| Persistent Objects          | Game managers.                                                                                         | 
| Persistent Objects          | All purpose objects that aren't [persistent](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instance_Variables/persistent.htm).                                                                   |                               
| Scripts                     | For scripts not tied to objects, see [Global Scripts](https://github.com/CosmicFoxStudio/LoveGarden/wiki/Global-Scripts).|                                                                 
| Rooms                       | All the game [rooms](https://github.com/CosmicFoxStudio/LoveGarden/wiki/Project-Organization#rooms).   |                                                                
| Systems                     | Contains subfolders for the various game systems.                                                      |
| Assets                      | Contains subfolders for the various game assets.                                                       |               
| Libraries                   | Libraries used in the game: Chatterbox and Scribble.                                                   |                                          


From the aforementioned, there are two main folders that contain various subfolders: Assets & Systems.

#### Assets 
| Folder             | Description                                                                                                  
|--------------------|--------------------------------------------------------------------------------------------------------------|
| Fonts              | All the fonts used in the game.|
| Sprites            | For all textures.|
| Sequences          | Sequences are a collection of objects that can be animated together. Read more about them [here](https://manual.gamemaker.io/monthly/en/index.htm#t=Quick_Start_Guide%2FSequences.htm).|
| Sounds             | All audio files go here (e.g. music, sound effects).|

#### Systems

| Folder             | Description                                                                        
|--------------------|--------------------------------------------------------------------------------------------------------------|
| Cutscenes          | Everything that makes the cutscenes in game, each subfolder is a different cutscene                          |
| Dialogue System    | Objects and code used in the Dialogue System, the brain of this system is `obj_node_controller`              |
| Map                | Everything that makes the map work.                                                                          |
| Save&Load          | Objects related to the save and load functionalities.                                                        |
| UI                 | A folder that contain various subfolders related to UI systems.                                              |