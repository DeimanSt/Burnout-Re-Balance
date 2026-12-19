# Burnout Re-Balanced

A pack of 18 optional patches for *Burnout Revenge* on PS2, made to be played in PCSX2.

It started with something I missed from *Burnout 3: Takedown*. You'd slam a rival into a wall, and then you had to dodge their wreck on the way out of the corner. Revenge lets you drive straight through all of that, and I wanted it back.

Some of what's here is my own work. A lot of it comes from other people's mods, which I've gathered in one place so you can pick and choose. You can make traffic dangerous again, keep the dents from your last crash, or race against rivals who actually push you. Turn on what sounds fun and leave the rest.

## Installing

You'll need PCSX2 and the NTSC-U release of *Burnout Revenge* (serial `SLUS-21242`, CRC `D224D348`).

1. Open [SLUS-21242_D224D348.pnach](./SLUS-21242_D224D348.pnach) and click **Download raw file** on GitHub.
2. Drop the file into your PCSX2 `patches` folder. If you already have one with the same name, back it up first.
3. In PCSX2, open **Game Properties → Patches**. Switch off any older copies of the same patches, then tick the ones you want.
4. Boot the game from scratch. An old save state can bring back settings from a previous session, and that's a confusing thing to debug.

If you're not sure where to begin, try **Progressive Vehicle Damage** and **Fix Taken Out** together. When you want to dodge same-direction traffic too, add **Disable Traffic Check - Regular modes only**.

## The three changes I care most about

| Patch in PCSX2 | What it does |
| --- | --- |
| Progressive Vehicle Damage | Dents and missing panels carry over from one crash to the next. Wheels can come off during a wreck or a Crashbreaker. When you respawn the wheels come back and the burn marks clear up, but the body damage stays. |
| Fix Taken Out | In single player, hitting a rival's wreck can take you out, even if you were the one who caused the takedown. |
| Disable Traffic Check - Regular modes only | Hitting cars that are going your way can wreck you. Leave room to get around them. |

### How they behave in each mode

This table only covers those three patches. "On" means the patch applies in that mode. "Stock" means I meant to leave that part of the game as it was.

| Mode | Progressive damage | Crash on rival wrecks | Disable traffic checking |
| --- | :---: | :---: | :---: |
| Race | On | On | On |
| Road Rage | Stock | On | On |
| Traffic Attack | On | Stock | Stock¹ |
| Burning Lap | On | On | On |
| Eliminator | On | On | On |
| Crash | Stock | Stock | Stock |

¹ If you go from Race, Road Rage, Burning Lap or Eliminator into Traffic Attack, traffic checking can stay disabled. If that happens, turn off **Disable Traffic Check - Regular modes only** and restart the game.

## Patches from the community

### Racing and events

- **Harder AI Insane** makes rivals faster and more aggressive. It's the Insane AI preset from Burnout Revenge Nuzlocke, and you don't have to follow Nuzlocke rules to use it.
- **Boost Overheat mechanic** adds a temperature bar and a warning beep. Ease off the boost to cool down, or your car blows up.
- **Single Event Mod** lets you set up individual events. It replaces the Multiplayer menu while it's enabled, so leave it off if you want local multiplayer.
- **Crash mode vehicles always available** lets you pick Crash vehicles in the other modes.

### Props and traffic

- **Props** has three separate switches: World Tour Road Rage, Multiplayer/Single Event Road Rage and Traffic Attack.
- **Props Air Fix** stops the game from giving you airtime when you drive into props.
- **Traffic → No out of range removal** keeps crashing traffic vehicles from vanishing when they move out of range.

### Camera, effects and frame rate

- **Third person rear view** keeps the chase camera when you look back.
- **Force LOD → Keep reflections** keeps reflections on distant race cars.
- **Falling car parts while driving (takedowns & traffic checks)** lets you see parts fly off during takedowns and traffic checks.
- **Extra particles while driving** adds more particle effects during gameplay.
- **60 FPS Menus** and **60 FPS Crashes & Crash Mode** are two separate options, and each one only affects the scenes in its name.

## What still doesn't work, and where I need help

- An airborne wreck, or one standing on end, can still trigger "Crash Escape Under Rival" instead of taking you out.
- Rivals sometimes drive straight into traffic when traffic checking is disabled.
- I've tested progressive damage in Race and that's it. I'd really like to hear how it goes in Traffic Attack, Burning Lap and Eliminator, especially what happens to your wheels and paint when you respawn.

If you report a bug, tell me your PCSX2 version, the game mode, the track, the car and which patches you had on. If you switched modes, mention which one you played first, because that matters more than you'd think.

## What I want to do next

I'd like rivals to dodge same-direction traffic the way they already dodge oncoming cars. They do the second one fine, so the first should be possible. I also want to take what I've learned here and build mods for **Free Burn**, the Burnout Revenge PC port project.

## Thanks

None of this exists without the people below. I put their work together and added some pieces of my own. If you like something in the pack, go and look at the original project.

- **Tri21692** made the Harder AI Insane preset, from [Burnout Revenge Nuzlocke](https://github.com/Tri21692/BurnoutRevengeNuzlocke).
- **Nehalem** ([Nahelam](https://github.com/Nahelam/PS2-Game-Mods) on GitHub) made the Single Event Mod, the rear view, Crash vehicles, props, reflections, traffic removal, falling car parts and particles. Their work is collected in [PS2 Game Mods for Burnout Revenge](https://github.com/Nahelam/PS2-Game-Mods/tree/main/Burnout%20Revenge).
- **ScottyFoxes** made the [Boost Overheat mechanic](https://github.com/ScottyFoxes/Revenge-Codes/blob/main/Boost%20Overheat%20mechanic) in *Revenge-Codes*, including the temperature bar and the warning beep.
- **SuperType1/remco** made both 60 FPS patches. You can find them in the [PCSX2 patch collection for Burnout Revenge](https://raw.githubusercontent.com/PCSX2/pcsx2_patches/main/patches/SLUS-21242_D224D348.pnach).
- **26"DubRims** wrote the original code for disabling traffic checking.
- **Deiman** (me) made Burnout Re-Balanced itself, Progressive Vehicle Damage, Fix Taken Out and the game mode conditions for traffic checking.
