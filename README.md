# Combat Dummy (Fabric, Minecraft 26.3)

Player-sized combat dummies for testing PvP, weapons and gear.

## Build
Requirements: **JDK 25**, internet for the first Gradle sync.

1. Generate the Gradle wrapper once (it's a binary, so it isn't in this zip):
   `gradle wrapper --gradle-version 9.5.1`  (or copy `gradlew`, `gradlew.bat` and `gradle/wrapper/gradle-wrapper.jar` from https://github.com/FabricMC/fabric-example-mod)
2. `./gradlew build` -> jar in `build/libs/combat-dummy-1.0.0.jar`
3. `./gradlew runClient` to test in a dev client.

Install: put the jar in `mods/` together with **Fabric API**, plus **Mod Menu** and **Cloth Config** for the settings screen.

## Using it
* Creative inventory -> Spawn Eggs -> **Combat Dummy Spawn Egg**.
* Right-click a dummy with an item to put it in its main hand; sneak + right-click for the off hand (shield).
* Sneak + right-click with an empty hand to take its items back.
* Name tag above its head shows HP, last hit and 5-second DPS.
* Settings: Mod Menu -> Combat Dummy -> Configure (or edit `config/combatdummy.json`; it is re-read every ~5 s).

## Settings
| Setting | Default | Notes |
|---|---|---|
| Dummy Can Hit You | on | off = it never attacks |
| Reach | 3.0 | 0 - 3 blocks, eye -> your hitbox |
| Base Attack Damage | 1.0 | weapon damage is added on top |
| Attack Interval | 12 ticks | |
| Aggro Range | 8 | |
| Max Health | 20 | 1 - 1024 |
| Armor | 0 | 0 - 30 |
| Knockback Resistance | 0% | |
| Immortal | on | refills instead of dying (/kill still kills) |
| Auto Heal + delay | on / 100 ticks | |
| Chase Players + speed | off / 0.25 | |
| Show Damage Text | on | |
| Default Weapon | empty | e.g. `minecraft:diamond_sword` |

Note: dummy hits are mob attacks, so they follow difficulty scaling (Easy 0.5x, Normal 1x, Hard 1.5x) and do nothing on Peaceful.
