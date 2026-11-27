[Back to the main page](../README.md)

# OpenKKND3D change log

OpenKKND3D is a free fan remake of KKnD (Krush Kill 'n Destroy, 1997) in full 3D, a gift for every KKnD owner for the
game's 30th anniversary. Newest version first. In an online match **every player needs the same version**: a game of
another version is turned away at the door with DIFFERENT GAME VERSION.

## OpenKKND3D 1.0.25 (27 Nov 2026)

- **The MAMMOTH TANK in proper Survivors colours:** no longer flat black. It wears the Juggernaut's navy paint with gold
  trim and steel edges, keeps its metal shine and is drawn about 5 % bigger again. Its team stripe, skull and gunner stay.
- **Captured relics wear your colours:** a captured MECH, HEAVY TANK, BISON or MAMMOTH is repainted in the style of the side
  that took it. Survivors: navy with gold and steel. Evolved: dark steel with crimson panels and bone trim. A relic nobody has
  captured keeps its old look.
- **Longer reach for flame and rocket infantry:** the Flamer and the Pyromaniac reach 20 % further, and so do the RPG
  Launcher and the Bazooka.
- A win with 0 points or in under one minute no longer shows HIGH SCORE NOT SAVED: the win screen now says that such a win
  does not enter the high score table.
- The end screen's army rows show the MAMMOTH TANK with its own name and picture, and the Unit editor's hover card shows the
  Mammoth Tank's own numbers.
- Every player in a network match needs 1.0.25 (new rules).

## OpenKKND3D 1.0.24 (26 Nov 2026)

- **Help runs to the fight:** soldiers the game sends into a fight by itself (a mate calling for help, a guard or tower
  answering, an attack-move meeting an enemy) now run, about twice their walking speed, while that enemy has fired at their
  team in the last 10 seconds and they are not yet in range. Your own move orders still walk unless the soldier himself is
  shot at, and HOLD stays put.
- **Big armies get moving sooner:** one order to a huge army starts much faster. In tests the last of about 130 to 150 units
  takes its first step after 0.4 to 0.7 seconds instead of about 1.5 seconds.
- **3 and 4 player matches:** the winner's result screen now works for a third or fourth team (its army chart is drawn and
  MAIN MENU / PLAY AGAIN are there). The SURRENDER question says YOU ARE OUT - THE OTHERS FIGHT ON when two or more other
  teams play on.
- Every player in a network match needs 1.0.24.

## OpenKKND3D 1.0.23 (26 Nov 2026)

- **Watch the match to the end:** in multiplayer, a player who is beaten first (the host too) no longer ends the match for
  everyone. The others fight on to the real end, and the beaten player watches with the fog lifted (YOU ARE OUT - YOU WATCH
  THE MATCH TO THE END) and a free camera.
- **CLASSIC mouse controls:** OPTIONS > GAME > MOUSE CONTROLS. MODERN is the default and stays as it was. CLASSIC: a left click
  moves and attacks, a right click deselects.
- **Soldiers fight back:** soldiers shot at from beyond their own range run into range and fire back. A plain move through
  fire keeps its route but runs. HOLD stays put.
- **Stronger defences:** walls and fences 3000 health (was 1500), gates 6000 (was 3000). Guard Tower and Machine Gun Nest
  1560 (was 1200), Missile Battery and Grapeshot Cannon 2340 (was 1800).
- **Unit numbers:** SERIES9 BOT health 3600 (was 1800). MAMMOTH TANK health 5040 (was 7200). BARRAGE CRAFT 25 % less damage
  and a 9.6 second reload (was 8.0).
- The Mammoth Tank is drawn 15 % bigger, in the Juggernaut's dark steel instead of khaki. Its team stripe and gunner stay.
- A safer start for online matches: the start check no longer depends on each PC's frame rate, and if it still differs the
  host sends the start again (up to 4 tries) instead of stopping at once with GAMES DIFFER.
- Multiplayer lobby: picking EVOLVED gives the Evolved colours by default (RED first). A colour you picked yourself stays.
- Enemy goo shots, flames, fires, blasts and smoke are no longer drawn where you cannot see (grey fog and black shroud).
- The game writes its log into its own folder (`logs\okk_session.log`) and keeps the last runs in `logs\history`.
- Every player in a network match needs 1.0.23.

## OpenKKND3D 1.0.22 (26 Nov 2026)

