## Description
Events are a new feature in PixelTweaks that allow resource packs to define events that happen in certain situations. For example, play epic battle music when battling a specific type of pokemon (e.g. Arceus)

## Requirements
Resource packs must create a new file under `assets/<namespace>/pixelevents/<event>.json`. This file defines the actual event in the game, and as long as you are on PixelTweaks 1.2 and above, it should load.

Each event requires a `type`, `conditions` to let the event fire, and then properties specific to those events. There is also an optional `priority` property that defines what events should be called before others. A priority of 1 will go before events with a priority of 0.

## Example

```json
{
  "type": "battle_music",
  "conditions": [
    {
      "type": "pokemon",
      "spec": "species:arceus",
      "wild": true
    }
  ],
  "music": {
    "start": "pixeltweaks:arceus/intro",
    "loop": "pixeltweaks:arceus/loop",
    "end": ""
  }
}
```
Here is an example of the 1 event that comes with PixelTweaks 1.2. It defines that there is a new type of battle music when you battle a wild Arceus. When the battle triggers, it will play the `pixeltweaks:arceus/intro` sound before continuing to forever play (until the battle is over) `pixeltweaks:arceus/loop`. These sound files are defined [the same way normal sounds are defined in a resource pack](https://minecraft.fandom.com/wiki/Sounds.json)

There is also room for us to play a sound when the battle ends. This is currently not provided, so the looping music will fade like normal when the battle ends.

## Types
### Battle Music
Type: `battle_music`<br>
Description: Plays when you battle a pokemon<br>
Properties: `music` (Music Object)

### Background Music (Unimplemented)
Type: `bgm`<br>
Description: Plays when all conditions are met outside of battle<br>
Properties: `music` (Music Object)

### Catch Music (Unimplemented)
Type: `catch_music`<br>
Description: Plays when a pokemon is caught. If undefined for the current conditions, the music will stay the same.<br>
Properties: `music` (Music Object)

### Victory Music (Unimplemented)
Type: `bgm`<br>
Description: Plays when a pokemon is defeated. If undefined for the current conditions, the music will stay the same. <br>
Properties: `music` (Music Object)

## Conditions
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
