# Server Setup (Beta Phase)

This guide will walk you through setting up the core gameplay mechanics for your Foxhaven server. As the map is in beta, the primary configuration is handled through the `Config.json` file. Future updates will include distinct mission files, central economy files, and more, which will be added to this repository.

## Step 1: Choose Your Gameplay Preset

Foxhaven comes with two main presets. Choose the one that best fits your server's desired experience.

* **Hardcore:** Scarce loot, more difficult dynamic events and enables custom scripts like penalties for low stats, steep terrain, and carrying heavy loads. This is the recommended default.
* **Casual:** Normal loot, central economy and dynamic events. Disables custom scripts. This provides an experience closer to vanilla DayZ.

> Of course, feel free to customize it as you see fit

## Step 2: Set up your serverDZ.cfg

Your serverDZ.cfg needs to be concomitant to your server init.c time management. By default, Foxhaven is meant to boot on July 1st and will circle back every July 21st. You are free to change this to change sunrise, sunset times, sun angle, and temperatures (configurable in cfggameplay.json ; see step 3).

## Step 3: Copy the Mission Files of your Choice

Copy the entire `mpmissions/dayzOffline.foxhaven/` folder [🌐 from your chosen preset](https://github.com/auxolives/Foxhaven/tree/main/server) and paste it in your server's `mpmissions/` folder.

> No weather.xml? Yes, the weather is handled in the `profile/Foxhaven/config.json` ; see step 4.

## Step 4: Configure `Config.json`

Copy the entire `profiles/Foxhaven/` folder [🌐 from your chosen preset](https://github.com/auxolives/Foxhaven/tree/main/server) and paste it in your server's `profiles/` folder. Or just launch the server once to automatically generate it and adjust it accordingly.

### Important Configuration Notes

* **Error Handling:** If your `Config.json` has a syntax error, the server will **not** crash. It will log the error and load default values for that session. To fix this, you can delete your `Config.json` to have a clean one generated on the next restart.
* **Manual Updates:** This configuration file does **not** update automatically. When the map receives an update, please check back here for any new parameters to add to your file. If new parameters are missing, it will load their default hardcore values.