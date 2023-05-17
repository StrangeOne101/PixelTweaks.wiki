Conditions are what let events fire. You can have as many as you like, but there must be at least one.

### Pokemon
Condition Type: `pokemon`<br>
Description: When a pokemon matches the provided [pixelmon spec](https://pixelmonmod.com/wiki/Pokemon_spec)<br>
Properties: `spec` (String). The specification a pokemon must match

### Pokemon List
Condition Type: `pokemon_list`<br>
Description: When a pokemon matches any the provided [pixelmon spec](https://pixelmonmod.com/wiki/Pokemon_spec)<br>
Properties: `spec` (String array). The array version of spec. Must be in a list.

### Player
Condition Type: `player`<br>
Description: When a player matches with all the provided properties<br>
Properties:
- `uuid` (String) - The player's UUID. Optional.
- `name` (String) - The player's name. Optional.
- `minPartyLevel` (Integer) - The minimum level all of the player's pokemon must be. Optional.
- `maxPartyLevel` (Integer) - The maximum level all of the player's pokemon must be. Optional.

### Trainer (Untested)
Condition Type: `trainer`<br>
Description: When a trainer NPC matches with all the provided properties<br>
Properties:
- `name` (String) - The trainer's name OR custom name. Optional.
- `minPartyLevel` (Integer) - The minimum level all of the trainer's pokemon must be. Optional.
- `maxPartyLevel` (Integer) - The maximum level all of the trainer's pokemon must be. Optional.

### Structure (Untested)
Condition Type: `structure`<br>
Description: When a pokemon or the player is in the bounds of any of the provided structures<br>
Properties: `structures` ([Resource Location](https://minecraft.fandom.com/wiki/Resource_location) array). A list of structures that will fulfil this condition.

### Range (Untested)
Condition Type: `range`<br>
Description: When you are within range of something<br>
Properties: `range` (Double). The range you can be in.

### Biomes (Untested)
Condition Type: `biomes`<br>
Description: When a pokemon or the player is in the bounds of any of the provided biomes<br>
Properties: `biomes` ([Resource Location](https://minecraft.fandom.com/wiki/Resource_location) array). A list of biomes that will fulfil this condition.