# Shiny Sparkle Effect
Shiny pokemon will now give off a sparkle effect - the same one from Legends Arceus!

The sparkle effect will only play for pokemon directly visible to the player. Therefore the effect will not play for pokemon behind walls, or for pokemon out of range. The range defaults to 20 blocks away, but is configurable.

https://github.com/StrangeOne101/PixelTweaks/assets/2769013/6f125d2b-a612-4f63-80f7-5f6ada793787

(Make sure you have audio enabled)

#### Configuration
```toml
#The range in which shinies will sparkle. Set to -1 to disable. Default: 20.0
shinySparkleRange = 20.0
#The volume of the shiny sparkle sound. Set to 0 to disable. Default and maximum: 1.0
shinySparkleVolume = 1.0
```

# Healers drop themselves
Healers no longer require silk touch to be picked up!

#### Configuration
```toml
#If Pixelmon Healers should drop themselves when broken. Default: true
healersDropThemselves = true
```

# Bosses
Bosses have been tweaked slightly. Their colors are better, and the color of the boss now shows in the sprite when battling it.

# Hypertraining Level
The level required for hypertraining is now configurable, and is set to 50 by default (compared to Pixelmon's level 100 by default)

#### Configuration
```toml
#The level a pokemon can begin to be hypertrained. Default: 50 (PixelTweaks), 100 (Pixelmon)
hypertrainLevel = 50
```

# Trident Drops
Tridents don't drop from anything, nor can be found in default pixelmon. Therefore, they have been added to chests found in boats (pixelmon boats) and the water tower.

Additionally, the following pokemon can also rarely drop them:
- Feraligator
- Clawitzer
- Huntail
- Kyogre
- Samurott
- Empoleon
- Keldeo
- Kabutops
- Crawdaunt

# Spawning Gamerules
Two new gamerules have been added: `doPokemonSpawning` and `doTrainerSpawning`. These gamerules control whether pokemon or trainers, respectively, spawn in that world.

