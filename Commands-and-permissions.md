This page about plugin commands and permissions.

Main plugin command is `/worldmagic`. It can be spelled shorter via `/wm`.\
Command let you setting up worlds, create new worlds and reload the plugin.
 
> [!NOTE]
> Command syntax note\
> `<argument>` - required argument\
> `[<argument>]` - optional argument\
> `first|second` - one of

## World management commands
Command to setting up worlds

### load
**Syntax**: `/worldmagic world <world id> load`\
**Permission**: `worldmagic.command.world` and `worldmagic.command.world.load` (both required)\
**Arguments**:
- `world id` - World Magic world id

**Description**: Load unloaded plugin worlds

### unload
**Syntax**: `/worldmagic world <world id> unload`\
**Permission**: `worldmagic.command.world` and `worldmagic.command.world.load` (both required)\
**Arguments**:
- `world id` - World Magic world id

**Description**: Unload loaded plugin worlds

### delete
**Syntax**: `/worldmagic world <world id> delete`\
**Permission**: `worldmagic.command.world` and `worldmagic.command.world.delete` (both required)\
**Arguments**:
- `world id` - World Magic world id

**Description**: Unload and delete plugin world from plugin world list
