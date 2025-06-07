Dimension type files are located in `dimension-types` plugin subfolder and has formate `yml`.\
They configure main world properties and loads upon plugin enable.\
File definition fully with the exception of field `id` based on vanilla dimension type file.

## Example
```yaml
id: some_id
ultrawarm: false
natural: true
coordinate_scale: 2.0
has_skylight: true
has_ceiling: false
ambient_light: 0

monster_spawn_light_level: 0
monster_spawn_block_light_limit: 0

piglin_safe: true
bed_works: true
respawn_anchor_works: true
has_raids: false
logical_height: 100
min_y: 0
height: 256
infiniburn: "#infinityburn_overworld"
effects: overworld
```