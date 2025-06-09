Noise settings files are located in `worldgen/noise_settings` plugin subfolder and has formate `yml`.
They configure chunk generation in **worlds** that use **noise** generator and loads upon plugin enable.
File definition fully except field `id` based on vanilla noise settings file.

## Example
```yaml
default_block:
  Name: stone
default_fluid:
  Name: water
sea_level: 58
disable_mob_generation: false
aquifers_enabled: false
ore_veins_enabled: false
legacy_random_source: false
noise:
  min_y: 0
  height: 512
  size_horizontal: 2
  size_vertical: 1
noise_router:
  barrier: 0
  fluid_level_floodedness: 0
  fluid_level_spread: 0
  lava: 0
  vein_toggle: 0
  vein_ridged: 0
  vein_gap: 0
  temperature: 0
  vegetation: 0
  continents: 0
  erosion: 0
  depth: 0
  ridges: 0
  initial_density_without_jaggedness: 0
  final_density: overworld/sloped_cheese
spawn_target: []
surface_rule:
  type: block
  result_state:
    Name: stone
```
## Definition
- `default_block` - defines which **block type** should use generator when `surface_rule` returns none, required.
  - `Name` - **block** id, **namespaced key**, required.
  - `Properties` - defines **block state** of block, optional.
    - `<block state name>` - any **block state** name and value can be specified here, **state** value should be stringified.

- `default_fluid` - defines default **fluid** for **generator**, required
  - `Name` - **block** id, **namespaced key**, required.
  - `Properties` - defines **block state** of block, optional.
    - `<block state name>` - any **block state** name and value can be specified here, **state** value should be stringified.

- `sea_level` - for which **y** level in **base terrain** generation stage should be filled empty space with `default_fluid`, **int**, required.

- `disable_mob_generation` - disable **mob spawn** generation stage, **bool**, required

- `ore_veins_enabled` - should [ore veins](https://minecraft.wiki/w/Ore_vein) generates in the **world**, **bool**, required.

- `aquifers_enabled` - should **aquifer** engine be enabled in world generation, **bool**, required.

- `legacy_random_source` - if `true` generation will use **gaussian** random source otherwise **xoroshiro** random source will be used, **bool**, required.

- `noise` - **generator** restrictions, required.
  - `min_y` - min **y** level for **generator**, **int** between `-2032` and `2031` inclusive, should be a multiple of `16`, required.
  - `height` - max **y** level from `min_y` for **generator**, **int** between `0` and `4064` inclusive, should be a multiple of `16`, required.
  - `size_horizontal` - **x** position multiplier for **generator**, **int** between `0` and `4` inclusive, required.
  - `size_vertical` - **y** position multiplier for **generator**, **int** between `0` and `4` inclusive, required.

- `noise_router` - routes are calculated for each block, and depending on rout, something happens, required.
  > Each rout has equal definition.\
  > And exactly it: **density function** reference or inline **density function**
  - `final_density` - if **function** return value greater than `0` block from `surface_rule` or `default_block` will be placed, otherwise there will be space, required.
  - `initial_density_without_jaggedness` - same to `final_density` but block map from it used to determine where is **surface**.

  - `barrier` - it **function** return value used as probability of separation between two aquifers.
