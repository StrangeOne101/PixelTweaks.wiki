Conditions are what let events fire. You can have as many as you like, but there must be at least one. Properties labeled in **bold** are **required** and not optional. Certain condition types have completely optional properties, applying the event to all instances of the condition type if no properties are used.

### Pokémon
Condition Type: `pokemon`<br>
Description: When a Pokémon matches the provided [pixelmon spec](https://pixelmonmod.com/wiki/Pokemon_spec)<br>
Properties: 
- **`spec` (String)** - The specification a pokemon must match
- `wild` (Boolean) - Whether or not the encounter is a wild battle.

### Pokémon List
Condition Type: `pokemon_list`<br>
Description: When a Pokémon matches any the provided [pixelmon spec](https://pixelmonmod.com/wiki/Pokemon_spec)<br>
Properties: 
- **`spec` (String array)** - The array version of spec. Must be in a list.
- `wild` (Boolean) - Whether or not the encounter is a wild battle.

### Player
Condition Type: `player`<br>
Description: When a player matches with all the provided properties.<br>
Properties:
- `uuid` (String) - The player's [UUID](https://minecraft.fandom.com/wiki/Universally_unique_identifier).
- `name` (String) - The player's username.
- `minPartyLevel` (Integer) - The minimum level all of the player's Pokémon must be. _Default: 0_
- `maxPartyLevel` (Integer) - The maximum level all of the player's Pokémon must be. _Default: 100_

### Trainer (In Development)
Condition Type: `trainer`<br>
Description: When a trainer NPC matches with all the provided properties.<br>
Properties:
- `trainerType` (String) - The type of trainer ("Name") the Trainer NPC is using.
- `textureIndex` (Integer) - The texture ("Model") the Trainer NPC is using. Note that the list begins at 0 (Scottish = 0, Santa = 1, etc.).
- `customSteveTexture` (String) - The custom texture used on the Steve `trainerType`. 
  * If using "Custom Player Name", input `username;skin ID` (Ex: StrangeOne101;123abcverylonghexnumber).
  * If using "Custom Resource Pack", input `filename` (Ex: youngster1).
- `gymLeader` (Boolean) - Whether or not the trainer is a Gym Leader. _Default: false_
- `name` (String) - The trainer's name OR custom name.
- `minPartyLevel` (Integer) - The minimum level all of the trainer's Pokémon must be. _Default: 0_
- `maxPartyLevel` (Integer) - The maximum level all of the trainer's Pokémon must be. _Default: 100_

### Structure (In Development)
Condition Type: `structure`<br>
Description: When a Pokémon or the player is in the bounds of any of the provided structures<br>
Properties: 
- **`structures` ([Resource Location](https://minecraft.fandom.com/wiki/Resource_location) array)** - A list of structures that will fulfill this condition.
- `invert` (Boolean) - If true, the structures turn into structures that stop this condition from being fulfilled. 

### Biomes
Condition Type: `biome`<br>
Description: When a Pokémon or the player is in the bounds of any of the provided biomes<br>
Properties: 
- **`biomes` ([Resource Location](https://minecraft.fandom.com/wiki/Resource_location) array)** - A list of biomes that will fulfill this condition. [Biome Categories](https://www.pixelmonmod.com/wiki/Better_Spawner/Categories) are acceptable values as of PixelTweaks v1.4.
- `invert` (Boolean) - If true, the biomes turn into biomes that stop this condition from being fulfilled. 

### Time
Condition Type: `time`<br>
Description: When the in-game time matches<br>
Properties: 
- **`time` (`day`/`night`)** - The time of day for this condition to pass.
- `invert` (Boolean) - If true, the condition becomes the time of day it will fail instead.

### Weather
Condition Type: `weather`<br>
Description: When the world weather matches<br>
Properties: 
- **`weather` (`clear`/`rain`/`storm`)** - The weather in the world for the condition to pass.
- `invert` (Boolean) - If true, the condition will fail when the weather doesn't match.

### Dimension
Condition Type: `dimension`<br>
Description: ![WIP](https://imgur.com/eC3LMas.png) WIP<br>
Properties:
- `dimensions` ([Resource Location](https://minecraft.fandom.com/wiki/Resource_location) array) - ![WIP](https://imgur.com/eC3LMas.png) WIP
- `invert` (Boolean) - ![WIP](https://imgur.com/eC3LMas.png) WIP

### Chance
Condition Type: `chance`<br>
Description: ![WIP](https://imgur.com/eC3LMas.png) WIP<br>
Properties:
- `chance` (Double) - ![WIP](https://imgur.com/eC3LMas.png) WIP

### Calendar
Condition Type: `calendar`<br>
Description: ![WIP](https://imgur.com/eC3LMas.png) WIP<br>
Properties:
- `start` (Start Object) - The starting date/time the music will play. 
- `end` (End Object) - The ending date/time the music will play.
   * `year` (Integer) - The specified year (Ex: `2022`)
   * `month` (Integer) - The specified month (Ex: `6` for 'June')
   * `day_of_week` (Integer) - The specified day of the week (Ex: `1` for 'Every Monday')
   * `day` (Integer) - The specified day of the month (Ex: `20` for 'Day 20 of a month')
   * `hour` (Integer) - The specified hour of the day (Ex: `23` for 'Hour 23' or '11 PM')
   * `minute` (Integer) - The specified minute of the hour (Ex: `59` for 'Minute 59 of the Hour')