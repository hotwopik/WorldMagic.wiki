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

  > Density
  - `final_density` - if **function** return value greater than `0` block from `surface_rule` or `default_block` will be placed, otherwise there will be space.
  - `initial_density_without_jaggedness` - same to `final_density` but block map from it used to determine where is **surface**.
  > Aquifers
  - `barrier` - higher **function** values - higher **aquifers** seporation chance.
  - `fluid_level_floodedness` - higher **function** values - higher chance of **aquifer** fluid filling.
  - `fluid_level_spread` - smaller **function** values - higher chance of low fluid level in **aquifer**.
  - `lava` - if value of **function** higher than or equals `0.3` aquifer fluid will be replaced with **lava**.
  > Veins
  - `vein_toggle` - toggle **vein** type, if value of **function** higher than `0` it`s **copper vein**, otherwise it's **iron vein**.
  - `vein_ridged` - controls where **vein** is, if value of **function** higher than `0` it's not **vein**, otherwise it's **vein**
  - `vein_gap` - controls which **blocks** in vein should be replace with **raw metal block**, which replaced with **ore block** and which replaced with **stone**.
  > Biome virables
  - `temperature` - `temperature` biome requirement.
  - `vegetation` - `humidity` biome requirement.
  - `continents` - `continentalness` biome requirement.
  - `ridges` - `weirdness` biome requirement.
  - `erosion` - `erosion` biome requirement.
  - `depth` - `depth` biome requirement.

> [!NOTE]
> If `erosion` is less than `-0.225` and `depth` is higher than `0.9` **aquifers** can't generate.

- `spawn_target` - list of **biome noise router** virables in which can be placed **world spawn**, if no position was finded in radius of `2560` block from `(0, 0)`, spawn will be `(0,0)`, **list**, required but can be empty.
  - **list element**
    > Each requirement except `offset` has equal definition.\
    > And exactly it: **float** between `-2` and `2` inclusive, **float list** with `2` elements, each between `-2` and `2` inclusive, first of which is min value and second of which is max value, or map:
    > - min - min value, **float** between `-2` and `2` inclusive, required.
    > - max - max value, **float** between `-2` and `2` inclusive, required.
    
    - `temperature` - noise router `temperature` value requirement, required.
    - `humidity` - noise router `vegetation` value requirement, required.
    - `continentalness` - noise router `continents` value requirement, required.
    - `erosion` - noise router `erosion` value requirement, required.
    - `weirdness` - noise router `ridges` value requirement, required.
    - `depth` - noise router `depth` value requirement, required.
    - `offset` - all other things being equal, if statement has less value of this field than other, it will be selected, float between `0` and `1` inclusive, required.

> [!NOTE]
> In context when this computes `depth` is always equals `0`.

- `surface_rule` - defines where which block should generate in **base surface** generation stage, computes for each block.
  - `type` - defines **rule** type, can be `bandlands`(badlands surface rule requires no parameters), `block`, `condition` or `sequence`.


