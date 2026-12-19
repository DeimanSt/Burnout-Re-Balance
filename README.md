# Burnout Re-Balanced

A gameplay mod for **Burnout Revenge on PS2**, made for PCSX2.

I wanted to bring back some of the tension of *Burnout 3: Takedown*. Taking out a rival feels great, but what happens when their wreck slides right back into your lane?

With all three patches enabled, you have to dodge wrecks, weave through traffic and live with the damage from your last crash. You can also turn each feature on or off separately.

## Features

### Crash on Rival Wrecks

In single player, hitting a rival's wreck can take you out. Watch where the wreck lands, especially if you're following another car through a corner.

### Progressive Vehicle Damage

Dents and missing panels carry over when you respawn. Lose your hood on the first lap and you can still be racing without it on the last one.

Wheels can fly off during a wreck or a Crashbreaker. When you respawn, you get your wheels back and the burn marks clear up, but the body damage stays.

### Disable Traffic Checking

Cars heading in your direction can now cause a wreck if you hit them from behind. You'll need to find a gap instead of shoving them out of the way. Traffic checking stays available in Traffic Attack and Crash mode.

## Game modes

**On** means the patch applies when enabled. **Stock** means the game keeps its original behavior for that feature.

| Mode | Crash on Rival Wrecks | Progressive Vehicle Damage | Disable Traffic Checking |
| --- | :---: | :---: | :---: |
| Race | On | On | On |
| Road Rage | On | Stock | On |
| Traffic Attack | Stock | On | Stock |
| Burning Lap | On | On | On |
| Eliminator | On | On | On |
| Crash | Stock | Stock | Stock |

## Installation

You'll need PCSX2 and the **NTSC-U** version of Burnout Revenge for PS2 (serial `SLUS-21242`, CRC `D224D348`).

1. Download [SLUS-21242_D224D348_ReBalanced.pnach](./SLUS-21242_D224D348_ReBalanced.pnach) and copy it to your PCSX2 `patches` folder. Keep the filename as it is.
2. Open the game's properties in PCSX2 and go to **Patches**.
3. Disable any older Re-Balanced patches or standalone test versions, then enable the features you want.
4. Start the game from a fresh boot. Avoid loading a save state made with older patches enabled.

## Known issues and testing

- If a rival's wreck is airborne or standing on end, you may still get “Crash Escape Under Rival” instead of crashing.
- Rivals sometimes drive straight into traffic when traffic checking is disabled.
- Progressive damage has been tested in Race. More feedback on Traffic Attack, Burning Lap and Eliminator would help, especially after a Crashbreaker or a restart.

## What's next

I'm looking into whether rivals can dodge cars traveling in the same direction the way they dodge oncoming traffic. I'd also like to build on this work for future mods in **Free Burn**, the Burnout Revenge PC port project.

## Feedback

Found a bug? Include your PCSX2 version, game mode, track, car and enabled patches. If it happens after a crash, let me know whether you used a Crashbreaker and what happened when you respawned.

## Credits

- **Deiman** — Burnout Re-Balanced, Crash on Rival Wrecks and Progressive Vehicle Damage
- **26"DubRims and Deiman** — Disable Traffic Checking
