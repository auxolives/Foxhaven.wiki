If you want to fine-tune the gameplay mechanics beyond the presets, use the detailed explanations below.

---

## `ConfigVersion`

This is an internal version number for the config file.

- If you see a warning in your server logs about the config being outdated, it's because this version doesn't match the latest one in the mod.
- To fix this, simply delete your `Config.json` and restart the server to generate a new, updated one.

---

## `isHeatBufferEnabled`

Toggles the vanilla **heat buffer** mechanic, which allows players to build up a temporary resistance to cold.

- **`0` or `false`** – Heat buffer is **disabled**.
- **`1` or `true`** – Heat buffer is **enabled** *(vanilla behavior)*.

---

## `movementPenaltiesSettings`

Controls all penalties that affect a player’s movement and injury animation level.

### `playerEnergyWaterBloodSettings`

- **`isPenaltyEnabled`** – Enables movement penalties based on character vitals.  
  When enabled, low **blood**, **energy**, or **water** levels increase the player's injury level, causing slowed movement.

### `terrainSlopeSettings`

- **`isPenaltyEnabled`** – Enables movement penalties when traversing steep slopes.
- **`slope..._deg`** – Angle thresholds in degrees where penalties apply:
  - `slopeUp...` – Penalty applies when **going uphill**.
  - `slopeDown...` – Penalty applies when **going downhill**.
  - Higher angle = more severe animation/movement penalty.

### `weightSettings`

- **`isPenaltyEnabled`** – Enables movement penalties from carrying heavy gear.
- **`loadPenaltyLevel..._g`** – Character weight thresholds (in grams) that trigger movement penalties:
  - `1000g = 1kg`
  - Default Level 1 penalty: **50,000g (50kg)**

---

## `weatherSettings`

Controls the dynamic weather system.

### Weather Type Chances

- **`ClearWeatherChance_Percent`**
- **`CloudyWeatherChance_Percent`**
- **`BadWeatherChance_Percent`**

These define the **probability distribution** for weather types.  
The total of all three values should equal **100%**. If not, Foxhaven will auto-adjust them proportionally.

### Storm Settings

- **`StormThreshold`** – Overcast threshold (range: `0.0`–`1.0`) at which storms (heavy rain, lightning) can occur.
  - Example: `0.9` → storms only possible when overcast is 90% or higher.

### Fog Settings

- **`IsFogEnabled`** – Toggles the **random fog system**:
  - `true` – Fog events can occur randomly.
  - `false` – Fog is disabled (note: rain still creates minimal fog).

- **`FogChance`** – Probability (%) that fog appears during non-rainy weather changes.

- **`MinFog`** & **`MaxFog`** – Range for fog **density** when it occurs:
  - Values range from `0.0` (clear) to `1.0` (dense).
  - Foxhaven uses **volumetric fog** with a steep **exponential** visual curve:
    - `0.0` → `0.1` ≈ same visual increase as `0.1` → `1.0`
  - `MinFog` – Minimum density
  - `MaxFog` – Maximum density
  - If `MinFog` and `MaxFog` are equal, fog will always render at that exact density.

## `eatingAndDrinkingSettings`

Controls whether players can consume food/drink while wearing face‑blocking gear.

- **`isRestrictionEnabled`**
  - `true` *(default)* – The player **must have their mouth accessible** to eat or drink.
    - If either the **head slot** or **face/mask slot** item blocks the mouth, the action is denied until it’s removed or swapped.
    - Loose/open coverings that leave the mouth exposed won’t block eating/drinking.
    - Both slots are checked: if *either* obstructs, no eating/drinking.
  - `false` – Vanilla-style: you can always consume regardless of gear.

---

## `inventorySettings`

Defines when players can access the cargo of worn bags and backpacks.

- **`isRestrictedBagAccessEnabled`**
  - `true` *(default)* – **Backpacks on your back are NOT accessible.** You need to:
    - Take the backpack in **hands** or drop it.
    - **Small shoulder/waist/slung bags & pouches** stay accessible at all times (treated as always-within-reach gear).
  - `false` – Vanilla behaviour: any worn bag can be opened whenever.