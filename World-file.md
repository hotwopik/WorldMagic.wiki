World files are located in `worlds` plugin subfolder and has formate `yml`.\
They configure how sould world loads.

World file example:
```yaml
id: namespace:world
bukkit-id: not_world
folder: some_folder
prototype: false

world-properties:
  override: true
  seed: 1010
  generate-structures: false
  bonus-chest: false
  default-gamemode: adventure
  force-default-gamemode: true
  difficulty: peaceful
  required-permission: some.permission
  enter-payment: 10

loading:
  async: true
  startup: false
  load-chunks: false
  save: false
  folder-deletion: false

dimension:
  dimension-type: the_nether
  generator:
    source: vanilla
    settings:
      type: noise
      settings: nether
      biome_source:
        type: fixed
        biome: nether_wastes

spawn-position:
  x: 0
  y: 60
  z: 0
  yaw: 30
callback-location:
  x: 0
  z: 0
  y: 0
  world: overworld

allow-settings:
  animals: true
  monsters: false
  pvp: false

gamerules:
  override: true
  keepInventory: true

border:
  overrie: true
  size: 1000
  safe-zone: 0
  damage-per-block: 0.5
  center:
    x: 0
    z: 0
  warning:
    distance: 10
    time: 300
```

## Definition
- `id` - vanilla world id and world file id, required property.\

- `bukkit-id` - bukkit world id and world name.\
By default if vanilla id namespace is `minecraft` bukkit id is vanilla id value,\
else bukkit id will be `<vanilla id namespace>_<vanilla id value>`.\
Doesn't have any meaning if world file is prototype.

- `folder` - world folder path resolved from server world container.\
Default to `bukkit-id`. Doesn't have any meaning if world file is prototype.

- `prototype` - should plugin automaticly create world from world file.\
Default to `false`.

- `world-properties` - some global world configurations, not required.

  - `override` - should `world-properties` override saved world files.\
Default to `true`.

  - `seed` - world generation seed. By default random seed.

  - `generate-structures` - should structure generators be enabled in the world.\
Default to `true`.

  - `bonus-chest` - should bonus chest be spawned in the world.\
Default to `false`. Doesn't have any meaning if world has already been saved.

  - `default-gamemode` - default gamemode in the world.\
Default to `survival`.

  - `force-default-gamemode` - should plugin override player gamemode\
on world join. Default to `false`.

  - `difficulty` - world difficulty. Default to `normal`.

  - `required-permission` - permission required for world entrance.\
Default to none.

  - `enter-payment` - payment required for world entrance.\
Default to none.

- `loading` - world load and unload settings, not required.

  - `async` - should world been initialized async. Default to `false`.

  - `startup` - should world been loaded on plugin enabling.\
Default to `true`. Doesn't have any meaning if world file is prototype.

  - `load-chunks` - should plugin load spawn chunks in world load tick.\
Default to `true`.

  - `save` - should plugin save world on unload. Default to `true`.

  - `folder-deletion` - should plugin delete world folder on unload.\
Default to `false`.

  - `load-control` - should players with permission be able to load or unload\
this world. Default to `true`.

- `dimension` - main global runtime world configuration, can be reference to other non-plugin world\
like `overworld` or `the_nether`, or specified inline. By default referenced to `overworld`.\
Inline dimension specification:

  - `dimension-type` - reference to vanilla or plugin dimension type, required.

  - `generator` - world generation settings, required.

    - `source` - generator source, can be `plugin` or `vanilla`, required.
    
    - `settings` - generator settings, required.\
If `source` is `plugin`, should be reference to plugin chunk generator, else\
should be inline [vanilla dimension generator settings](https://minecraft.wiki/w/Dimension_definition#JSON_format).

  - `plugin-biomes` - reference to plugin biome generator.\
If present replaces vanilla biome generator.

- `spawn-position` - replace vanilla world spawn position, not required.

  - `override` - should plugin override spawn position on world load. Default to `false`.

  - `x` - x spawn position, required.

  - `y` - y spawn position, required.

  - `z` - z spawn position, required.

  - `yaw` - spawn position yaw, default to `0`.

- `callback-location` - location where players should be returned if world is unloading.\
Default to `overworld` spawn location.

  - `world` - position world id, required.

  - `x` - x position, required.

  - `y` - y position, required.

  - `z` - z position, required.

  - `yaw` - position yaw, default to `0`.

  - `pitch` - position pitch, default to `0`.

- `allow-settings` - some allowing settings, not required.

  - `animals` - allow to spawn animals in the world. Default to `true`.

  - `monsters` - allow to spawn monsters in the world. Default to `true`.

  - `pvp` - allow player vs player in the world. Default to `true`.

- `gamerules` - place to setting up world gamerules, not required.

  - `override` - should plugin override already existen gamerules.

  - `<gamerule name>` - you can pass any [gamerule name and value](https://minecraft.wiki/w/Game_rule#List_of_game_rules) here.

- `border` - world border settings, not required.

  - `override` - should plugin override world border on load. Default to `false`.

  - `size` - world border radius. Default to `29999984`.
  
  - `safe-zone` - safe zone out of border where is no damage dealt. Default to `5`.

  - `damage-per-block` - count of damage per block out of safe zone. Default to `0.2`.

  - `center` - world border center, not required.

    - `x` - world border center x. Default to `0`.

    - `z` - world border center z. Default to `0`.

  - `warning` - world border vignette settings, not required.

    - `distance` - distance int blocks from world border where vignette displays. Default to `5`.

    - `time` - time in ticks for vignette appearence. Default to `300`.
