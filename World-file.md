World files are located in `worlds` plugin subfolder and has format `yml`.\
They configure how sould world loads.

## Example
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
- `id` - vanilla **world** id and **world file** id, **namespaced key**, required.

- `bukkit-id` - bukkit **world** id and **world** name.\
By default if vanilla id **namespace** is `minecraft` bukkit id is vanilla id **value**,\
else bukkit id will be `<vanilla id namespace>_<vanilla id value>`.\
Doesn't have any meaning if **world file** is `prototype`, **string**, not required.

- `folder` - **world** folder path resolved from server **world container**.\
Default to `bukkit-id`. Doesn't have any meaning if **world file** is `prototype`, **string**, not required.

- `prototype` - if `false` **plugin** automaticly create **world** from **world file**  on **plugin** enabling.\
**bool**, default to `false`.

- `world-properties` - some global **world** configurations, not required.

  - `override` - should `world-properties` override saved **world** info,\
**bool**, default to `true`.

  - `seed` - **world** generation seed, **long**, by default random **seed**.

  - `generate-structures` - should **structure generators** be enabled in the **world**,\
**bool**, default to `true`.

  - `bonus-chest` - should **bonus chest** be spawned in the **world**,\
**bool**, default to `false`. Doesn't have any meaning if world has already been saved.

  - `force-gamemode` - if present changing **gamemode** of entering in the **world** players, **gamemode** name, optional

  - `difficulty` - **world difficulty**, **difficulty** name, default to `normal`.

  - `required-permission` - if present for **world** entrance requires **players** to have this **permission**, **permission** name, optional.

  - `enter-payment` - if present for **world** entrance requires **players** to pay value of this field, positive **int**, optional. Requires **Vault** and some **Economy** plugin on server.

- `loading` - **world load** and **unload** settings, not required.

  - `async` - should **world** been initialized async, **bool**, default to `false`.

  - `startup` - should **world** been **loaded** on **plugin** enabling, **bool**, default to `true`. Doesn't have any meaning if **world file** is `prototype`.

  - `load-chunks` - should **plugin** load **spawn chunks** in **world load tick**, **bool**, default to `true`.

  - `save` - should **plugin** save **world** on **unload**, **bool**, default to `true`.

  - `folder-deletion` - should **plugin** delete **world folder** on **unload**, **bool**, default to `false`.

  - `load-control` - should **players** with **permission** be able to **load** or **unload** this **world**, **bool**, default to `true`.

- `dimension` - main **world** configuration, can be reference to other **non-plugin world**\
like `overworld` or `the_nether`, or specified inline. By default referenced to `overworld`.
  > Inline dimension specification

  - `dimension-type` - reference to vanilla or plugin **dimension type**, **namespaced key**, required.

  - `generator` - world generation settings, required.

    - `source` - generator source, can be `plugin` or `vanilla`, required.
    
    - `settings` - generator settings, required.\
