# Nubo Shooter — Extraction Protocol

An ASCII survival arena built on [Daisy](https://github.com/nubolang/daisy). The engine remains reusable and unchanged; all expansion rules, content, rendering and persistence belong to the shooter.

## Install Daisy

Download all packages for this game with nubo:
```
nubo download
```

## Run

Use a Nubo build with the native `@std/terminal`, monotonic clock and `io.StringBuilder` APIs (the same runtime required by Daisy 0.1).

```sh
nubo main.nubo --loglevel error
```

The main menu lets you deploy, buy equipment before playing, read the field guide or confirm a new campaign. Only Ctrl+C exits the process. Escape returns to the menu or closes the current screen. A fresh campaign starts with $100.

The bundled version-2 checkpoint is preserved byte-for-byte. **Back up your current `shooter/state.json` before replacing files.** Existing v2 saves are read automatically and subsequently saved as v3. Upgrades, shield, armor and charges are persisted. Arena positions, collected pickups, enemies, temporary effects and open doors are not persisted; resuming from disk rebuilds the saved wave, as before. The main menu can also resume the current arena without reloading it from disk. Game-over exits do not overwrite the last checkpoint.

For a completely isolated campaign, with no checkpoint reads or writes:

```sh
SHOOTER_FRESH=1 nubo main.nubo --loglevel error
```

## Controls

| Key | Action |
| --- | --- |
| Arrow keys / WASD | Move and face direction; navigate menus |
| Shift + WASD | Strafe without turning |
| IJKL | Aim without moving |
| Space / F | Fire / melee |
| 1–8 | Equip weapon or buy numbered shop item |
| R | Reload; return to menu after game over |
| B | Open or close the categorized shop |
| Left/right, N/M, Tab | Switch shop sections |
| C | Activate a purchased cloak charge |
| P | Pause / resume; arrows pan the map while paused |
| N | Start the next wave after clearing enemies and nests |
| V | Save checkpoint |
| Escape | Return to main menu / close submenu |
| Ctrl+C | Save and quit |

## Equipment and upgrades

The four shop sections are weapons, armor, upgrades and supplies. All purchases can be made before deployment or during a mission. The shop freezes the simulation.

| Equipment | Price | Effect |
| --- | ---: | --- |
| Tactical vest | $90 | 13 maximum HP, 6 shield |
| SWAT armor | $260 | 16 maximum HP, 12 shield |
| Auto reload | $120 | Start reload automatically on empty |
| Quick reload | $180 | Permanent half reload duration, rounded up |
| Emergency auto refill | $75 | One instant full magazine on empty, up to 3 charges |
| Medical treatment | $50 | Restore up to 5 HP |
| Instant ammunition | $35 | Refill current magazine immediately |
| Shield repair | $55 | Refill shield when armored and at full HP |
| Cloak charge | $85 | Six seconds of stealth, up to 3 charges |

Armor upgrades are permanent and refill health and shield on purchase. Shield absorbs damage first; overflow damages health. Only when injured below approximately two-thirds HP is movement throttled (two simulation ticks between movements, three at one-third or less). At full health the original movement repeat is unchanged. A sprint boost temporarily overrides injury slowdown and grants two successive tile steps per movement input, still checking collisions and pickups for every step.

Cloak prevents new enemy targeting and contact attacks. Existing projectiles remain dangerous; firing or melee breaks cloak immediately. Cloak and sprint durations run on simulation time and therefore freeze in menus and pause mode.

## Exploration

| Glyph | Meaning |
| --- | --- |
| `K` | Key, collected by walking over it |
| `+` | Locked supply-room door; opens on contact with a key |
| `$` | Supply cache, containing cash |
| `A` | Instant ammunition for equipped weapon |
| `>` | Eight-second sprint boost |
| `C` | Six-second instant cloak pickup |
| `X` | Destructible zombie nest, from wave 5 |

Every arena includes a locked supply room and cleared routes to the key, entrance and open-world pickups. Room placement alternates between sides and key location varies by wave. The nest spawns at most one zombie every five seconds and never spawns above a total of 12 living zombies. Any normal attack can damage it. Destroy the nest to stop reinforcements, then clear the remaining enemies. The intermission lets you explore or buy equipment before pressing N for the next wave. Boss waves still occur every ten waves.

## Runtime and performance

The default **12 ticks/s, 30 FPS, 85 ms held-key repeat and 125 ms initial repeat delay** are unchanged. Rendering uses Daisy's retained rows and dirty-row invalidation. The new exploration system uses at most six per-wave pickups and one nest, bounded spawn attempts, and the existing spatial index. No pathfinding or full-map work runs every frame. Base maps are 84x26, growing with the wave; the logical viewport is still 68x20 in a 72x25 surface. Use a terminal at least 73x25. Arrow-key survey pans only the camera while the simulation is frozen. Resume brings the player back inside the camera dead zone.

No shell launcher, external packages or separate keyboard threads are needed. The terminal backend is owned by Daisy. The bundled benchmark measures actual runtime work on your installed Nubo.

## Structure

```text
main.nubo                   Menu-enabled game entry point
shooter/
  game.nubo                 Scene, input, combat and progression
  gear.nubo                 Armor and reload rules
  menu.nubo                 Main menu and field guide
  shop.nubo                 Categorized loadout UI
  exploration.nubo          Pickup/nest types and wave layout
  mapgen.nubo               Procedural terrain
  save.nubo                 Version 2/3 checkpoint loading and v3 writing
  layers/                   Retained terrain, items, entities and HUD
  state.json                Original checkpoint
  ...
examples/                   Headless tests and examples
```

## Tests

```sh
nubo examples/expansion-test.nubo --loglevel error
nubo examples/smoke-test.nubo --loglevel error
nubo examples/feature-test.nubo --loglevel error
nubo examples/benchmark.nubo --loglevel error
```

The expansion test exercises menu dispatch, shop tabs, armor overflow, auto/fast refill, pickup and locked-door mechanics, injury, sprint, cloak, paused camera, nest destruction, wave intermission and Ctrl+C exit. All tests use nonpersistent scenes. The benchmark reports actual measurements rather than estimated performance claims.

This expansion has been statically checked; Nubo is unavailable in the authoring environment, so its runtime tests and terminal visuals have not been executed there. Run the expansion test with your installed Nubo before replacing a working installation.
