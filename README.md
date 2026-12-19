# Burnout Re-Balanced

A collection of **18 optional patches** for *Burnout Revenge* on PS2, playable in PCSX2.

I missed the moment in *Burnout 3: Takedown* when you'd slam a rival into a wall and then have to dodge their wreck on the way out of the corner. That's where Re-Balanced started.

The pack combines my own work with [community mods](#credits-and-original-projects). You can make traffic dangerous again, keep the dents from your last crash, or race against tougher opponents. Pick the changes you want.

## Installation

You'll need **PCSX2** and the **NTSC-U** release of *Burnout Revenge* (serial `SLUS-21242`, CRC `D224D348`).

1. Open [SLUS-21242_D224D348.pnach](./SLUS-21242_D224D348.pnach) and click **Download raw file** on GitHub.
2. Copy the file into your PCSX2 `patches` folder. If you already have a file with the same name, back it up first.
3. Open **Game Properties → Patches** in PCSX2. Disable older copies of the same patches, then select the ones you want.
4. Boot the game from the start. An old save state can bring back settings from a previous session.

**First race?** Try **Progressive Vehicle Damage** and **Fix Taken Out** together. Add **Disable Traffic Check - Regular modes only** when you want to dodge same-direction traffic too.

## The three core changes

| Patch in PCSX2 | What changes |
| --- | --- |
| **Progressive Vehicle Damage** | Dents and missing panels carry over between crashes. Wheels can come off during a wreck or Crashbreaker. When you respawn, the wheels return and the burn marks clear up, but the body damage stays. |
| **Fix Taken Out** | In single player, hitting a rival's wreck can take you out, even if you're the one who caused the takedown. |
| **Disable Traffic Check - Regular modes only** | Hitting cars traveling in your direction can wreck you. Leave room to get around them. |

### Game modes

This table covers the three core patches only. **On** means the selected patch applies in that mode. **Stock** means the patch is intended to leave that part of the game unchanged.

| Mode | Progressive damage | Crash on rival wrecks | Disable traffic checking |
| --- | :---: | :---: | :---: |
| Race | On | On | On |
| Road Rage | Stock | On | On |
| Traffic Attack | On | Stock | Stock¹ |
| Burning Lap | On | On | On |
| Eliminator | On | On | On |
| Crash | Stock | Stock | Stock |

¹ Traffic checking may stay disabled if you switch from Race, Road Rage, Burning Lap or Eliminator to Traffic Attack. If that happens, turn off **Disable Traffic Check - Regular modes only** and restart the game.

## Community patches

### Racing and events

- **Harder AI Insane** makes rivals faster and more aggressive. This pack includes the Insane AI preset from Burnout Revenge Nuzlocke. You can use it without playing by Nuzlocke rules.
- **Boost Overheat mechanic** adds a temperature bar and a warning beep. Ease off the boost to cool down before your car explodes.
- **Single Event Mod** lets you set up individual events. **It replaces the Multiplayer menu while enabled.** Leave it off if you want to play local multiplayer.
- **Crash mode vehicles always available** lets you select Crash vehicles in other modes.

### Props and traffic

- **Props** has three separate switches for World Tour Road Rage, Multiplayer/Single Event Road Rage and Traffic Attack.
- **Props Air Fix** stops the game from awarding airtime when you drive into props.
- **Traffic → No out of range removal** keeps crashing traffic vehicles from disappearing when they move out of range.

### Camera, effects and frame rate

- **Third person rear view** keeps the chase camera when you look back.
- **Force LOD → Keep reflections** keeps reflections visible on distant race cars.
- **Falling car parts while driving (takedowns & traffic checks)** lets you see parts fly off during takedowns and traffic checks.
- **Extra particles while driving** shows additional particle effects during gameplay.
- **60 FPS Menus** and **60 FPS Crashes & Crash Mode** are separate options. Each affects only the scenes in its name.

## Known issues and testing

- An airborne wreck or one standing on end can still trigger “Crash Escape Under Rival” instead of taking you out.
- Rivals sometimes drive straight into traffic with traffic checking disabled.
- I've tested progressive damage in Race. I'd love feedback on Traffic Attack, Burning Lap and Eliminator, especially on what happens to your wheels and paint when you respawn.

If you report a bug, please include your PCSX2 version, game mode, track, car and enabled patches. If you switched modes, mention which one you played first.

## What's next

I'd like to get rivals to dodge same-direction traffic the way they dodge oncoming cars. I also want to use what I've learned here to build mods for **Free Burn**, the Burnout Revenge PC port project.

## Credits and original projects

Thanks to everyone who made these patches and shared their work. If you enjoy a feature, check out the original project below.

| Author | Contribution |
| --- | --- |
| **Deiman** | Burnout Re-Balanced, Progressive Vehicle Damage, Fix Taken Out and the game mode conditions for traffic checking. |
| **Tri21692** | The **Harder AI Insane** preset from [Burnout Revenge Nuzlocke](https://github.com/Tri21692/BurnoutRevengeNuzlocke). |
| **Nehalem** ([Nahelam](https://github.com/Nahelam/PS2-Game-Mods) on GitHub) | **Single Event Mod**, rear view, Crash vehicles, props, reflections, traffic removal, falling car parts and particles. See [PS2 Game Mods for Burnout Revenge](https://github.com/Nahelam/PS2-Game-Mods/tree/main/Burnout%20Revenge). |
| **ScottyFoxes** | [Boost Overheat mechanic](https://github.com/ScottyFoxes/Revenge-Codes/blob/main/Boost%20Overheat%20mechanic) from *Revenge-Codes*, including the temperature bar and warning beep. |
| **SuperType1/remco** | Both 60 FPS patches, available in the [PCSX2 patch collection for Burnout Revenge](https://raw.githubusercontent.com/PCSX2/pcsx2_patches/main/patches/SLUS-21242_D224D348.pnach). |
| **26"DubRims** | Original code for disabling traffic checking. |