If `source` is `plugin`, should be reference to plugin **chunk generator**, else\
should be inline [vanilla dimension generator settings](#Vanilla_generator_definition).

  - `plugin-biomes` - reference to plugin **biome generator**, **string**, optional. If present replaces vanilla **biome generator**.

- `spawn-position` - replaces **world** spawn position, not required.

  - `override` - should **plugin** override **spawn position** on **world load**, **bool**, default to `false`.

  - `x` - **x** spawn position, **int**, required.

  - `y` - **y** spawn position, **int**, required.

  - `z` - **z** spawn position, **int**, required.

  - `yaw` - spawn position **yaw**, **float**, default to `0`.

- `callback-location` - location where **players** should be returned if **world** is **unloading**.\
Default to `overworld` **spawn location**.

  - `world` - position world id, **namespaced key**, required.

  - `x` - **x** position, **double**, required.

  - `y` - **y** position, **double**, required.

  - `z` - **z** position, **double**, required.

  - `yaw` - position **yaw**, **float**, default to `0`.

  - `pitch` - position **pitch**, **float**, default to `0`.

- `allow-settings` - some allowing settings, not required.

  - `animals` - allow to spawn **animals** in the **world**, **bool**, default to `true`.

  - `monsters` - allow to spawn **monsters** in the **world**, **bool**, default to `true`.

  - `pvp` - allow **player** versus **player** in the **world**, **bool**, default to `true`.

- `gamerules` - place to setting up **world** gamerules, not required.

  - `override` - should **plugin** override already existen **gamerules**, **bool**, default to `false`.

  - `<gamerule name>` - any [gamerule name and value](https://minecraft.wiki/w/Game_rule#List_of_game_rules) can be passed here.

- `border` - **world** border settings, not required.

  - `override` - should **plugin** override **world border** on **load**, **bool**, default to `false`.

  - `size` - **world border** radius, **double**, default to `29999984`.
  
  - `safe-zone` - safe zone out of **border** where is no **damage** dealt, **double**, default to `5`.

  - `damage-per-block` - count of **damage** per **block** out of `safe-zone`, **double**, default to `0.2`.

  - `center` - **world border** center, not required.

    - `x` - world border center **x**, **double**, default to `0`.

    - `z` - world border center **z**, **double**, default to `0`.

  - `warning` - **world border** vignette settings, not required.

    - `distance` - distance in **blocks** from **world border** where **vignette** displays, **int**, default to `5`.

    - `time` - time in **ticks** for **vignette** appearence, **int**, default to `300`.

## Vanilla generator definition
- `type` - generator type, can be `noise`, `flat` or `debug`(Debug world generator requires no parameters)
---
> If `type` is `flat`
- `settings` - flat generator settings, required.
  - `layers` - flat level layers, **list**, required, but can be empty.
    - **list element**
      - `height` - height of layer, **int** between `0` and `4064` inclusive, required.
      - `block` - layer **block** id, **namespaced key**, default to `air`.
  - `biome` - **world** fixed **biome** id, **namespaced key**, default to `plains`.
  - `lakes` - should **lava lake** generation be enabled in the **world**, enables `lake_lava_underground` and `lake_lava_surface` **feature placers** in the **world**, **bool**, default to `false`.
  - `features` - should `biome` **feature placers** be enabled in the **world**, **bool**, default to `false`
  - `structure_overrides` - list of **structure generators** that enabled in the **world**, can be **structure generator** reference, **structure generator tag** reference starting with `#` or **structure generator** reference list, default to list of all **structure generators**.
---
> If `type` is `noise`
- `settings` - inline or reference **noise generator**, required
- `biome_source` - biome router, required

## Biome router definition
- `type` - biome router type, can be `checkerboard`(checkerboard pattern biome generation), `fixed`(single biome generation), `multi_noise`(biome generator based on chunk generator) or `the_end`(End biome generator, requires no parameters), required.
---
> If `type` is `checkerboard`
- `biomes` - list of **biomes** generating in the **world**, can be **biome** reference, **biome tag** reference starting with `#` or **biome** reference list, required.
- `scale` - checkerboard scaling, value `0` means that each biome gets space of `1` chunk, `1` means `2` chunks, `2` means `4` chunks and so on, **int** between `0` and `62` inclusive, default to `2`.
---
> If `type` is `fixed`
- `biome` - fixed **biome** id, **namespaced key**, required.
---
> If `type` is `multi_noise`
- `biomes` - list of **biomes** generating in the **world**, **list**, required
  - **list element**
    - `biome` - **biome** id, **namespaced key**, required
    - `parameters` - **noise router** virable requirements, for each block will be performed check for **biomes** requirements, **biome** with most requirements success will generate, required.
      > Each requirement except `offset` has equal definition.\
      > And exactly it: **float** between `-2` and `2` inclusive, **float list** with `2` elements, each between `-2` and `2` inclusive, **first** of which is **min** value and **second** of which is **max** value, or **map**:
      > - `min` - min value, **float** between `-2` and `2` inclusive, required.
      > - `max` - max value, **float** between `-2` and `2` inclusive, required.

      - `temperature` - **noise router** `temperature` value requirement, required.
      - `humidity` - **noise router** `vegetation` value requirement, required.
      - `continentalness` - **noise router** `continents` value requirement, required.
      - `erosion` - **noise router** `erosion` value requirement, required.
      - `weirdness` - **noise router** `ridges` value requirement, required.
      - `depth` - **noise router** `depth` value requirement, required.

      - `offset` - all other things being equal, if biome has less value of this field than other, it will be selected, **float** between `0` and `1` inclusive, required.