- **The MAMMOTH TANK joins the Survivors:** trained at the Machine Shop's top level for 2500, with twice the Juggernaut's
  health. It is the relic Mammoth in size, twin guns and ramming, and a Survivors machine gunner stands in its open hatch and
  fires all round.
- **Bigger attacks hit harder:** the rear infantry of a big attack looks for a free spot in range around the front rows
  instead of standing behind them, so more of them fire.
- Buildings on hills, in craters and on levelled ground sit properly on their pad: no more sunk or floating buildings.
- A damaged bridge's health bar shows only while you can see the bridge, and never over the pause menu or the panels.
- The unit limit count (used / allowed / queued) is shown. The selection corner no longer covers a hall's bar text.
- The MAIN MENU / QUIT question stays 4 seconds with a countdown. Buildings being upgraded lose the strong orange-pink shell.
- A drag box no longer picks Guard Towers with your units. A quick double Esc no longer pauses by mistake. Shift-placing
  towers goes on after a refused spot.
- The CPU plans its base with less work: less of the short stutter it caused.
- Every player in a network match needs 1.0.22 (a new unit and new rules).

## OpenKKND3D 1.0.21 (26 Nov 2026)

- **Turn your buildings:** while you hold a building to place, R turns it a quarter turn clockwise and Shift + R turns it
  back. Its door or tanker dock side is shown in brass, red when that side is blocked.
- Turnable: Outpost, Clan Hall, Machine Shop, Blacksmith, Beast Enclosure, both Power Stations, Research Lab, Alchemy Hall
  and both Radars. Walls, gates, rigs, towers, the Solar Collector and the Pig Farm do not turn.
- A turned building's units come out of its turned door and its tankers dock on the turned side. A facing whose door or dock
  would face a cliff, water or another building is refused (KEEP THE DOOR CLEAR).
- Every player in a network match needs 1.0.21.

## OpenKKND3D 1.0.20 (26 Nov 2026)

- The pieces of a destroyed Evolved building fly with their own texture and light, no more flat dark shapes in front of
  the explosion.

## OpenKKND3D 1.0.19 (26 Nov 2026)

- The broken faces of falling building and tower pieces show the building's own texture instead of a dark speckled patch.
- The floating upgrade labels are short: UPGRADING 40% over the building, the target's name and level over the lab.

## OpenKKND3D 1.0.18 (25 Nov 2026)

- **One column per Machine Shop:** each Machine Shop gets its own column of buttons beside the main column, and a click in a
  column buys at that shop only.
- **Better tips:** every button's tip has a purpose line and a stats line (health, damage, range, speed) and never covers the
  columns. OPTIONS > GAME > UI SIZE makes the sidebar and its tips bigger.
- **SURRENDER** in the pause menu, with a YES / NO step. In a team match you are out and watch while your ally fights on.
- **PING:** press M and click the map or the minimap. A ring, an arrow and a minimap dot show your team mate the spot.
- The research bar says RESEARCHING. The ally bot no longer builds towers inside your base. Soldiers in a river stand
  knee-deep. Buildings on a slope sit on a flat pad.
- Messages stay longer and are easier to read. An enemy hall shows its health bar when you hit it.
- Enemy lamps and eyes inside the fog stay dark at night.
- MASTER volume at 0 is silence, and many sounds at once are levelled instead of clipped.
- Lobby and end screen: your colour on your rows, and the oil each player spent.

## OpenKKND3D 1.0.17 (25 Nov 2026)

- Soldiers trained at the Clan Hall come out of its door small and grow to full size outside.
- OPTIONS > GAME: GROUP SELECTION FRAME (off by default) draws one frame with a count around soldiers standing together.
- **Fights on the move:** soldiers that meet enemies on the way stop, fire and walk on. You see about 25 % further than you
  shoot. When a unit dies its view stays about 10 seconds before the fog slowly comes back.
- **Solar Collectors** turn a little by day and pay +45, then fold and pay nothing at night.
- **Research labs:** green magic rises from the Evolved pot, and a hologram turns over the Survivors lab.
- Tankers park beside the Power Station when their oil runs dry. A sold rig leaves only ground.
- No building on bridges, fords or water, and your towers can go up in your ally's area.
- Units tilt and climb properly over the small hills. Camp fire flames stand upright. Shadows jitter less on HIGH.
- Worn paths between buildings are softer and show in the ally's base too. Destroyed buildings throw no flat untextured
  pieces.
