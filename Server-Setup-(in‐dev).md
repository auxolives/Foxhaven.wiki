# Server Setup (Beta Phase)

This guide will walk you through setting up the core gameplay mechanics for your Foxhaven server.  
As the map is in **beta**, the primary configuration is handled through the `Config.json` file.  
Future updates will include distinct mission files, central economy files, and more—these will be added to the repository.

---

## Step 1: Choose Your Gameplay Preset

Foxhaven comes with two main gameplay presets. Choose the one that best fits your server’s intended experience:

- **Hardcore** – Scarce loot, tougher dynamic events, and enables custom scripts such as:
  - Penalties for low stats
  - Movement slowdown on steep terrain
  - Weight-based movement penalties  
  *Recommended default setting*

- **Casual** – Normal loot, standard economy and dynamic events, and disables all custom scripts.  
  This provides a gameplay experience closer to vanilla DayZ.

> 💡 Of course, feel free to customize either preset as you see fit.

---

## Step 2: Set Up Your `serverDZ.cfg`

Your `serverDZ.cfg` must be aligned with how time is managed in your `init.c`.

- By default, Foxhaven starts on **July 1st** and loops back on **July 21st**.
- You are free to change this period to alter:
  - Sunrise and sunset times
  - Sun angle
  - Seasonal temperatures *(configured in `cfggameplay.json`; see Step 3)*

---

## Step 3: Copy the Mission Files

Download the appropriate preset from GitHub:

👉 [GitHub – Foxhaven Server Presets](https://github.com/auxolives/Foxhaven/tree/main/server)

Then copy the mission folder:

```
mpmissions/dayzOffline.foxhaven/
```

Paste it into your server's `mpmissions/` directory.

> ❓ **Where is `weather.xml`?**  
> Foxhaven uses dynamic weather handled in:  
> `profile/Foxhaven/config.json`  
> *(see Step 4)*

---

## Step 4: Configure `Config.json`

Again, from the same GitHub page:

👉 [GitHub – Foxhaven Server Presets](https://github.com/auxolives/Foxhaven/tree/main/server)

Download and copy the folder:

```
profiles/Foxhaven/
```

Paste it into your server's `profiles/` directory.

Alternatively, you can launch your server once and it will generate the file automatically. You can then adjust it manually.

---

### Important Configuration Notes

- **Error Handling** – If your `Config.json` contains a syntax error:
  - The server will **not crash**.
  - It will log the error and load default values for that session.
  - To fix it, simply delete the file and restart the server to generate a clean one.

- **Manual Updates** – The configuration file **does not update automatically**.
  - When the map receives an update, new parameters may be added.
  - If a parameter is missing, its **default hardcore value** will be used.
  - Always check the GitHub repo or documentation for new fields to add.
