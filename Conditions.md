Conditions are what let events fire. You can have as many as you like, but there must be at least one.

### Pokemon
Condition Type: `pokemon`<br>
Description: When a pokemon matches the provided [pixelmon spec](https://pixelmonmod.com/wiki/Pokemon_spec)<br>
Properties: 
- `spec` (String). The specification a pokemon must match
- `wild` (Boolean). Whether or not the encounter is a wild battle or not. Optional.

### Pokemon List
Condition Type: `pokemon_list`<br>
Description: When a pokemon matches any the provided [pixelmon spec](https://pixelmonmod.com/wiki/Pokemon_spec)<br>
Properties: 
- `spec` (String array). The array version of spec. Must be in a list.
- `wild` (Boolean). Whether or not the encounter is a wild battle or not. Optional.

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
Properties: 
- `structures` ([Resource Location](https://minecraft.fandom.com/wiki/Resource_location) array). A list of structures that will fulfill this condition.
- `invert` (Boolean) If true, the structures turn into biomes that stop this condition from being fulfilled. 

### Range (Untested)
Condition Type: `range`<br>
Description: When you are within range of something<br>
Properties: `range` (Double). The range you can be in.

### Biomes
Condition Type: `biome`<br>
Description: When a pokemon or the player is in the bounds of any of the provided biomes<br>
Properties: 
- `biomes` ([Resource Location](https://minecraft.fandom.com/wiki/Resource_location) array). A list of biomes that will fulfill this condition.
- `invert` (Boolean) If true, the biomes turn into biomes that stop this condition from being fulfilled. 

### Time
Condition Type: `time`<br>
Description: When the world time matches<br>
Properties: 
- `time` (`day`/`night`). The time of day for this condition to pass
- `invert` (Boolean) If true, the condition becomes the time of day it will fail instead

### Weather
Condition Type: `weather`<br>
Description: When the world weather matches<br>
Properties: 
- `weather` (`clear`/`rain`/`storm`). The weather in the world for the condition to pass
- `invert` (Boolean) If true, the condition will fail when the weather doesn't match.
