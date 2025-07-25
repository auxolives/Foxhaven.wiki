# Server Config (in-dev)

If you want to fine-tune the gameplay mechanics beyond the presets, use the detailed explanations below.

## `ConfigVersion`

This is an internal version number for the config file. If you see a warning in your server logs about the config being outdated, it's because this version doesn't match the latest version in the mod. To fix this, simply delete your `Config.json` and restart the server to generate a new, updated one.

## `isHeatBufferEnabled`

This setting toggles the vanilla "heat buffer" mechanic, which allows players to build up a temporary resistance to cold.

* **`0` or `false`**: The heat buffer mechanic is **disabled**.
* **`1` or `true`**: The heat buffer mechanic is **enabled** (vanilla behavior).

## `movementPenaltiesSettings`

This section contains all settings related to penalties that affect a player's movement and injury animation level.

### `playerEnergyWaterBloodSettings`

* **`isPenaltyEnabled`**: Toggles penalties from low character stats. When enabled, low blood, energy, or water will increase the player's "injury" level, making them move as if they were injured.

### `terrainSlopeSettings`

* **`isPenaltyEnabled`**: Toggles penalties from moving up or down steep terrain.
* **`slope..._deg`**: These values are the **angle thresholds in degrees** at which the player's animation level increases. Higher angles result in more severe movement penalties.
  * `slopeUp...`: Penalties for moving **uphill**.
  * `slopeDown...`: Penalties for moving **downhill**.

### `weightSettings`

* **`isPenaltyEnabled`**: Toggles penalties from carrying a heavy load.
* **`loadPenaltyLevel..._g`**: These values are the **total character weight thresholds in grams** at which the player receives an increasing movement penalty.
  * `1000g` = `1kg`.
  * Default `Level 1` is **50kg**.

## `weatherSettings`

This section controls the dynamic weather system.

* **`ClearWeatherChance_Percent`**, **`CloudyWeatherChance_Percent`**, **`BadWeatherChance_Percent`**:
  * These are the percentage chances for each major weather type to be chosen during a weather change.
  * The sum of these three values should equal **100**. If it doesn't, Foxhaven will automatically adjust them to maintain the correct proportions.

* **`StormThreshold`**:
  * The overcast value (from `0.0` to `1.0`) at which storms (heavy rain, lightning) can begin.
  * A value of `0.9` means storms can only occur when the overcast is 90% or higher.

* **`IsFogEnabled`**:
  * A simple toggle for the random fog system.
  * **`true`**: Random fog events can occur.
  * **`false`**: Random fog events are disabled. Note that rain will still generate a small amount of atmospheric fog.

* **`FogChance`**:
  * The percentage chance for a random fog event to occur during a weather cycle that isn't rainy.

* **`MinFog`** & **`MaxFog`**:
  * These settings control the density of random fog when it appears, ranging from `0.0` (clear) to `1.0` (very dense). Keep in mind that Foxhaven uses volumetric fog with has a very steep exponential curve—visually (Engine), increasing from `0.0` to `0.1` has a similar impact as going from `0.1` to `1.0`.
  * `MinFog` sets the lower bound for how light the fog can be.
  * `MaxFog` sets the upper bound for how dense it can be.
  * Equal values will always render the same amount of fog.