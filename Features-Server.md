# Healers drop themselves
Healers no longer require silk touch to be picked up!

```toml
#If Pixelmon Healers should drop themselves when broken. Default: true
healersDropThemselves = true
```

# Zygarde Cell Spawning
Zygarde cells will spawn again in the wild if you have a Zygarde Cube on you

By default, 1 in 20 cells will be a Zygarde Core. This is boosted to 1 in 7 in thundering weather by default.

```toml
#The rate in which Zygarde Cores should spawn when it's stormy. Rate is 1/<rate>. Set to 0 to disable. Default: 7
zygardeStormCoreRate = 7

#How often a Zygarde cell should attempt to spawn (in seconds). Does not guarantee a spawn. Set to 0 to disable. Default: 30
zygardeSpawnTime = 30

#The chance of a spawn attempt being 'lucky'. Lucky attempts will spawn with a higher chance of being near the player. Chance is 1/<rate> Set to 0 to disable. Default: 4.
zygardeLuckyAttemptRate = 4
```

# Spawning Gamerules
Two new gamerules have been added: `doPokemonSpawning` and `doTrainerSpawning`. These gamerules control whether pokemon or trainers, respectively, spawn in that world.

# Anti crop trampling
Makes pokemon stop trampling crops

```toml
#If pokemon should be prevented from trampling crops. Default: true
antiTrampleCrops = true
```

# Apricon Drops
Apricon trees and berry trees will drop occasionally when they are fully ripe. The items despawn after 60s.

```toml
#If apricorns should randomly drop when they are ripe. Default: true
randomlyDropRipeApricorns = true
```

# Hypertraining Level
The level required for hypertraining is now configurable, and is set to 50 by default (compared to Pixelmon's level 100 by default)

```toml
#The level a pokemon can begin to be hypertrained. Default: 50 (PixelTweaks), 100 (Pixelmon)
hypertrainLevel = 50
```

# Foxes love berries
Fox pokemon are immune to vanilla berry bushes, and can be healed with berries

```toml
#If fox pokemon should become immune to vanilla berry bushes & heal when right clicked with berries. Default: true
foxesLoveBerries = true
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



