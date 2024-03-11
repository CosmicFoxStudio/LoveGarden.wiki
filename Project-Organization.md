## Global Scope

- Global variables should all be declared inside `obj_game`.
- Enumerators should be declared inside the `Enums()` function.

## Rooms
These are all the rooms that exist in the game project.

> **IMPORTANT:** For convenience, when making a new scenes room, duplicate `rm_template`.

### Scene Rooms
| Name                | Type              | Description                                     
|---------------------|-------------------|-------------------------------------------------
| `rm_dream`          | Cutscene          | Used for the dream cutscene.                        
| `rm_dormitory`      | Scene             | Used for scenes that take place in the **Dormitory**.  
| `rm_boat`           | Scene             | Used for scenes that take place in the **Boat**. 
| `rm_science`        | Scene             | Used for scenes that take place in the **Science Dept**.  
| `rm_central`        | Scene             | Used for scenes that take place in the **Central Building**.  
| `rm_gazebo`         | Scene             | Used for scenes that take place in the **Gazebo**.  
| `rm_lake`           | Scene             | Used for scenes that take place in the **Lake**. 

### Special Rooms
| Name                | Type                | Description                                     
|---------------------|---------------------|-------------------------------------------------
| `rm_template`       | Template            | Used as a template for the room scenes.                        
| `rm_init`           | Special             | Special room used to initialize Persistent Objects.  
| `rm_input`          | Special             | For selecting the input mode that will be use throughout the game.
| `rm_lang`           | Special             | For selecting the language that will be use throughout the game. 
| `rm_file_selection` | Special             | Used to select the slot with saved data to be played.  
| `rm_title`          | Special             | Title Screen room.
| `rm_test`           | Special             | Room used for testing when debugging the game.

## Locations and Sublocations

Each scene room (except for `rm_dream`) represents a location that has sublocations. The following table shows each location and their corresponding sublocations:

| Scene Room      | Location          | Sublocation 0  | Sublocation 1  | Sublocation 2
|-----------------|-------------------|----------------|----------------|-----------------
| `rm_dormitory`  | Dormitory         | Dormroom       | Dorm Hall      | Main Floor
| `rm_boat`       | Boat              | Departure      | Arrival        | -
| `rm_science`    | Science Dept      | Hall           | Classroom 1    | Classroom 2
| `rm_central`    | Central Building  | Courtyard      | Restaurant     | -
| `rm_gazebo`     | Gazebo            | Outside        | Inside         | -
| `rm_lake`       | Lake              | Lake           | -              | -

## Layers

### Room Layer Order
All `Scene Rooms` mentioned above should have this order of layers, even if you don't use them all.

The `Special Rooms` can have custom layer order.

| Layer Name       | Layer Type        | Description                                                   |
|------------------|-------------------|---------------------------------------------------------------|
| Controllers      | Instances layer   | For controllers (persistent objects).                         |
| Special          | Instances layer   | For specific temporary objects, such as `obj_announcement`.   |
| Instances_Above  | Instances layer   | Highest depth for instances.                                  |
| UI_Above         | Assets layer      | Highest depth for assets.                                     |
| Stats            | Instances layer   | Layer to instantiate stats.                                   |
| Instances_Mid    | Instances layer   | Mid depth for instances.                                      |
| UI_Mid           | Assets layer      | Mid depth for assets.                                         |
| Instances_Below  | Instances layer   | Lowest depth for instances.                                   |
| UI_Below         | Assets layer      | Lowest depth for assets.                                      |
| Background       | Background layer  | Special layer for placing the room background.                |

> **Obs:** This layer structure will be subject to change in the near future. 

### Runtime Layers

These layers are created at runtime (by code).
- `Sequences`: Where sequences are placed when they are created.
