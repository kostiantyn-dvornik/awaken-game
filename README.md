# Awaken

**Awaken** is a ZX Spectrum space game by Rage Technologies (1998–2005): trade between
space stations, fly and fight in 3D, jump between real neighbouring stars and land on
planets. The original game was never finished; this is a recovered, playable version
running in the Unreal Speccy emulator.

https://www.youtube.com/watch?v=TURDB1ZeUjw

> The game was never completed: expect rough edges and unfinished parts.

**A short history.** In the late 1990s Rage Technologies released an Awaken demo that
amazed the Spectrum scene: an Elite-style game with graphics beyond Elite's, and
promises that would have made it a cult classic. The full game never came out. Years
later its sources became public; the team **KCS (Karlo Computer Software)** compiled the
station part from them and published it in the electronic magazine **ZX Time** (issue 15)
with Lamurik's article *Awaken second breez*. This recovery starts from the same six source disks and joins the
station, space flight and planet surfaces into one game.

## Download and play

1. Download the latest **`Awaken-Windows-N.zip`** from
   [Releases](https://github.com/kostiantyn-dvornik/awaken-game/releases/latest).
2. Unpack it anywhere.
3. Run **`Play.cmd`**.

This repository holds only the releases and this guide; the same guide comes as
`README.md` inside the ZIP.

Nothing else needs to be installed on Windows x64. On a clean PC the Microsoft Visual
C++ 2022 x64 runtime may be required.

| Key | Action |
| --- | --- |
| **Alt+Enter** | Fullscreen on / off |
| **F12** | Restart the game |
| **Shift+Esc** | Capture / release the mouse |
| **Esc** | Close the open station window |

Click the game window to capture the mouse.

## The station

You start at the station near Earth with **25 000 credits** and a clean legal status.
The station is a desk of buttons; use the mouse: **left button** selects, **right
button** cancels.

| Button | What it does |
| --- | --- |
| **Map** | The galaxy map: choose the next star; **Planets** shows its planets and their facts |
| **Goods** | Buy and sell commodities; every station has its own prices |
| **Contracts** | Take and hand in delivery contracts |
| **Ship Gear** / **Skimmer Gear** | Buy equipment, such as the power ray for cargo containers |
| **Ships** / **Skimmers** | Buy another ship or surface vehicle |
| **News** | Market news |
| **Options** | Difficulty, mouse, music and key bindings |
| **Saves** | Save and load (also **Ctrl+S**) |
| **Launch** | Leave the station |

## Flight

| Key | Action |
| --- | --- |
| **Space** / **Ctrl** | Throttle / brake |
| **S** / **X** | Pitch up / down |
| **K** / **L** | Turn left / right |
| **N** / **M** | Roll left / right |
| **A** | Laser |
| **G** | Hyperspace jump to the star chosen on the map |
| **P** | Ship system: map, hold, ship and contracts, with the flight paused |
| **D** | Analysis of the object ahead |
| **Q** | Anti-missile system |
| **B** | Power ray on / off (when fitted) |
| **H** / **C** | Lock / clear the missile target |
| **1**, **2**, **3** | Missiles |

All flight and surface keys can be changed in **Options → Ship / Skimmer**.

- **Docking.** Fly into the station at speed **32 or less**. Faster than that inside its
  docking zone destroys the ship, and a new game starts.
- **Landing.** Near a planet, slow down to **64 or less**: the automatic landing takes
  the ship down.
- **Hyperspace.** Choose a star on the map at a station (the circle shows how far your
  fuel reaches), launch and press **G**.
- **Fuel.** Flying close to a star collects fuel by itself while the hold has room. Fuel
  takes hold space: one unit is one tonne.
- **Combat.** Pirates and UFOs attack; a pirate shot down pays a bounty and raises your
  combat rating. Do not shoot traders.

The small compass shows the planets of the system and the station.

## Planet surface

| Key | Action |
| --- | --- |
| **S** / **X** | Speed up / slow down and reverse |
| **K** / **L** | Turn |
| **A** | Laser |
| **B** | Lift off |

On living worlds, shoot trees and drive over the wood they leave; on lifeless worlds the
same objects are brick blocks that give ore. Wood and ore fill your hold and sell at the
station. Some lifeless planets keep an ancient pyramid: drive up to it to find an
artifact worth 500 credits.

## Xbox controller

An Xbox (XInput) controller works out of the box: connect it before or while the game
runs; it acts while the game window is active. Its buttons are tied to game actions, so
they keep working after you reassign keys.

**Station and ship system**

| Control | Action |
| --- | --- |
| Left stick / D-pad | Move the cursor |
| **A** | Select |
| **B** | Back / close the window |
| **RB** | Scroll lists |
| **Start** | Launch (at a station) / back to flight (in the ship system) |

**Flight**

| Control | Action |
| --- | --- |
| Left stick | Pitch (pull back to climb) and turn |
| Right stick left / right | Roll |
| **RT** | Laser |
| **RB** / **LB** | Throttle / brake |
| **LT** | Boost |
| **A** | Analysis of the object ahead |
| **B** | Power ray on / off |
| **X** | Lock a missile target / clear the lock |
| **Y** | Hyperspace jump |
| D-pad up | Fire a missile |
| D-pad right | Anti-missile system |
| D-pad down | Switch the view |
| Left stick click / right stick click | Drop cargo / drop a mine |
| **Start** | Ship system |

**Planet surface**

| Control | Action |
| --- | --- |
| Left stick left / right | Turn |
| **RB** / **LB** | Speed up / slow down and reverse |
| **RT** | Laser |
| D-pad | Look up, down, left, right |
| **Y** | Lift off |

## Where to go

- The **Solar System** and eleven real neighbouring stars — Alpha Centauri, Barnard's
  Star, Wolf 359, Lalande 21185, Sirius, Epsilon Eridani, 61 Cygni, Procyon, Tau Ceti,
  Altair and Vega — have stations to trade at.
- **300 catalogue stars** on the map are unexplored until your first visit. They have no
  station: bring enough fuel to come back, or refuel at the star.

## Saves

**Ctrl+S** at a station opens three save slots. They are kept on `saves/AWKSAVE.trd`. When
the emulator asks on exit whether to save the changed disk, say yes. When you install a
newer version of the game, copy your `saves/AWKSAVE.trd` into it.

## If something goes wrong

**F12** restarts the game. Please report the problem with what you were doing at the
time.

## Rights

The game, its graphics and music and the ZX Spectrum ROMs remain the work of their
authors. The emulator is Unreal Speccy; its notices and source are in `notices/`. See
`RIGHTS.md`.
