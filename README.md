# Wildforge

Lead three monsters through Fernvale, hunt for a key in shifting dungeons, and face bosses that move like chess pieces. Between expeditions, tend crops at home or open Creator to build your own world.

## Start playing

Open the game link below on a desktop browser, or download `index.html` and open it locally. No installation or build step is needed. Choose a new adventure or continue a save.

| Default keys | Action |
| --- | --- |
| W A S D | Move, combining directions for diagonal steps |
| R | Toggle running in the overworld and at home |
| Esc | Open the Start menu while exploring |
| Q / E | Cycle the active monster |
| 1 / 2 / 3 | Order a strike, guard, or mend |
| T / B | Open the team or bag |
| M | Tap to toggle the dungeon map or hold to peek |
| Space | Wait a turn in a dungeon |
| P | Save your adventure |

Use **Start → Controls** to change bindings. Running keeps the same dungeon turn rules and duel timing.

## Dungeon tactics

Each step, wait, attack, item use, or lead change advances the dungeon by a turn. Teammates act from their own squares. Strike looks for a reachable enemy, Guard protects the team, and Mend prioritizes healing. Press an order key twice quickly to give the whole team that order. In a separate battle, switching gives the opponent a response without triggering allied attacks.

In **Creator → Dungeon**, adjust targeting, positioning, damage, pursuit, vision, and which actions trigger teammates. Under **Moves**, choose tile range and who can use each move automatically.

## Create a world

Switch to **Creator** to edit terrain, encounters, forms, moves, types, and classes. Choose **Player** for your character, **Events** for an NPC or trainer on a map tile, or **Forms** for a monster.

1. Import a PNG, WebP, or JPEG sheet, or choose a saved sheet.
2. Set the frame size and spacing. Select a direction and frame slot, then click a cell on the sheet. Add up to eight frames per direction.
3. Put the idle pose first in the walk cycle. Preview the animation and choose **Apply & save**.
4. For players and NPCs, add a separate run cycle if you like. Missing run directions reuse walk frames at a faster pace. NPCs can play a pose in place. Monster battle artwork stays independent.

## Brindle Quay and the Orchard Coast

On a fresh map walk six steps east and five north from Fernvale. Follow the lane north into town. Follow the west road to Mothpine Trail for the brass lens. Bring it to the resident just east of the crossroads. The lens opens the ridge tunnel. Look for the listener at the north end of Glass Dunes, then search Lantern Mine.

Walk into people or counters to interact. The red roof offers healing and the blue market sells tonics. The house offers planting advice. The violet arena hosts a trainer. Open Esc → Navigator for connections and coordinates. Esc → Team lets each companion stay behind or follow you. Bag contains the armory and a class pocket key when unlocked. Esc → Settings opens Creator and key bindings.

Existing projects keep their maps. To add the coast, export a backup, then select an unused entrance tile in Creator → Events with passable ground below. Choose **Connect Brindle Quay** once and save the world. All ten new maps use normal editable layers, gate destinations and events. For new events, use matching flag names to connect a Find or Tutor to a Task, Gate or Hollow.

## Grow your own supplies

Walk two steps west from the original start to reach the cottage. In Explore, select a species and soil. Click a plot to plant, click again for each required watering, then walk outdoors. Dry crops pause partway through growth. A blue mark means water is needed and gold means harvest. Click again to pick. Preferred soil saves time. Starter seed is free. Replant fruit spends one harvested unit for one extra unit at harvest.

Try Clearleaf in peat with one watering and 16 steps. Open Bag outside combat to feed a monster, give it a triggered crop, sell produce or craft supplies. Clearleaf cures a condition. Tide berry protects against subsequent matching hits. Only one temporary food effect is active per monster. Sell produce to buy tonics at Spindle Market.

Creator → Farming adds species and edits growth, soil, yield, thresholds, three stage images, effects, triggers, prices and crafting. Use small PNG, JPEG or WebP files up to 180,000 bytes per stage. Save world and export a backup. The first three species retain legacy inventory slots. Custom images count toward browser storage limits.

## Architecture and test status

The offline game is one self-contained HTML file. The editor and adventure share map, tile, species, class, move and crop definitions. A versioned farm schema stores definitions with the world. Garden beds, progress flags, follower choices and harvest inventory live in the adventure. Maps use three 16-pixel layers and separate event records. The renderer generates the original scenery offline.

The current release is a playable development build. Local tests cover the 12 default maps, 26 gate approaches, a continuous 192-input route to the mine, crop processing and save continuity. Full campaign balance, every terrain combination, advanced story scripting, movable puzzles across the original world and persistent base relocation still need work. The hollow currently checks a learned flag. It opens immediately on interaction. Legacy dungeons still have their original entrances. A project export contains no player save.

## Saves and sharing

Saves and edits stay in this browser on this site. The offline file and the hosted game have separate storage. Clearing site data removes local progress. Use **Export** in Creator to back up a world with its sprite sheets. The world file excludes adventure progress. Share only artwork you have permission to distribute.

## Play

[Play Wildforge on GitHub Pages](https://sedna11infinity.github.io/Wildforge/)
