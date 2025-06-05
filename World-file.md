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