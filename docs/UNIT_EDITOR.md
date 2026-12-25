[Back to the main page](../README.md)

# The Unit editor

> **The sandbox of OpenKKND3D (version 1.0.56).** Every unit, beast, tower and building of both armies, free and without
> limits, on one open field. You set up the war, you give the orders, you watch what happens.

<p align="center">
  <a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_13_the_clash_panels_hidden.jpg"><img src="../media/unit_editor/web/ue_13_the_clash_panels_hidden.jpg" alt="The clash up close with every panel hidden: Mammoth Tanks and Juggernauts against War Mastodons, Mega Beetles and Missile Crabs, explosions, acid pools and flying debris" width="100%"></a>
</p>
<p align="center"><i>Two armies, one open field, no rules but the game's own. This is what the Unit editor is for.</i></p>

## What it is, and why it is fun

The Unit editor is a **playground for every unit in OpenKKND3D**. It opens a flat, open battlefield with **no bases, no
CPU, no money, no build times and no winner**. You drop the soldiers, vehicles, war beasts, towers and buildings of **both
armies** onto it, the **Survivors** and the **Evolved**, give orders to either side, press PLAY and watch them fight. They
fight exactly as in a match: the same health, damage, range, reload and speed, the same weapons, voices, blasts and
wrecks.

It answers the questions every KKnD player has asked at least once:

- How many Riflemen does it take to stop a **Mammoth Tank**?
- Does a pack of **Dire Wolves** get through a line of **Guard Towers**?
- Who wins a rocket duel at long range: three **Barrage Crafts** or three **Missile Crabs**?
- What does one **Mega Beetle** do to a squad of Bazookas, and what do twenty Bazookas do to it?

And because OpenKKND3D runs on the OpenZ engine, one button brings in the **OpenZ** robots, tanks and guns too: **KKnD
against OpenZ**, the crossover nobody asked for and everybody wants to see. Then drop a **nuke** on all of it.