- The build area while you place a building is a soft pale band by day and a dim band at night.
- The bots also train infantry.

## OpenKKND3D 1.0.16 (25 Nov 2026)

- Soldiers trained at the Outpost walk out of its door and grow smoothly to full size outside.
- The small dish beside the Outpost door turns slowly from side to side.
- The TOWERS and WALLS buttons look as grey as the other locked buttons while your base is at level 1.
- A destroyed Dirt Bike or Marauder leaves no rider sitting on the wreck.

## OpenKKND3D 1.0.15 (25 Nov 2026)

- Team match: when your base falls and your ally fights on, the fog lifts so you can watch the rest.
- The TOWERS and FENCE buttons stay grey until your base reaches level 2.
- The HIGH SCORES table no longer opens by itself after a win, and the end screen waits until the mouse button is released.
- The build area has a soft edge. The worn tracks of an enemy base show as soon as you have seen the base.
- Destroyed Evolved buildings show their own texture on the broken faces.
- Vehicles waiting by their factory no longer turn on the spot when others push past.
- Smoother play: units outside the screen cost less work, also in the middle of a fight.

## OpenKKND3D 1.0.14 (24 Nov 2026)

- **Bridges can be destroyed:** every explosion on a bridge does damage, and you can fire at one on purpose (hold Ctrl). A
  fallen bridge stays down and the units on it go down with it. The rivers have fords, so armies can still cross elsewhere.
- **Unit caps as in KKnD:** each seat may have 70 units in a 2-seat match, 60 with 3 seats and 50 with 4 seats, and at most 20
  of one vehicle type and 30 of one infantry type. The sidebar shows LIMIT on a type that is full. The bots keep to it too.
- **The opening film again:** the middle rebel runs at the tank, fires and is thrown by the rocket; the rebel archer holds his
  bow upright; the camera pulls back slowly after the word "war" while the tank's turret turns towards the crab; the title
  carries the line "30th Anniversary Edition".
- **Mega Beetle:** its spit lands as a goo spill that spreads and bubbles. Its goo and the Scorpion's shot stick to the
  vehicles and towers they hit.
- **Team matches:** when your base falls but your ally still lives, the game goes on (YOU ARE OUT - YOUR ALLY FIGHTS ON)
  until one team wins. "YOUR ALLY IS UNDER ATTACK" has its own place on the screen.
- Higher frame rate with many units: units far outside the screen cost less, wrecks no longer pile up work over a long
  match, and the first big explosions no longer make the game stutter.
- Unit editor: you place oil patches instead of a flag, every building is a free button, the mobile base unfolds into its
  base, and a Mobile Derrick sent to a placed oil patch unfolds into a rig.
- The computer players build a few fences and gates around their bases.
- The SERIES9 BOT shoots buildings too. The Machine Gun Nest and the Guard Tower reach a little further.
- New lettering: "LEVEL 2" on upgraded buildings and the oil pop-ups use the game's own pixel capitals.
- Match report: the chart tabs answer every click (and the keys 1 2 3), and the time and score stand still.
- Bikes: the Dirt Bike's lamp shines blue and the sidecar bike's lamp is warm. The Juggernaut's guns are heard.
- Destroyed buildings: their broken pieces are textured and the blast stays in front of them.
- Wrecks of wheeled vehicles fall onto the ground. Units no longer blink when wounded. No freeze right after loading. No pale
  patches of moonlight on the puddles in the rain.
- In the Unit editor, OpenZ vehicles placed against KKnD units get health on the KKnD scale.

## OpenKKND3D 1.0.1 to 1.0.13 (22 to 24 Nov 2026)

The first days after 1.0 brought a long run of quick updates. In short:

**New and bigger**
- **A new opening film:** the remade intro with a camera shake at the nuke, the rebel archer shooting from his first frame
  and a crash zoom out to the crab and the tank. It plays smoothly on slower PCs too, and the flyby film behind the start
  screen follows it without a still frame.
- **The 16 menu films** behind the start screen have quiet battle sound.
- **The hall nuke:** when a Clan Hall or an Outpost falls, its blast has a stem and cap, a slow, big shock wave, the hall blown
  into 30 or more of its own pieces and a dust haze that spreads and thins.
- **Map objects break:** rocks, the mesa, arches, ruins, wrecks, signs, trees and cacti break into their own pieces with dust,
  by day and at night.
