## Global Scope

- Global variables should all be declared inside `obj_game`.
- Enumerators should be declared inside the `Enums()` function.

## Rooms & Layers Order

**IMPORTANT:**
For convenience, when making a new room, duplicate `rm_template`.

All rooms (except `rm_init`) should have this order of layers, even if you don't use them all.

| Layer Name       | Layer Type        | Description                                                   |
|------------------|-------------------|---------------------------------------------------------------|
| Controllers      | Instances layer   | For controllers (persistent objects).                         |
| Special          | Instances layer   | For specific temporary objects, such as `obj_announcement`.   |
| UI_Above         | Assets layer      | Highest depth for assets.                                     |
| Stats            | Instances layer   |                                                               |
| Instances_Above  | Instances layer   | Highest depth for instances.                                  |
| UI_Mid           | Assets layer      |                                                               |
| Instances_Mid    | Instances layer   |                                                               |
| Instances_Below  | Instances layer   | Lowest depth for instances.                                   |
| UI_Below         | Assets layer      | Lowest depth for assets.                                      |
| Background       | Background layer  | Special layer for placing the room background.                |

> **Obs:** This layer structure will be subject to change in the near future. 

### Runtime Layers

These layers are created at runtime (by code).
- `Sequences`: Where sequences are placed when they are created.