**Contents:** [Opening it](#opening-it) | [The screen](#the-screen-at-a-glance) | [The dock](#the-dock-pick-a-side-a-group-a-unit) |
[Placing](#placing-units) | [Both armies](#setting-up-both-armies) | [Reading a unit](#reading-a-unit-hover-card-stats-page-and-unit-card) |
[Orders](#orders-for-both-sides) | [The fight](#the-fight-play-pause-and-speed) | [Oil](#oil-derricks-and-tankers) |
[Bases](#bases-and-buildings) | [KKnD against OpenZ](#kknd-against-openz) | [Extras and the nuke](#the-extras-oil-boxes-platforms-and-the-nuke) |
[Zombies](#zombies-and-the-zombie-launcher) | [Day and night](#backgrounds-day-and-night) | [Stats box](#the-stats-box-stats-balance-and-table) | [Save and load](#save-load-share-and-reset-stats) |
[Camera](#camera) | [Keys](#keys-and-mouse) | [Ten experiments](#ten-fun-experiments) | [Balance tips](#balance-testing-tips) | [FAQ](#faq)

## Opening it

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_01_main_menu_unit_editor.jpg"><img src="../media/unit_editor/web/ue_01_main_menu_unit_editor.jpg" alt="The start screen of OpenKKND3D with UNIT EDITOR lit in the menu on the left, under QUICK GAME, SKIRMISH and MULTIPLAYER" width="100%"></a></p>
<p align="center"><i>UNIT EDITOR sits on the start screen, right under the three ways to play.</i></p>

On the start screen, click **UNIT EDITOR**. A loading picture shows, then the field opens, empty, with the hint
**DRAG UNITS UP FROM THE DOCK**. No match starts, and nothing you do here touches your matches or your high scores.

To leave, click **MAIN MENU** at the top right, or press **Esc** until nothing is left open. The game asks **LEAVE THE UNIT
EDITOR?**: **STAY** (Esc) goes back to the field, **LEAVE** goes to the start screen. If you changed Custom stats and did
not save them (see [KKnD against OpenZ](#kknd-against-openz)), the question says so and offers **SAVE & LEAVE** (Enter).
While the question shows, the field stands still; STAY lets it run on exactly as before.

## The screen at a glance

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_02_editor_opens_empty_field.jpg"><img src="../media/unit_editor/web/ue_02_editor_opens_empty_field.jpg" alt="The Unit editor as it opens: an empty grid floor with the hint DRAG UNITS UP FROM THE DOCK, the stats box on the right listing the Survivors units, the play bar and the dock at the bottom" width="100%"></a></p>
<p align="center"><i>The editor as it opens: the empty field, the stats box on the right, the play bar and the dock at the bottom.</i></p>

| Part | Where | What it holds |
|---|---|---|
| **Top bar** | Top | MAIN MENU / UNIT EDITOR / PLAYGROUND (where you are), then **RESET STATS**, **SAVE**, **LOAD**, **SHARE**, **?** (every key and mouse button), **MAIN MENU** and the **eye** (hide the panels) |
| **Counts and the gear** | Top left | **SURVIVORS** and **EVOLVED**: how many units each side has on the field right now. While there are zombies on the field, their number stands beside them. The gear opens VIEW (zoom) and BACKGROUND (floors, DAY / NIGHT) |
| **Field** | Middle | The battlefield itself |
| **Stats box** | Right | Tabs **STATS** and **BALANCE**, the **TABLE** button, the four stat sets, and the numbers of every unit |
| **Play bar** | Above the dock | **PLAY / PAUSE** (Space), **X1 X2 X4**, **CLEAR FIELD**, **SAMPLE FIGHT**, **SOUND ON** |
| **Dock** | Bottom | The **EVOLVED / SURVIVORS** switch, **X1 X3 X5 X10 X20**, the groups, the unit tiles, the **EXTRAS**, **SPECIAL**, **PIN** and **OPENZ** |

Every button has a tooltip: point at it and it tells you what it does and its key.

## The dock: pick a side, a group, a unit

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_04_dock_survivors_vehicles.jpg"><img src="../media/unit_editor/web/ue_04_dock_survivors_vehicles.jpg" alt="The dock on SURVIVORS, group VEHICLES, from Dirt Bike to Series9; the pointer on the MAMMOTH tile shows its tip, and the EXTRAS stand on the right" width="100%"></a></p>
<p align="center"><i>The dock on SURVIVORS, group VEHICLES. Point at a tile for its tip: here the Mammoth Tank.</i></p>

The dock is the row at the bottom of the screen. From left to right:

- **EVOLVED | SURVIVORS**: one switch. It picks **which army's units the dock shows** and **which side the next units
  join**. The keys **1** (Survivors) and **2** (Evolved) do the same.
- **X1 X3 X5 X10 X20**: how many units one drop places. X20 Riflemen are twenty Riflemen, side by side.
- **The groups**, one under the other. **Survivors:** SOLDIERS, VEHICLES, BASE, BUILDINGS. **Evolved:** SOLDIERS,
  VEHICLES, BEASTS, BASE, BUILDINGS. One click changes the group; the mouse wheel over the dock steps through them.
- **The tiles**: the unit's own build picture and its name. The little **i** in a tile's corner opens its
  [unit card](#the-unit-card).
- **EXTRAS**: **OIL**, **OBSTACLE**, **BOX**, **GRENADES**, **NUKE**, **PLATFORM** and **TOWER**. See
  [The extras](#the-extras-oil-boxes-platforms-and-the-nuke).
- **SPECIAL**: **ZOMBIES**, the Zombie **LAUNCHER** and the **ZOMBIEBOSS**. See [Zombies](#zombies-and-the-zombie-launcher).
- **PIN**: pinned, the dock always stays. Unpinned, it slides away when the mouse leaves it and comes back at the bottom
  edge. **P** hides or shows it.
- **OPENZ**: swaps the KKnD tiles for OpenZ's own units. See [KKnD against OpenZ](#kknd-against-openz).

What stands in each group:

| Group | **SURVIVORS** | **EVOLVED** |
|---|---|---|
| **SOLDIERS** | Rifleman, SWAT, Technician, Flamer, RPG Launcher, Laser Soldier | Berserker, Shotgunner, Mekanik, Pyromaniac, Bazooka, Crazy Jerry |
| **VEHICLES** | Dirt Bike, 4x4 Pickup, ATV Flamethrower, Anaconda Tank, Barrage Craft, Sentinel, Juggernaut, Mammoth Tank, Series9 Bot, Tripod | Monster Truck, Marauder, Series9 Bot, Tripod |
| **BEASTS** | - | Dire Wolf, Giant Scorpion, War Mastodon, Missile Crab, Mega Beetle, Worm Larva (the Worm Cannon on the move), Widowmaker |
| **BASE** | Tanker, Mobile Derrick, Mobile Outpost, Guard Tower, Missile Battery, Plasma Cannon | Tanker, Mobile Derrick, Mobile Clan Hall, Machine Gun Nest, Grapeshot Cannon, Worm Cannon, Rotary Cannon |
| **BUILDINGS** | Outpost, Power Station, Drill Rig, Machine Shop, Research Lab, Solar Collector, Wall, Gate, Radar, Repair Bay, Trench, Interceptor | Clan Hall, Power Station, Drill Rig, Blacksmith, Beast Enclosure, Alchemy Hall, Fence, Gate, Scrap Radar, Pig Farm, Repair Bay, Spike Trap, Interceptor |

Everything is **free**: no oil, no research, no build time, no unit limit of a match. The only limit is the editor's own,
to keep huge fights smooth: **200 units a side and 400 in all** (every soldier counts as one). Zombies are counted on their
own, up to 4,000.

## Placing units

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_05_placing_three_mammoth_tanks.jpg"><img src="../media/unit_editor/web/ue_05_placing_three_mammoth_tanks.jpg" alt="Placing three Mammoth Tanks with X3: the bar at the top says click the field to place, the range ring of 18.9 m and three footprints lie under the pointer, and the stats box shows the Mammoth Tank's page" width="100%"></a></p>
<p align="center"><i>Placing with X3: the three footprints, the weapon's range ring and the bar at the top. The picture is from an earlier version: the Mammoth Tank's ring is 24.5 m now, not 18.9.</i></p>

There are two ways to put units down:

1. **Drag** a tile from the dock onto the field and let go.
2. **Click** a tile, then click the field. **Shift-click** keeps placing the same unit, click after click. The bar at the
   top (*MAMMOTH TANK SURVIVORS x3: Click the field to place*) shows what you are placing. **DONE**, a right-click,
   **Esc** or another click on the same tile stops.

While you place, the units' footprints lie on the ground at their real size, with the weapon's **range ring** and its
length in metres, so you can line up a fight at exactly the distance you want. Where there is no room, nothing is placed
and the editor says why.

**Placing on the other side.** Hold **Alt** while you click or drag a tile: those units join the **other** side. That is
how you set up a mirror match, Survivors against Survivors or Evolved against Evolved.

**Removing.** Pick units and press **Delete**, or click **REMOVE** in the stats box. With nothing picked, **Delete** takes away
the zombies within 4 m of the mouse. **CLEAR FIELD** in the play bar takes everything away at once: units, zombies,
buildings, oil patches and extras.

You can place while the field runs or while it is paused. Pause first (Space) to set up both sides calmly, then press PLAY
so both armies start at the same moment.

## Setting up both armies

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_06_two_armies_set_up.jpg"><img src="../media/unit_editor/web/ue_06_two_armies_set_up.jpg" alt="Both armies set up and paused: Survivors tanks, rocket craft and infantry on the left facing Evolved infantry, War Mastodons, Mega Beetles, Missile Crabs, Monster Trucks, Dire Wolves and Scorpions on the right; the counts read SURVIVORS 29, EVOLVED 33" width="100%"></a></p>
<p align="center"><i>Paused and ready: 29 Survivors against 33 Evolved. The stats list counts each type on the field.</i></p>

A full set-up takes a minute:

1. Press **Space** to pause.
2. Switch the dock to **SURVIVORS**, pick **X3**, drop a row of tanks, then **X10** soldiers in front of them.
3. Switch to **EVOLVED** and do the same on the other side of the field, beasts in front and rockets behind.
4. Check the counts at the top left (SURVIVORS 29 / EVOLVED 33) and the green numbers in the stats list: how many of each
   type stand on the field.
5. Press **PLAY**.

## Reading a unit: hover card, stats page and unit card

### The hover card

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_07_mammoth_tank_hover_card.jpg"><img src="../media/unit_editor/web/ue_07_mammoth_tank_hover_card.jpg" alt="Close view of the Survivors tank park; the pointer on a Mammoth Tank shows its hover card: 5040 / 5040 HP, BUILD 20 s, HP 5040, DMG 760, RANGE 18.875, DPS 149" width="100%"></a></p>
<p align="center"><i>Point at any unit: its card shows its health and five headline numbers.</i></p>

Point at any unit on the field and a small card appears: its picture, name, side and class, its **health right now**, and
five headline numbers: **BUILD** time, **HP**, **DMG** (damage per hit), **RANGE** and **DPS** (damage per second).
Here the Mammoth Tank: 5040 HP, 760 damage a shot, 149 damage a second. (The picture is from an earlier version: its reach
is 24.5 m now, not 18.875.)

### The stats page of a picked unit

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_08_picked_unit_stats_panel.jpg"><img src="../media/unit_editor/web/ue_08_picked_unit_stats_panel.jpg" alt="A picked Juggernaut with its 24 m range ring and its label JUGGERNAUT 3600 / 3600 HP; the stats box shows what it is, its strengths and weaknesses and all 14 stats" width="100%"></a></p>
<p align="center"><i>Click a unit: its range ring on the ground, its label, and its full page in the stats box.</i></p>

**Click** a unit to pick it. Its **range ring** lies on the ground, its name label shows its health, and the stats box
opens its page:

- its picture (drag it onto the field to place more), name, class and how many stand on the field;
- its side and live health, with **REMOVE** to take it off the field;
- **what it is**, in the game's own words: side, class, price in oil and weapon (*Survivors vehicle, 1500 oil, a gun*),
  what it is **best against** and what it is **weakest against**;
- all **14 stats** (table below).

**UNPICK** (or Esc) lets go. The **<** button goes back to the list.

| Stat | What it means |
|---|---|
| **Build time** | Seconds to build it in a match. Nothing is built in the editor. |
| **Squad** | How many come in one drop (1 for every KKnD unit). |
| **Health** | Its hit points. |
| **Damage** | Damage per hit. For blast weapons: at the centre of the blast. |
| **vs Grunt** | Damage per hit against infantry. |
| **Reload** | Seconds between shots. Lower is faster. |
| **Hit chance** | Chance to hit in %. Shells and rockets roll no dice (*no roll*): they fly to where they were aimed. |
| **Range** | Weapon range in metres (a map tile is 2 m). |
| **Blast** | Blast radius in metres. 0 = it hits one target only. |
| **Shell speed** | How fast its shells and rockets fly. |
| **Snipe** | An OpenZ value; *n/a* for KKnD units. |
| **Speed** | Move speed in metres a second. |
| **Run time** | An OpenZ value; *n/a* for KKnD units. |
| **DPS** | Damage per second, worked out from the others. |

*--* means a stat set does not list that value, *n/a* that it does not apply to the unit.

### The unit card

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_09_unit_card_mega_beetle.jpg"><img src="../media/unit_editor/web/ue_09_unit_card_mega_beetle.jpg" alt="The UNIT CARD of the Mega Beetle, 16 of 18: its picture, Evolved beast, 1500 oil, arcing shells, its strengths and weakness and the 14 stats" width="100%"></a></p>
<p align="center"><i>The i corner of a tile opens the unit card. Here the Mega Beetle: 4400 HP, acid shells with a 7 m blast.</i></p>

The **i** in a tile's corner (or in a row of the stats list) opens the **UNIT CARD**: a big card with the unit's picture,
what it is, and all 14 stats. **<** and **>** step through every unit of the side (*16 of 18*), **X** closes it. It is
the quickest way to read up on a unit before you place it.

## Orders for both sides

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_10_orders_for_both_sides.jpg"><img src="../media/unit_editor/web/ue_10_orders_for_both_sides.jpg" alt="Units of both sides picked at once: four Survivors tanks and three Evolved War Mastodons with their labels; the stats box reads 4 SURVIVORS 3 EVOLVED picked, Right-click: orders" width="100%"></a></p>
<p align="center"><i>4 Survivors and 3 Evolved picked at once. In the editor you command both armies.</i></p>

Unlike a match, here **you command both armies**.

- **Click** a unit of either side to pick it.
- **Shift-click**, or **drag a box** on the ground, to pick more, from both sides at once. The stats box counts them
  (*4 SURVIVORS 3 EVOLVED picked*).
- **Right-click** the ground: the picked units move there. Right-click an enemy: they attack it.
- **Ctrl + right-click**: forced attack, on any unit or object.
- **Right-click with nothing picked** picks the unit under the mouse and opens its page.
- **Esc** lets go of the picked units.

With both sides picked, one right-click on a War Mastodon sends the Survivors to attack it and the other Mastodons to walk
to it. Units also fight on their own, exactly as in a match: whatever comes into range gets shot.

## The fight: play, pause and speed

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_12_play_the_fight_starts.jpg"><img src="../media/unit_editor/web/ue_12_play_the_fight_starts.jpg" alt="Seconds after PLAY at X2: the first tracers and rockets cross the gap between the two infantry lines; the play bar shows PAUSE and X2 lit" width="100%"></a></p>
<p align="center"><i>Seconds after PLAY at X2: the infantry lines open fire.</i></p>

The play bar sits just above the dock:

- **PLAY / PAUSE** (or **Space**): starts and stops the whole field. While paused you can still place, remove, pick, read
  stats and move the camera.
- **X1 / X2 / X4**: normal, twice and four times the speed.
- **CLEAR FIELD**: removes everything at once.
- **SAMPLE FIGHT**: drops a small ready-made fight of OpenZ robots and vehicles on free ground, for a quick show.
- **SOUND ON / OFF**: mutes the battle (weapons, blasts, engines, voices) without touching your volume options. Music and
  interface sounds stay.

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_13_the_clash_panels_hidden.jpg"><img src="../media/unit_editor/web/ue_13_the_clash_panels_hidden.jpg" alt="The clash with every panel hidden: Mammoth Tanks and Juggernauts against War Mastodons, Mega Beetles and Missile Crabs, explosions, green acid pools, smoke and debris" width="100%"></a></p>
<p align="center"><i>Press H (or the eye at the top right) and every panel slides away. Only the war is left.</i></p>

**H**, or the **eye** at the top right, hides every panel (the top bar stays) for a clean view of the fight. Press it again
to bring them back. Tilt the camera down with the middle mouse button and the editor becomes a battle film.

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_14_after_the_fight.jpg"><img src="../media/unit_editor/web/ue_14_after_the_fight.jpg" alt="After the fight: the counts read SURVIVORS 7, EVOLVED 0; the surviving tanks stand among beast corpses, acid pools and burnt ground" width="100%"></a></p>
<p align="center"><i>The result: SURVIVORS 7, EVOLVED 0. The counts at the top left tell you who won.</i></p>

**Who won?** The editor has no winner screen: the fight simply runs until one side is gone, or until you stop it. The
counts at the top left tell the story (*SURVIVORS 7 / EVOLVED 0*), and the stats list shows which types survived. Wrecks,
corpses, acid pools and burnt ground stay where the battle was, until you press CLEAR FIELD.

## Oil, derricks and tankers

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_15_oil_patch_and_mobile_derrick.jpg"><img src="../media/unit_editor/web/ue_15_oil_patch_and_mobile_derrick.jpg" alt="An oil patch placed from the EXTRAS with its label OIL FIELD 75,000, and a picked Mobile Derrick with its deploy hint (picture from an earlier version: the hint now reads CLICK THE OIL: DEPLOY); its stats page says it sets up an oil derrick on a free oil patch" width="100%"></a></p>
<p align="center"><i>An oil patch (75,000 oil) and a picked Mobile Derrick (picture from an earlier version; the hint now reads CLICK THE OIL: DEPLOY).</i></p>

KKnD is a war for oil, and the editor has the real thing:

1. Drag **OIL** from the EXTRAS onto open ground. It is a real oil patch of the game, the same size and stock as on a map
   (*OIL FIELD 75,000*). Not on water, a cliff, a building or another patch.
2. Place a **Mobile Derrick** (group BASE) and click it. The hint says **CLICK THE OIL: DEPLOY**.
3. **Click the oil patch**: the derrick drives there and unfolds into a **Drill Rig**, with the match's own animation and
   sound. On or beside a patch, a second click on the derrick does the same.

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_16_drill_rig_tanker_power_station.jpg"><img src="../media/unit_editor/web/ue_16_drill_rig_tanker_power_station.jpg" alt="The derrick has unfolded into a Drill Rig on the patch; a Tanker loads at it, and a Power Station placed from the BUILDINGS group stands beside it with its own tanker" width="100%"></a></p>
<p align="center"><i>The rig pumps, a Tanker loads, a Power Station waits for the oil.</i></p>

Add a **Power Station** from the BUILDINGS group and the oil run begins: **Tankers** drive from the rig to the station and
back. Perfect for testing a raid: how many Dire Wolves does it take to stop a tanker run, and can two Guard Towers keep
them off?

## Bases and buildings

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_17_evolved_base_under_attack.jpg"><img src="../media/unit_editor/web/ue_17_evolved_base_under_attack.jpg" alt="An Evolved base built from free building tiles, the Alchemy Hall, the Beast Enclosure, the Blacksmith, a Power Station and a Clan Hall, stormed by a Survivors column of tanks and infantry" width="100%"></a></p>
<p align="center"><i>An Evolved base built from free tiles in seconds, and a Survivors column already storming it.</i></p>

- **Every building is a free tile** in the BUILDINGS group of its army. It stands **finished**, at full health, the moment
  you place it, under the game's own building rules: on open ground, not on water, a cliff, units or another building. A
  Drill Rig goes only onto a free oil patch, and snaps onto it.
- **Walls, fences and gates** are buildings too: wall in a base of your own and see what gets through.
- **Towers** (Guard Tower, Missile Battery, Plasma Cannon, Machine Gun Nest, Grapeshot Cannon, Rotary Cannon) stand in the BASE group and shoot on their
  own, as in a match.
- **The mobile bases unfold.** Place a **Mobile Outpost** or a **Mobile Clan Hall**, pick it, and click it
  again: it unpacks into its Outpost or Clan Hall, with the real animation and sound.
- **Two guns deploy and pack up.** Pick a **Sentinel** (Survivors, VEHICLES) or a **Worm Larva** (Evolved, BEASTS) and click it
  again, or press **J**: the Sentinel sets up, the larva becomes a **Worm Cannon**. The same click or key packs it up, and it
  can drive on. The hint at the top says **CLICK IT AGAIN: DEPLOY** or **PACK UP**.

Then throw an army at it. Watching a Survivors column grind through a Clan Hall's defences, building by building, is one
of the best shows the editor has.

## KKnD against OpenZ

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_18_kknd_against_openz_stat_sets.jpg"><img src="../media/unit_editor/web/ue_18_kknd_against_openz_stat_sets.jpg" alt="The OPENZ button is on: the dock shows OpenZ's ROBOTS, VEHICLES, GUNS and SPECIAL; OpenZ robot squads and tanks stand on the Survivors side against Evolved beasts; a picked OpenZ Heavy Tank shows its four stat sets OpenZ, ZodEngine, Z-Wiki and Custom" width="100%"></a></p>
<p align="center"><i>OpenZ's robots and Heavy Tanks fight for the Survivors against War Mastodons and Missile Crabs.</i></p>

OpenKKND3D runs on the engine of **OpenZ**, the 3D fan remake of Z (1996), and its units live inside the game. The
**OPENZ** button at the right end of the dock swaps the KKnD tiles for OpenZ's own five groups:

- **ROBOTS**: grunt, psycho, sniper, tough, pyro, laser and electrobot squads.
- **VEHICLES**: jeeps, light, medium and heavy tanks, the Mammoth and the Bison, the APC, the missile launcher and the
  crane, each with its driver.
- **GUNS**: gatling, gun, howitzer and missile cannon.
- **SPECIAL**: OpenZ's heroes, the shuttle, and six kinds of explosion to drag onto the field.
- **V3 FX**: more explosions to drag onto the field.

They join the side the EVOLVED / SURVIVORS switch shows, and they fight under the KKnD rules, with health on the KKnD scale
(the label of a picked OpenZ Heavy Tank reads *3500 / 3500 HP*). Press **3** for **neutral**: OpenZ vehicles and guns then
stand **empty**, and a robot squad sent to one climbs in and takes it for its side, just like the relics on the KKnD maps.
A picked OpenZ tank or mech also has **EXIT DRIVER**: the driver jumps out and the empty hull waits for the next robot to
climb in. Press OPENZ again for the KKnD units.

### The four stat sets

The buttons at the top of the stats box pick the numbers the field uses: **Game** (the game's own), **Engine** (from the
open-source Zod Engine), **Wiki** (from the fan wiki of the 1996 Z) and **Custom** (your own). They change the **OpenZ units**
on the field, every one of both sides at once.

**KKnD units always keep the game's own numbers**, the same in every set: their values are shown, not edited, in the
editor. That keeps every KKnD test honest: what you see here is exactly what fights in a match.

**Custom numbers for OpenZ units.** On an OpenZ unit's page, the Custom column holds boxes you can edit: click one, type a
number and press **Enter** (Esc goes back), or use the mouse wheel or the arrow keys for 1 % steps (with Shift, 10 %). A
right-click puts one value back, **Reset unit** puts back the whole unit, and **Custom from Game / Engine / Wiki**
copies a whole set into it. A change reaches every unit of that kind on the field at once, both sides. Custom numbers live
in the editor only: **KKnD matches always play the game's own rules.**

## The extras: oil, boxes, platforms and the nuke

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_20_nuke.jpg"><img src="../media/unit_editor/web/ue_20_nuke.jpg" alt="At night the NUKE lands in an Evolved charge in front of a Survivors base: a huge fireball, burning tanks and flying debris" width="100%"></a></p>
<p align="center"><i>The NUKE lands in the Evolved charge. It does not care whose side you are on.</i></p>

The EXTRAS at the right of the dock belong to nobody:

| Extra | What it does |
|---|---|
| **OIL** | A real oil patch of the game, for derricks, rigs and tankers (see [Oil](#oil-derricks-and-tankers)). |
| **OBSTACLE** | A see-through holographic block. It blocks every shot and every path: units walk round it. Only explosives can break it (10,000 HP): pick tanks or rocket units, then Ctrl + right-click it. |
| **BOX** | A holographic box. Drop a box onto a box and it goes on top, up to 6 high: build walls, towers and castles. It blocks shots and paths like the obstacle; when a box breaks, the boxes above it fall. |
| **GRENADES** | OpenZ's grenade crate: an OpenZ robot squad that walks over it takes its grenades. Shots and blasts can blow it up. |
| **NUKE** | A bomber flies in and drops a nuke on the spot you choose. Everything within 30 m is destroyed, everything up to 45 m badly damaged, **both sides alike**. One nuke every 30 seconds: the tile counts down. |
| **PLATFORM** | A ramp platform, half as high as a tower. Units drive up the ramp, or stand on it if you drop them there. Its ramp faces the camera: turn the view to choose the side. |
| **TOWER** | The same, twice as high. Put your tanks on the high ground and see who wins. |

## Zombies and the Zombie Launcher

The three **SPECIAL** tiles stand right of the EXTRAS. They belong to nobody and attack **both sides alike**.

| Tile | What it does |
|---|---|
| **ZOMBIES** | One click puts down a pack of **12**, X3 to X20 as many packs. They attack whoever is in range. With nobody near they wander about. |
| **LAUNCHER** | The **Zombie Launcher**. It drives to the nearest walls, towers or buildings of either side, or to the nearest units if there are none. It throws one ball of **100 zombies** over the walls, then rams the defences and blows up. It is as tough as a Barrage Craft. Destroy it before the throw and its zombies die with it. |
| **ZOMBIEBOSS** | A giant with five times the health of a Juggernaut. He walks to the nearest unit, tower, wall or building of either side and smashes the ground with his club every three seconds. The blow hurts everything around him except zombies. At most 12 on the field. |

To take a launcher or a Zombieboss away, click it and press **Delete**. SAVE and LOAD keep all three too.

## Backgrounds, day and night

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_03_background_menu_desert_floor.jpg"><img src="../media/unit_editor/web/ue_03_background_menu_desert_floor.jpg" alt="The gear's menu open: VIEW with the zoom, BACKGROUND with twelve floor styles from Survey grid to Desert dunes, the DAY / NIGHT switch, and the SHOW options; the field wears the Desert dunes floor" width="100%"></a></p>
<p align="center"><i>The gear: twelve floors, DAY / NIGHT, and what to show. Desert dunes (12) feels most like KKnD.</i></p>

The **gear** at the top left, beside the counts, opens two things:

- **VIEW**: a scale ruler, the zoom in %, zoom out, **fit** (show every unit), zoom in, and the **compass** (turns the view
  back to north).
- **BACKGROUND**: **12 floor styles**, one click each: Survey grid, Dot lattice, Micro-hex, Topographic, Range rings, Scan
  lines, Triangle mesh, Blueprint, Tactical map, Carbon hatch, Snow field and **Desert dunes**. Your floor is remembered.
  Beside it, **DAY / NIGHT**. Under **SHOW**: floor lines, a **name label on every unit** (great in big fights), and the
  floor's light motion.

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_19_night_battle.jpg"><img src="../media/unit_editor/web/ue_19_night_battle.jpg" alt="NIGHT in the Unit editor: a Survivors base with lit windows, Guard Tower searchlights and tank headlights, tracers flying into an Evolved charge of War Mastodons and Monster Trucks" width="100%"></a></p>
<p align="center"><i>NIGHT: searchlights, headlights, lit windows and tracers in the dark.</i></p>

**NIGHT** fades the field into a moonlit night in a second, even while paused: lamps, windows, headlights and the Guard
Towers' searchlights come on, and every blast lights up the dark. The editor opens by day each time.

## The stats box: STATS, BALANCE and TABLE

The stats box on the right has two tabs and a button. The **>** button (or **I**) hides it; the thin STATS rail at the
right edge (or I again) brings it back.

- **STATS** with nothing picked: the units of the army the dock shows, grouped as in the dock (SOLDIERS, VEHICLES, BEASTS,
  BASE), with **Build**, **HP**, **Damage**, **Range** and **DPS**, and in green **how many of each stand on the field**.
  Click a row for that unit's page. With OPENZ on, it lists OpenZ's units.
- **BALANCE** (key **B**): one stat at a time for every OpenZ unit, four bars per unit, one for each stat set, so you see at
  a glance where Game, Engine and Wiki disagree. **[** and **]** step to the previous or next stat.
- **TABLE** (key **T**): one big sheet with every OpenZ unit and every stat of the set in use. Click a column head to sort.
  **CLOSE**, T or Esc closes it.

To compare KKnD units, use the STATS list and the unit cards: every KKnD number is there.

## SAVE, LOAD, SHARE and RESET STATS

<p align="center"><a href="https://raw.githubusercontent.com/playopenz/OpenKKND3D/main/media/unit_editor/ue_11_load_a_saved_setup.jpg"><img src="../media/unit_editor/web/ue_11_load_a_saved_setup.jpg" alt="The LOAD A FILE window over the field: the saved file openz_custom_stats.json with its date, the box Also load its units ticked, OPEN FOLDER and LOAD" width="100%"></a></p>
<p align="center"><i>LOAD: your saved files, newest first, with "Also load its units" for the whole field.</i></p>

All four are in the top bar.

- **SAVE** writes your Custom stats and **the field** (units, towers and buildings with their health and places, plus the
  holographic extras, zombies, Zombie Launchers and Zombiebosses) into one small file, `openz_custom_stats.json`, in your **Documents** folder under **OpenKKND3D**,
  then **UnitEditor**. SAVE always writes the same file name, so a new SAVE replaces the last one. To keep a set-up, copy
  or rename the file in that folder.
- **LOAD** lists the files in that folder, newest first. **LOAD** takes a file's Custom stats (the field switches to the
  Custom set). Tick **Also load its units** and the field is cleared and built again as it was saved. **OPEN FOLDER** opens
  the folder on your PC, so you can drop in a file a friend sent you.
- **SHARE** saves the file and shows where it is (**COPY FILE PATH**, **OPEN FOLDER**), so you can send your set-up to a
  friend in any chat. OpenKKND3D sends nothing anywhere by itself.
- **RESET STATS** asks first (**RESET ALL CUSTOM STATS?**), then puts every Custom value back to the game's own numbers. The
  file stays as it is, so LOAD can bring its values back.

## Camera

| Input | Action |
|---|---|
| Mouse wheel | Zoom in or out, towards the mouse pointer |
| W A S D, arrow keys, screen edge | Move the view |
| Hold the middle mouse button and drag | Turn the view (left / right) and tilt it (up / down) |
| Compass (gear, VIEW) | Turn the view back to north |
| Home, or fit (gear, VIEW) | Show every unit on the field |
| Double-click on empty ground | Centre the view there |

In the editor the right mouse button is only ever an order or a pick: it never moves the view.

## Keys and mouse

| Input | Action |
|---|---|
| Drag a tile onto the field | Place it |
| Click a tile, then the field | Place it (Shift-click keeps placing; DONE, right-click or Esc stops) |
| Alt + click or drag a tile | Its units join the other side |
| Click / Shift-click / drag a box | Pick units of either side |
| Right-click | Ground = move, enemy = attack; nothing picked = pick and open its page |
| Ctrl + right-click | Forced attack |
| A second click | Deploy a picked Mobile Outpost, Mobile Clan Hall or Mobile Derrick. Deploy or pack up a Sentinel or Worm Cannon |
| J | Deploy or pack up the picked Sentinel or Worm Cannon |
| Click an oil patch | Send the picked Mobile Derrick there to set up |
| Space | Play / pause |
| 1 / 2 / 3 | New units join the Survivors / the Evolved / neutral (empty OpenZ vehicles and guns) |
| Delete | Remove the picked units. With nothing picked: the zombies within 4 m of the mouse |
| H | Hide / show every panel |
| I | Show / hide the stats box |
| P | Show / hide the dock |
| T | TABLE on / off |
| B | BALANCE tab on / off |
| [ / ] | Previous / next stat in BALANCE |
| Home | Show every unit |
| Esc | Close the last thing open; with nothing open, LEAVE THE UNIT EDITOR? |

The **?** button in the top bar shows the keys and mouse buttons in the game. The keys do nothing while you type a number
into a Custom box.

## Ten fun experiments

Each one takes a minute to set up. Pause first, place both sides, press PLAY, and set X2 or X4 if it takes too long.

1. **Twenty against the beast.** Survivors, SOLDIERS, **X20 Riflemen**. Then VEHICLES, X1, hold **Alt** and drop **one
   Mammoth Tank** on the other side, 30 m away. Its card says it is weakest against infantry, but its shells hit soldiers
   for 470 with a 6.25 m blast. Twenty rifles against 5040 HP: who breaks first? Run it again with X20 Flamers.
2. **The stampede.** Survivors: a gun line of four **Guard Towers**, with two **Juggernauts** (best against infantry)
   behind them. Evolved: **X10 Dire Wolves** and **X5 War Mastodons**, far away. Pick every beast, right-click behind the
   towers, and watch the charge.
3. **A relic against the column.** Evolved side, press **OPENZ**, VEHICLES: drop one OpenZ **Mammoth**. Press OPENZ again,
   switch to SURVIVORS and drop **X5 Juggernauts**. Steel of two worlds; then swap the Mammoth for the **Bison** or the
   **Heavy Tank** and run it again.
4. **Rocket duel at long range.** Three **Barrage Crafts** (30 m reach) against three **Missile Crabs** (32 m). Place them
   just outside each other's rings, then order both sides to attack. Two metres of reach: does it decide the duel?
5. **Fire at close quarters.** **X10 Flamers** against **X10 Shotgunners**, ten metres apart. Then **Pyromaniacs** against
   **SWAT**. Flame is deadly up close, but it has to get there.
6. **Storm the walls.** Build a Survivors base: an Outpost, a ring of **Walls** with a **Gate**, two **Guard Towers** and a
   **Missile Battery**. Then send **X20 Bazookas** and two **Mega Beetles** at it. How long does the gate hold?
7. **Night raid.** Gear, **NIGHT**. Searchlight towers and a few tanks on one side, an Evolved charge out of the dark on
   the other. When the charge reaches the towers, drag a **NUKE** into the middle. Everything within 30 m, both sides.
8. **Mirror match.** Evolved against Evolved: drop **X10 Bazookas**, then hold **Alt** and drop **three War Mastodons** on
   the other side. Rockets made for vehicles against walking tanks: who is the real anti-beast unit?
9. **The oil war.** Two oil patches, a derrick and a Power Station for each side, far apart. Let the tankers run, then send
   **Dirt Bikes** and **Marauders** to raid the other side's tankers. Defend with a Guard Tower or a Machine Gun Nest.
10. **King of the hill.** Drop a **TOWER** platform, turn the view so its ramp faces the enemy, and put an **Anaconda Tank**
    on top. Send **X20 Berserkers** at it. Then build a holographic **BOX** castle around the hill and do it again.

Bonus: put one **SERIES9 BOT** of each army in the middle of the field and let them settle it with Tesla bolts.

## Balance-testing tips

- **Pause first.** Set up both sides while paused, then press PLAY so both start at the same moment.
- **Keep it fair.** Same X count on both sides, and the same distance. The range rings while placing show where each
  weapon reaches; place both armies just outside each other's rings.
- **Mirror it.** Hold Alt to put the same unit on both sides: a fight of equals shows whether your set-up itself is fair.
- **Read before you fight.** Damage, reload and DPS on the card tell you how fast a unit kills; HP tells you how long it
  lasts. A unit with a blast (Mammoth Tank, Mega Beetle, Barrage Craft) shines against packed groups, so test it against a
  tight block and against a spread line.
- **Check the class.** *vs Grunt* is the damage against infantry. A big gun with a low *vs Grunt* struggles against
  soldiers, and the card's *best against* and *weakest against* lines say the same in words.
- **Run it more than once.** Move the armies a little and run the fight again: one fight can turn on a lucky spot. SAVE
  your set-up and use LOAD with **Also load its units** to build the same field again for every try.
- **Watch the counts.** The SURVIVORS / EVOLVED counts at the top left and the green counts in the STATS list are your
  score sheet. Pause the moment one side breaks and read what is left.
- **Speed and silence.** X4 gets through long fights fast; SOUND OFF keeps a big test quiet.
- **Name labels** under the gear (SHOW) make a crowded fight readable.

## FAQ

**Does the Unit editor change my matches?**
No. KKnD matches always play the game's own numbers. The editor shows the KKnD units exactly as they are, and Custom
numbers only change OpenZ units inside the editor.

**Is there a CPU opponent?**
No. You give the orders to both sides, and the units fight on their own whenever an enemy comes into range.

**Who wins?**
Nobody announces it. The fight runs until one side is gone or you stop it, and the counts at the top left show the
result.

**Do units cost anything?**
No. No oil, no build time, no research, no limit of a match. The editor's only limit is 200 units a side and 400 in all,
and up to 4,000 zombies.

**Can I put Survivors against Survivors?**
Yes: hold Alt while you click or drag a tile, and the units join the other side.

**How do I load a set-up a friend sent me?**
Click LOAD, then OPEN FOLDER, and put the file in that folder. Next time you open LOAD, it is in the list. Tick Also load
its units to get their whole field.

**Does OpenKKND3D send my files anywhere?**
No. The file stays on your PC. Sharing it is up to you.

**Why can't I edit a KKnD unit's numbers?**
Because the editor shows the KKnD units exactly as they fight in a match. Their numbers are the game's own, the same in
every stat set.

**Can I place buildings?**
Yes, every building of both armies, finished and free, from the BUILDINGS group. The mobile bases unfold into their
Outpost or Clan Hall, and a Mobile Derrick sent to an oil patch unfolds into a Drill Rig.

**Can I play with zombies here?**
Yes. ZOMBIES, LAUNCHER and ZOMBIEBOSS stand under SPECIAL in the dock. They attack both sides. In a match against the CPU the test menu
(**Alt+P**) has them too. A match in which you use it does not count for the high scores.

[Back to the main page](../README.md)