- **Captured OpenZ relics** (Mech, Heavy Tank, Bison, Mammoth) on KKnD maps have health like a Juggernaut, and the Bison and
  the Mammoth ram every KKnD unit.
- **High scores:** every won match is saved (1 against 1, a skirmish table, an online match, a PLAY WITH BOTS match) with its
  kind, map size, side, level and date.
- **Pause menu:** THE MATCH SO FAR shows the match's numbers for every player. The match report after a match lists every
  player of a skirmish or multiplayer match.
- **A stronger CPU:** more rigs, mixed units, attack waves and hall upgrades. HARD sends its second attack earlier and in
  bigger groups and throws its whole army in when it is clearly stronger (MAYHEM too). On EASY and MEDIUM it builds a first
  defence before it sends out its second derrick.
- **Unit editor:** one EVOLVED | SURVIVORS switch over large tiles in groups, the KKnD voices, the stats table opens on the
  KKnD units, the info card shows each KKnD unit's own numbers, the Mobile Outpost and the Mobile Clan Hall deploy there, and
  SAVE and LOAD keep the placed units.
- Repair units: at most 4 per player (REPAIR UNIT LIMIT 4 OF 4).
- The launcher reads 30TH ANNIVERSARY EDITION, with a small Powered by OpenZ in the corner.

**Online**
- A third and a fourth friend who join take a free row by themselves, and a friend who leaves gives the row back.
- When the host leaves, the match goes on for the others (a bot takes the host's seat). A lost connection lets bots take
  over the missing players instead of ending the match.
- A host who waits alone for friends keeps his room and its code, and a dropped line takes the same room back by itself.
- Room codes: 5 and S, 2 and Z are told apart, and a code typed with a look-alike letter still joins.
- PLAY WITH BOTS (an online room with no other players) is played on your own PC like SKIRMISH SETUP.
- Tankers and the oil flow work for every player, and the match keeps running when a player opens the menu (MENU - THE MATCH
  RUNS ON). A player of the same side as another gets his own build column, buildings, power station and tankers.

**Looks and feel**
- The start screen, SKIRMISH and MULTIPLAYER share one clean style and size, and the seat table is laid out cleanly at every
  screen size (a right click steps a cell back).
- Bikes: the headlights are lit and their light falls on the ground in front of the wheel. Every vehicle's light pool starts
  at its front.
- Night: buildings, units and map objects no longer flash lighter and darker when they are hit; rocks, ruins and wrecks
  darken with the land at every hour. No bright white band on the horizon under the red sunset sky.
- Roads run straight into the bridge decks without a gap, and their sides blend into the ground.
- Berserker: his arrows stick in the unit or building they hit.
- Soldiers face the target they shoot at, also while they walk. Flame units show their reload ring while they cool down.
- Allies: pointing at an ally's unit or building shows a clear ALLY plate, and an ally's units never join your selection or
  your control groups.
- First-person view (the eye button in the right column): the far fog no longer covers smoke and blasts, and a dark red storm
  sky lights sunset and sunrise.
- Polish on the crab and its recoil, flame units, launch lights, repair, the alchemy glow, units in water, wrecks, screen
  shake, the small Evolved gate, cacti and rider aim.

**Fixes**
- Idle units step aside for a unit that has to drive through them.
- Tankers: with many rigs and power stations every rig and station is used, none stands still, and a selected tanker's order
  line ends where it really drives.
- PLAY AGAIN keeps the map size of the match just played. Leaving a skirmish and pressing START plays the plain 1 against 1.
- The water mirror is no longer drawn while no water is on the screen, and a match appears more smoothly after loading.
- The Mega Beetle no longer disappears for a while, and the Anaconda shows no black shapes under its turret.
- Shadows of standing things stand still on every graphics preset. Mist detail starts at LIGHT.

## OpenKKND3D 1.0 (22 Nov 2026)

The first release: both armies of KKnD, the **Survivors** and the **Evolved**, rebuilt in full 3D with their infantry,
vehicles, war beasts, buildings and towers; oil, drill rigs, tankers and power stations; a fresh desert battlefield every
match in three sizes; a CPU opponent on EASY, MEDIUM, HARD and MAYHEM; online multiplayer by room code; the Unit editor;
high scores; OPTIONS on tabs; the remade intro film; original music and voices; and the OpenKKND3D Launcher.

[Back to the main page](../README.md)
