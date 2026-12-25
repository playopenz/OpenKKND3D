[Back to the main page](../README.md)

# OpenKKND3D change log

OpenKKND3D is a free fan remake of KKnD (Krush Kill 'n Destroy, 1997) in full 3D, a gift for every KKnD owner for the
game's 30th anniversary. Newest version first. In an online match **every player needs the same version**: a game of
another version is turned away at the door with DIFFERENT GAME VERSION.

## OpenKKND3D 1.0.56 (25 Dec 2026)

Version 1.0.56 brings optimisations and bug fixes. Many battles run faster.

- **Windows:** the launcher looks for the new version by itself. Press **UPDATE**.
- **No launcher in your Windows folder?** Version 1.0.55 came without one, and an antivirus program may have removed the one of an older version. Download [OpenKKND3D_launcher_update_fix.zip](https://github.com/playopenz/OpenKKND3D/releases/download/v1.0.56/OpenKKND3D_launcher_update_fix.zip), copy its files into your game folder and start the launcher. Or download the full game once.
- **Linux and macOS** are experimental and not tested on real machines. Earlier versions had no launcher, so download the full game or the small launcher package once.
- **Multiplayer:** everyone in a match needs 1.0.56.

## OpenKKND3D 1.0.55 (21 Dec 2026)

- **First-person combat.** Press **Alt+F** to take control. Aim at open ground and fire with a left click. A short kick or reticle pulse confirms the shot. Nearby units fade smoothly as they pass the camera.
- **Large battles.** The game spends less time on repeated unit checks and rendering work.
- **Downloads.** Windows and Linux use IL2CPP. The experimental Intel Mac version uses Mono. On Windows, start the game directly with **OpenKKND3D.exe**.
- **Multiplayer.** Everyone in a match needs 1.0.55.

## OpenKKND3D 1.0.54: Nuclear Winter (20 Dec 2026)

- **Survival** supports one defender or two allies. Pick a horde type, reinforce the side under attack and survive as many waves as you can.
- **Domination** gives each team 500 tickets. Control Alpha, Bravo and Charlie to drain the other teams' tickets.
- **Nuke'em** puts a single silo in the centre of the map. Take it, guard the charge, pilot the missile and protect your own base with an interceptor.
- **Quick Game** keeps Deathmatch as the default. Press **M** to switch modes. The new objectives use Medium or Large maps.
- **Battlefields** now include Arctic, Islands, City and Dunes alongside Desert Wasteland. Look for garrison positions and abandoned vehicles, and watch for sandworms.
- **Defences** include deployable Sentinel and Worm Cannon units, trenches for the Survivors and spike traps for the Evolved. Bots adapt to each objective.


[Mode guide and screenshots](../README.md#new-game-modes) · [Downloads](../README.md#how-to-install)

## OpenKKND3D 1.0.41 (9 Dec 2026)

For Windows, Linux and macOS.

- WIDOWMAKER PARASITES (new): soldiers caught in a Widowmaker's net die when the net ends, or earlier if something kills them in the net, and 2 baby spiders burst out of them. Vehicles caught in the net become parasitized: 30 % slower, 30 % longer reload, they lose 10 % of their health every minute, their body turns dark, many spider legs, short tentacles and spines grow out of them and move, and goo drips from the hull with wet dripping sounds and leaves a green trail on the ground while it drives. When a parasitized vehicle dies, however it is killed, it bursts in goo, its legs and horns fly off and 4 baby spiders come out. A full repair at a Repair Bay or by a Technician or Mekanik cures it.
- **ANNOUNCER:** when one of your parasitized vehicles comes out of a fight alive, the announcer warns "Our unit is parasitized. Urgent repairs needed." (at most once every 5 minutes).
- **COMPUTER PLAYER:** HARD and XTREME computer players attack all game long again: a new wave every two minutes or so from minute 3 to 4, no long pauses after a beaten wave, and an all-out attack with every unit once they are clearly ahead.
- **COMPUTER PLAYER:** HARD and XTREME computer players may field a slightly bigger army than the player's unit limit (XTREME +25 %, HARD +10 %); never a computer on the player's own team.
- **COMPUTER PLAYER:** a rich HARD or XTREME computer no longer turns its attack home half-way: while it has money it fights on.
- **COMPUTER PLAYER:** computer players now bring the Series 9 Bot from a captured Tech Bunker into their attacks instead of leaving it beside the bunker or an oil rig.
- **RECYCLE:** recycle mode now stays on after each sale: left click sells; right click, Esc or the RECYCLE button turns it off.
- WALLS AND GATES can now be built right up against cliffs, mesas, rocks and decorations; a wall line ends flush against the cliff rock, with no gap.
- **WALLS:** a destroyed wall piece no longer leaves lit lamp parts hanging in the air.
- **PATHS:** units now pass through narrow gaps between cliffs and rocks that are wide enough, instead of driving the long way round.
- **TOWERS:** towers no longer have blind spots beside cliffs, rocks and decorations: a tower fires whenever its straight line to the enemy is clear, and the grey sectors of its range ring show only the real blind spots.
- **TOWER LIMIT:** a player can now have at most 2 Plasma Cannons (was 4), like the Rotary Cannon; the other tower limits stay at 4.
- **RANGE CIRCLES:** a selected group now shows one combined range outline instead of many overlapping circles.
- **SELECTION:** the selection marks and range rings of a big army are prepared at the start of a match, so the first big selection stutters less.
- **RIGHT PANEL:** in small game windows and with a big UI SIZE every right-panel button (including the map button) stays on the screen, an upgrade list beside the command buttons sits on one joined panel instead of floating over the battlefield, and the mouse wheel scrolls a long build list.
- **PAUSE SCREEN:** Esc in skirmish and online matches now shows a chart of the match so far (score, army and oil over time; enemy numbers only when you could already see them) and a fighting line that fits how the match is going.
- **VOICES:** with no oil the announcer now says the "not enough oil" line, never "cannot build there"; "cannot build there" is said only when the place itself is wrong.
- **VICTORY AND DEFEAT:** when a match ends, unit and announcer voices fade out and stay quiet, and the battle behind the victory or defeat screen is turned down.
- **MOBILE DERRICK:** no more red "no" sign over free oil: pointing anywhere on a free oil patch or its glowing ring shows the drill sign, and a click sends the derrick to set up there.
- POWER STATIONS no longer take a rally point: a new oil tanker always goes straight to work from the door.
- **TANKERS:** at the tanker limit, a Power Station with no tanker now takes one from a station that has two, so a station built far away beside its own rig gets used.
- RADARS of both sides get one upgrade (600 RU, 30 s at a lab) for 15 % more radar range (52 to 60 tiles).
- **DECORATIONS:** rockets and shells, including the Barrage Craft's arcing rockets, no longer fly through trees, signs, containers, rock pillars and other decorations: they hit them. Mesas and other decorations now take real damage from stray rockets and nearby explosions and break during normal battles.
- **REPAIR BAY:** the waiting line now queues at the entry end; the next vehicle rolls up while the repaired one drives off the far end, a repaired vehicle drives back to the spot it came from, and a vehicle that drove into the bay always leaves fully repaired.
- **WAR MASTODON:** it now falls by physics: away from the hit that killed it (sometimes toward it) and downhill on slopes; it lands head-first, rump-first or flat on its side, and every death lies a little differently. Six new death cries.
- **GIANT SCORPION:** 15 % more health and 15 % more damage, and its goo now slows the enemies it hits for 4 seconds.
- **TRIPOD:** walks about 17 % faster.
- **CLAN HALL AND OUTPOST:** a destroyed Clan Hall or Outpost now goes up with a full mushroom cloud.
- **EXPLOSIONS:** the haze over the land outside the map no longer draws over explosions and fires that stand in front of it.
- **BEAST SOUNDS:** crabs, beetles, scorpions, wolves, mastodons and the Widowmaker often answer with their own clicks, hisses, growls and bellows instead of always a human voice.
- **CONSTRUCTION SOUNDS:** building now plays a large varied set of hammering, welding, ratchet, saw, chain, rope and digging sounds; a new building site lands with a heavy drop sound instead of pop sounds, and the free tanker of a new Power Station and the Evolved fire pit no longer pop.
- **MONEY SOUND:** the money gauge sound plays every time in the first 3 minutes, then only while you look at the Power Station that is unloading, at most once a minute.
- **POWER STATION CRACKLE:** the electric crackle no longer repeats all the time: you hear it only when you zoom in close on a station, at most once a minute.
- **FOG:** enemy towers and buildings you are not watching no longer show glowing eyes, fires, lamps, glows or chimney smoke through the fog.
- **MAP EDGE:** a unit stuck at the map edge is moved back onto open ground and obeys orders again.
- **TOOLTIPS:** fast clicking on a build button no longer makes its tooltip blink or jump.
- **RELICS:** hovering an empty relic vehicle now also shows a small hint: "SEND ANY INFANTRY TO CAPTURE".
- **LOADING:** long loading screens now show a second tip after 10 seconds, and tips do not repeat until you have seen them all.
- **TANKERS:** a damaged or parasitized oil tanker now stands still for a Technician or Mekanik you order to repair it, so the repair finishes.
- **TANKERS:** an oil tanker no longer leans over or hangs in the air at docks, mounds and rocks.
- **MAMMOTH TANK AND RELICS:** the Mammoth Tank has 15 % more range and is 10 % faster; relic vehicles have 15 % more range, the relic Mech 20 % more.
- **INFANTRY:** all infantry of both sides have 20 % more health.
- **UNIT LIMIT:** a soldier now takes only one third of a unit slot, so three soldiers count as one vehicle.
- **KEYS:** F1 to F8 open the menus of the right panel (first menu on F1, second on F2 and so on); the help screen moved to F12. The keys can be changed in the controls list.
- **MOUSE OVER:** the frame around a unit or building under the mouse has a new look with corner brackets.
- **Every player needs 1.0.41.** A game of another version cannot join.

## OpenKKND3D 1.0.40 (6 Dec 2026)

For Windows, Linux and macOS.

- **TANKERS:** oil tankers no longer drive to a far spot before their rig or Power Station: they go straight to a free dock and wait right beside a busy one. A tanker keeps its own rig and station instead of crossing the map to another pair, a new tanker goes to work from the factory door instead of to the factory's rally point, and a new Power Station's own tanker starts at the rig beside it.
- **TANKERS:** tankers no longer float in the air beside a drill rig; they stand on the ground and only climb the real dock ramps.
- **EXIT DOORS:** a factory, hall or Power Station can no longer be placed with its exit door against the map edge, a cliff, water, rocks or another building ("EXIT DOOR BLOCKED": turn it with R so the door faces open ground), and nothing can be built on a factory's exit lane ("KEEP THE EXIT CLEAR"). Units made by a building whose door is blocked anyway now come out beside the door instead of getting stuck.
- **D KEY:** the D key no longer deploys anything: W A S D always scroll the camera. Deploy with the DEPLOY slot or by clicking the selected mobile base or derrick again.
- Clicking the build column while the HQ unpacks now says "HQ UNPACKING: WAIT UNTIL IT IS DONE" instead of nothing.
- **COMPUTER PLAYER:** the XTREME computer player attacks more often: its attack waves always fit the match's unit limit (on every level), it attacks with its whole home army when it stands at the unit limit, it keeps attacking when its army stays small instead of gathering at home for many minutes, and its raids no longer take the troops a due main attack needs and pick a new target after a failed raid.
- **COMPUTER PLAYER:** oil derricks now go only to safe patches, well away from enemy buildings and armies, never into enemy lines. After losing a rig or units near a patch the computer keeps away from it for 5 minutes; with no safe patch left it keeps its derrick at home.
- **TOWERS:** towers no longer stay silent when an enemy shoots at them from a spot next to rocks, props, cliffs or buildings: the Grapeshot Cannon now answers the Laser Soldier.
- WALLS AND GATES of both factions take twice as long to build, so they cannot be spammed.
- **GATES:** units ordered past a gate while it was still being built now use the gate as soon as it is finished, and groups of big units (crabs, beetles, mobile bases, tanks) file through their own gate one after another instead of some walking round the wall.
- STRONG TEAM COLOURS (OPTIONS > GAME) now really shows: with the option on, the cloth, armour and hide of every unit and building are drawn in a bright, saturated team colour, in every seat colour and in team matches. Off looks exactly as before.
- Double-click one of your units to select all your units of that kind on screen; hold Shift to add them to your selection.
- In the research list, fully upgraded buildings move to the bottom; buildings you can still upgrade stay on top.
- The mobile derrick limit now says how many you have and how many are still waiting in a factory queue ("MOBILE DERRICK LIMIT 4 OF 4 (2 QUEUED)").
- Units wading through rivers and fords now leave soft ripples in the water instead of blue sparks; shots into water splash as soft drops.
- Soldiers marching in a column on roads and bridges no longer walk in one exact line: each keeps his own small step to the side, pace and stride.
- Close camera (Alt+F): units you get close to now fade away smoothly instead of vanishing at once.
- **UNIT EDITOR:** the Missile Crab, Mega Beetle and Widowmaker no longer float away from their spot while the field is paused.
- **ONLINE:** rooms now start on a MEDIUM map, and hosting shows "CREATING ROOM CODE - PLEASE WAIT" until the room code appears.
- **ONLINE:** a friend who reconnects to the lobby (for example after switching VPN) now keeps one place in the room instead of appearing several times; a friend whose line goes silent in the lobby is removed after 20 seconds.
- **ONLINE:** a mobile derrick sent to an oil patch no longer reports "Location unsuitable" while it sets up.
- **FASTER ON HIGH:** lighter far shadows when zoomed out, half-resolution ambient occlusion and 2x multisampling under the same edge smoothing; the mouse-over check now looks only at units near the cursor.
- No more stutter when the first Repair Bay is placed or finished, or at the first sight of a Mega Beetle, Missile Crab or Widowmaker: they are prepared during loading.
- **Every player needs 1.0.40.** A game of another version cannot join.

## OpenKKND3D 1.0.39 (5 Dec 2026)

For Windows, Linux and macOS.

- **Repair Bay:** a Repair Bay can no longer be placed with its entry or exit against rock, a decoration or a building, and nothing can be built onto the entry or exit of a standing bay.
- The pale build area no longer marks sloped ground as free where the game then refuses the building.
- The "LEVEL 2" text after an upgrade no longer sits on top of the building's level label.
- One wording when the oil is short: "NOT ENOUGH OIL" everywhere.
- Long matches against the computer with big armies: a short stutter every half minute was reduced.
- The log no longer says that the last session ended badly after a normal quit.
- **Balance:** Plasma Cannon 15 % more damage; Missile Crab 15 % less health; Barrage Craft 15 % less health; Radar and Scrap Radar 15 % more range.
- **Every player needs 1.0.39.** A game of another version cannot join.

## OpenKKND3D 1.0.38 (5 Dec 2026)

Windows only; the Linux and the macOS versions stay at 1.0.37.

- **Speed with big armies:** unit movement, attack-move and path finding need less processor time (measured with 300 units: about a tenth less time for the game rules, a third fewer slowed-down frames). The game plays exactly as before.
- The game's log file is smaller: plain lines no longer carry a call list.
- **Every player needs 1.0.38.** A game of another version cannot join. The Linux and the macOS versions stay at 1.0.37 for now.

## OpenKKND3D 1.0.37 (4 Dec 2026)

- **Endless production in a team with a human team mate:** the endless sign of your team mate's orders no longer shows on your own build buttons and no longer blocks your clicks (the game said ENDLESS ALREADY and built nothing).
- **An endless order builds with the oil of the player who set it.** In a team it could stand still although that player had oil.
- **Mobile Derrick:** sent to an oil patch in an online match, it sets itself up when it gets there. No second click.
- The tip of a build button with the endless sign says how to take the sign off (right click: back to 10).
- **Tanker:** a Tanker with oil on board that you send to a Power Station drives there at once and unloads what it has (it used to drive to its rig first). An empty Tanker loads at its rig first; the game now says so.
- **Repair Bay:** a click on a Repair Bay with a group selected sends only the damaged vehicles and beasts. The other units stay where they are.
- **Unit editor:** a big beast or vehicle (for example the Mega Beetle) placed beside other units stays on its spot inside its selection frame, and there is no heat guard message over the field.
- **Frame rate with many units:** when the game rules need more time than a frame has (a move order for a big army, big battles, SPEED X2), the game now runs a little slower for that moment instead of dropping to a few pictures a second. Matches against the computer; network matches as before.
- **Every player needs 1.0.37.** A game of another version cannot join.

## OpenKKND3D 1.0.36 (4 Dec 2026)

- **The CPU attacks in real waves:** after every wave it waits (EASY 5:00, MEDIUM 4:00, HARD 3:15, XTREME 3:00), gathers a bigger army and comes back with it. No more endless attacks of one or two units.
- **Raids that fight back:** the CPU's raid groups fight on their whole way, grow as the match goes on and keep their own clock beside the attack waves.
- **Towers where the enemy comes from:** the CPU builds its towers on the sides of its base an enemy can really reach, not on a side that faces the edge of the map.
- **The CPU defends its main building:** when its Outpost or Clan Hall is attacked, the armed units near the base come to help.
- **Start hour:** a match starts at sunset, at sunrise or at midnight. The hour comes from the map seed, so it is the same for every player of an online match.
- **Game speed keys:** + and - change the speed of the running match one step at a time; the speed a match starts with is set in OPTIONS and shown at the start.
- **SCREEN SYNC** (OPTIONS, GRAPHICS tab, off by default): switch it on if the picture tears or jitters while you scroll the map. Every frame then waits for your monitor.

## OpenKKND3D 1.0.35 (4 Dec 2026)

- FOG OF WAR: the rocket rack and the rockets of an enemy Barrage Craft, the lights and the beam glow of an enemy Tripod and the edge glow of enemy tanks (for example the Mammoth Tank) no longer show through the fog.
- ROTARY CANNON: reaches 15 % less far, does a quarter less damage, has 15 % less health, and at most 2 per player (LIMIT 2 ROTARY CANNON).
- TRIPOD: its beam reaches 30 % further and it has 30 % more health; the beam now ends on the body of a big target (for example the War Mastodon) instead of in the air beside it.
- LASER SOLDIER: 15 % more damage.
- TECH BUNKER: the unit from the bunker goes to the player whose unit opened it, also in a team match with computer players. Computer players now use the bunker units and the relic units they get.
- WIDOWMAKER: her children walk round rocks, wrecks and other decorations instead of getting stuck in them; the drawn net goes away at the moment the caught unit is free again.
- the computer sends infantry and vehicles together in its attack waves all match long (the vehicles wait for the infantry before the last push), its infantry raids come round the side of a base, and in a team match it attacks both enemy players in turn.
- the computer (MEDIUM and up) builds its towers and walls on the edge of its base, facing the ways the enemy comes, instead of in the middle; when its base has grown, it sells badly placed towers and walls and builds better placed ones.
- SPEED: no more short stutter when a building is placed on hilly ground, and part of the work the game does every frame on a big map is cheaper; the picture is the same.
- fixed a freeze or crash that could happen at night when a unit or building with night colours was destroyed.
- every player in a network match needs this version.

## OpenKKND3D 1.0.34 (3 Dec 2026)

- no technical heat messages over the match any more: the heat guard still protects the graphics card exactly as before, and with OPTIONS, GAME: SHOW FPS AND PING on, the small corner line shows it while it holds (for example 30 FPS  HEAT GUARD 72 C).
- GATES: nothing may be built anywhere in front of or behind the whole door of a gate, between its two towers (KEEP THE GATE CLEAR); walls that join the towers in line are still allowed.
- WALLS: up to 120 wall pieces per player (MAX 120, WALLS n/120).
- every Evolved building has a faint worn patch right in front of its own door from the first minute, also when it is turned, and the passage of every gate of both sides is worn, by day and at night.
- the dotted line at the edge of the map is a little easier to see over black, unexplored ground; over open ground and grey fog it is unchanged.
- the worn ground of a base no longer blinks for a moment after a new Evolved building is finished.
- REPAIR BAY: a repaired vehicle or beast drives on forward over the far end of the deck and then home, instead of turning round on the deck; the Survivors bay has a ramp at its back end for this. The Missile Crab still leaves the Evolved bay the old way.
- ROCKETS: rockets and shells that cross a mesa, a house, a container, pipes or another decoration hit it instead of flying through, damage it and in the end destroy it; this now also holds for the Mammoth Tank's second barrel and the Barrage Craft's arcing rockets, and a unit with no clear shot drives round to find one.
- voice lines vary more: the same sentence is not repeated within five minutes.
- XTREME difficulty: the computer gets oil 15 % faster and attacks from the flank more often (about every second attack wave comes round a side of your base, and its infantry raids come twice as often).
- the computer keeps building units while its base is under attack, also when it is losing (MEDIUM, HARD and XTREME; EASY as before).
- no more stutter when a bridge is destroyed.
- GATES: a wall beside a Survivors gate runs right into the gate's tower, with no gap; a click on the open ground beside a tower builds the wall piece that joins it.
- the flames on a burning vehicle or beast sit on its body instead of floating above it.
- every player in a network match needs this version.

## OpenKKND3D 1.0.33 (2 Dec 2026)

- the dotted line that marks the edge of the map is now really drawn, faint, also under the fog of war and over unexplored ground.
- ROTARY CANNON: its head turns the short way to a target and stays where it points after a kill; after 6 seconds of firing it stops for a 4 second reload (a small reload ring like the Flame ATV's, a reload sound, the barrels run down) before it fires again; the rounds leave the four barrel mouths in turn as the barrels spin.
- REPAIR BAY: every vehicle and beast that fits drives up onto the deck (also the Missile Crab and the Mobile Clan Hall on the Evolved pad, the Mega Beetle on the Survivors pad); bigger ones (Widowmaker, mobile bases) are repaired standing in front of it; every unit goes back to its place and its old facing. A bay walled in all round says REPAIR BAY OUT OF REACH.
- the ground under Evolved buildings gets an irregular, worn outline and a used door apron; the worn paths have soft edges and ends; the passage of every gate is a little worn. All very faint.
- the build button of the Clan Hall / Outpost says BUILT when you have it (it said MAX 1).
- WALLS: at most 2 wall rows side by side (MAX 2 WALL ROWS); nothing may be built on a gate or in its way (KEEP THE GATE CLEAR); 100 wall pieces and 4 gates per player.
- 4X4 PICKUP: the gun and its gunner turn on the post (14 degrees left, 12 right) and fire only when the gun points at the target; the truck turns for targets further round; the rounds leave the barrel tip.
- REPAIR BAY: units on the deck fire at enemies in reach; a new order on the ramp or deck is obeyed at once; R with only infantry selected says REPAIR BAY: VEHICLES AND BEASTS ONLY; repair holograms and sounds on the bay.
- OPTIONS: GAME SPEED has seven steps (SLOW X0.75, NORMAL, X1.15, X1.3, X1.5, X1.75, X2); EFFECTS starts at 70 % on a new install.
- the Evolved door aprons start at the door itself; the Survivors Repair Bay no longer glows at night.
- every player in a network match needs this version.

## OpenKKND3D 1.0.32 (1 Dec 2026)

- NETWORK MATCHES: the game now computes every match the same way on every computer (also for the coming Linux and Mac versions), so a match between different computers stays in step. Before a match the room checks this; two computers that would not stay in step cannot start a match together, and the room says THESE TWO COMPUTERS COMPUTE THE GAME DIFFERENTLY.
- REPAIR BAY for both sides (800, HQ level 2; repairs cost nothing): select damaged vehicles or beasts and press R, or right click the bay: they drive up the ramp onto the deck one at a time, are repaired, and drive back to where they stood. Units too big for the deck are repaired in front of the ramp.
- a very faint dotted line on the ground marks the edge of the map, also under the fog of war.
- the top computer level is now called XTREME (it was MAYHEM; it plays the same).
- OPTIONS, GAME: MINIMAP FROM START (off by default): the minimap is there from the start of a match, without a Radar.
- four new loading screen tips about moving and attacking (attack move, plain move, force fire, way points).
- every player in a network match needs this version.

## OpenKKND3D 1.0.31 (1 Dec 2026)

- the worn paths between the buildings of a base are easier to see (a little darker and wider), still soft.
- the Rotary Cannon is now really drawn 15 % bigger, and the Worm Cannon too.
- a destroyed metal decoration (pipe bridges, pipe stacks, wrecks) no longer leaves a lower copy of itself standing; its pieces keep the model's own colours.
- the computer opponent now sends some of its attackers at the towers behind a wall, long-range units first.
- NETWORK MATCHES: a computer player that takes over a side gathers the army first and then attacks.
- when the graphics card runs very hot, the game lowers its frame rate in steps and says so, and goes back up when it has cooled down.
- NETWORK MATCHES: the "you watch the match" line and the reconnect message are placed and broken into lines more clearly.
- every player in a network match needs this version (new rules).

## OpenKKND3D 1.0.30 (30 Nov 2026)

- NETWORK MATCHES: when a player's game stands still or his connection stops, the others now wait up to 60 seconds with a countdown (it was 5 seconds), and the match goes on when his game comes back. From 10 seconds on, a waiting player can give that side to a computer player at once (HAND TO BOT, click twice).
- NETWORK MATCHES: a player whose side was given to a computer player keeps watching the rest of the match, and every message now says what really happened (no more THE MATCH COULD NOT START in the middle of a match); the messages sit under the oil counter, never over it.
- NETWORK MATCHES: a computer player that takes over a side plays at HARD level (or MAYHEM if chosen in the room).
- NETWORK MATCHES: that computer player sends the army it takes over into the attack at once and goes on building and buying units.
- ROTARY CANNON: fires for 15 seconds, then rests for 5 seconds while a reload ring fills, its barrels slow down and speed up again; its rounds leave the barrel mouths; it is drawn 15 % bigger.
- lights, rockets, muzzle flashes and other effects of enemy units no longer show through the fog of war (for example the Mammoth Tank's lights at night or Barrage Craft rockets).
- the Widowmaker's net takes a quarter of a caught vehicle's full health.
- walls and fences can be at most two pieces thick (WALLS: TWO THICK AT MOST).
- Flamers and Pyromaniacs reach about a quarter further; Riflemen and Berserkers walk 20 % faster; Bazooka and RPG infantry do 15 % more damage; the Radar sees 15 % further.
- the Giant Scorpion's goo slows the unit it hits to 60 % speed for 4 seconds; green drops show it.
- the torches on Evolved fences burn steadily by day instead of blinking.
- the drawn rounds of gun infantry, shotgunners, bikes, the 4X4 Pickup and the Monster Truck are a little smaller.
- a bridge's health bar only shows while the pointer is on the bridge.
- any unit can open a tech bunker, also the Mammoth Tank and captured relics.
- War Mastodons standing together no longer all fire on the very same moment.
- UPGRADES: a right click with the lab selected no longer cancels a running upgrade (cancel it in the RESEARCH list); buildings show their level (LV 1/3 ... MAX) and a fully upgraded building says so.
- PRODUCTION: queue as many units as you like; a player may have up to 100 units in a two player match (66 with three players, 50 with four), shown as UNITS under the oil counter; when a limit stops a purchase, the message names it.
- up to 6 Technicians or Mekaniks; at most 4 towers of each kind per player.
- a locked button (for example the Tanker at its limit) says why in its tip; two factories of the same kind always list the same units.
- tankers drive to the nearest working drill rig and Power Station instead of a far one.
- every decoration can now be destroyed, also rock heaps, junk and the wrecks in the river; pipe bridges and pipe stacks need half the damage they did.
- the worn paths between the buildings of a base are drawn again, also in network matches.
- the computer opponent waits 30 seconds before it buys a new mobile derrick after losing one, now at every difficulty.
- every player in a network match needs this version (new rules).

## OpenKKND3D 1.0.29 (30 Nov 2026)

- the computer opponent no longer rebuilds a destroyed building on the very same spot for 30 seconds, waits 30 seconds before it buys a new mobile derrick after losing one, and rebuilds its walls and gates at most once every 5 minutes, a few tiles shifted instead of on the same tiles.
- the bare cliff side that shows between the cliff rocks no longer has bright white stripes: it now looks like stacked rock in the rocks' own colour and is not lighter than the rocks beside it.
- the unit card no longer shows HIGH GROUND +10 % RANGE (the high ground bonus itself stays).
- Plasma Cannon: 20 % more damage; the glow of its first charge is a little brighter, and the first charge plays a charging sound (at most once every 3 minutes, and only when the cannon is on your screen).
- a Power Station can no longer be placed with its tanker dock facing a cliff, rocks, water or an oil patch a few tiles away (KEEP THE TANKER DOCK CLEAR): turn it with R; the computer places its stations so their tankers can reach them.
- relic tanks now lean with hills and slopes like the other vehicles.
- the stun lightning of the Tech Robot is fitted to the size of the stunned unit.
- the Widowmaker now always breaks apart when she dies, also when a Tripod kills her; beasts that fall over lie on the ground instead of resting on their leg tips.
- SELL mode: resting the cursor on a wall shows a short tip that you can drag a frame to sell many walls at once; the pieces in a dragged frame are marked with dollar signs, and one total is shown instead of one number per piece.
- soldiers shoot down Widowmaker spiderlings a little more often.
- new loading screen tips about things worth knowing (upgrades, the night and the Solar Collectors, selling, placing, tankers, secret bunkers and relic vehicles).
- every player in a network match needs this version (new rules).

## OpenKKND3D 1.0.28 (30 Nov 2026)

- fixed a crash when a Tripod's heat beam target died while hidden (for example in the unit editor, or while looking out of a unit that was being burned).
- DOUBLE WALLS: two wall lines built right beside each other (a wall two pieces thick) are drawn taller and every piece has half again as much health; when a piece of the pair falls, its partner goes back to a normal wall.
- walls, fences and gates no longer just vanish when destroyed: they break into pieces that fly, tumble and settle, and a broken stub stays.
- the first Missile Battery (and other new buildings) no longer makes the game stutter: their models and effects are prepared behind the loading screen; a destroyed Missile Battery costs much less time in its death frame.
- PIG FARMS and SOLAR COLLECTORS can be upgraded in the Alchemy Hall / Research Lab (two levels, 5 % more each); every economy upgrade now gives only a small gain (drill rig 5 % a level, power station 4 % a level).
- Technicians and Mekaniks repair 20 % faster; veteran units shoot 10 % further and slowly heal themselves (10 % of their health a minute, not in the 5 seconds after a hit).
- the Mammoth Tank and the Bison (relics and the trained Mammoth Tank) shoot 15 % further, and they charge a ram from a little further away and speed up during the charge.
- splash damage from rockets, shells, grenades, explosions, plasma balls and worm goo also hits destructible decorations; when a blocking one breaks, the way through opens.
- a unit on high ground shows HIGH GROUND +10 % RANGE on its card.
- no building, tower, wall or gate can be placed on a ramp or across two heights (GROUND NOT FLAT); units keep a little distance from cliff feet and rocks, and a gap between a wall end and a tower that a unit visibly fits through is now passable.
- OPTIONS > GAME > UI SIZE now also makes the command column, its icons, the oil plate, the minimap frame and the building labels bigger; the command buttons move into their own strip beside the column when space runs out.
- a refused build click always says why (NOT ENOUGH OIL, QUEUE FULL, UNIT LIMIT n / n, the factory level needed) with a short sound; two or three factories of the same kind now list the same full set of units in every column.
- the "base under attack" announcement plays at most once every 3 minutes.
- if a match ever starts without your base in view (or under black fog), the camera and the fog are put right at once.
- the computer opponent: about half of its army is infantry; it attacks in waves, pulls back when an attack fails and gathers a new force before the next one; from minute 10 it sends an infantry raid round your side or back now and then; it opens the tech bunker; it builds its Worm and Rotary Cannons in the mid and late game.
- the Widowmaker: her nets can no longer be dodged by a standing vehicle; her web wraps tightly round the caught unit or tower (a netted tower shows its web for the whole 4 seconds); her spiderlings come out at her full range and keep coming while she has eggs, a soldier hit by one falls backwards, fewer of them are shot down, and orphans curl up and die; her abdomen breathes, her eight legs walk on their own rig, and when she dies her launcher breaks apart and her gunner falls off.
- Rotary Cannon: stands on the ground without the sand mound; its head turns onto the target first, then the barrels spin up, then it fires; the rounds leave the barrel mouths and the barrels point at the target.
- Plasma Cannon: a new icon; its heavy head turns slower and smoother and fires only once it points at the target; its balls fly slower; the charge-up is a clean glow of its studs, arcs and barrels. The Tripod's shield now grows over it smoothly when it is first hit.
- more voice lines for units and the announcer, and more sound variations; the same line is not repeated twice in a row.

## OpenKKND3D 1.0.27 (29 Nov 2026)

- a new Evolved beast, the WIDOWMAKER (Beast Enclosure level 4, 2500): a huge black widow with a net launcher. Her net holds one tank, or up to four soldiers, in place for 5 seconds; for the first 4 seconds they cannot shoot either. She throws one net every 10 seconds, or 5 seconds after a net that missed. Spiderlings crawl out from under her and kill soldiers and bike riders they reach; soldiers can shoot them, and a spiderling with nothing left to hunt runs back into her. When she dies she breaks apart and four spiderlings burst out. At most 4 per player.
- a new Survivors soldier, the LASER SOLDIER (Outpost level 4, 175): black armour and a long laser rifle with green bolts; he fires from further away than a rocket soldier.
- a new Survivors tower, the PLASMA CANNON (Outpost level 4, 2000): two barrels that fire plasma balls one after the other, each barrel with its own recoil; its studs charge up before the first salvo and every hit lights the ground white.
- a new Evolved tower, the WORM CANNON (Clan Hall level 4, 2000): a fat worm in a ring of bones that turns and bends toward its target and spits a glob of acid like the Mega Beetle's, further than the Grapeshot Cannon.
- a new Evolved tower, the ROTARY CANNON (Clan Hall level 5, 2000): a heavy rotary machine gun on an armoured base. Its barrel cluster spins up when an enemy comes in reach, then pours out an unbroken stream of rounds from its muzzles (about four machine gun nests' worth) and slowly spins down after the last one; the heavy gun head swings round slowly, easing into and out of each turn. As tough as a Mammoth Tank. At most 4 per player.
- the TRIPOD: a tech bunker now gives either the Series9 Bot or the Tripod (half the time each). The Tripod walks slowly on three legs, turns to face its target before it fires, burns one target with a heat beam that grows stronger the longer it stays on it (the target glows dark red, then red-orange, then orange-hot), carries a cell shield over its body that breaks under heavy fire and comes back, and breaks apart into its head and legs when it is destroyed. The Mammoth Tank and the Bison cannot ram it over.
- POWER STATIONS can no longer be placed right beside an oil patch or a drill rig (TOO CLOSE TO THE OIL), and nothing may block a tanker dock (KEEP THE TANKER DOCK CLEAR): tankers no longer get stuck.
- the MONSTER TRUCK has real axles between its wheels; the FIRE ATV's nozzle and the flame soldiers' weapons glow hot while firing and cool down after.
- a new MAMMOTH TANK icon with its two big barrels.
- OPTIONS: GAME SPEED (slow, normal, fast, faster; against the computer only; the + and - keys change it in a match), SHOW FPS AND PING, a CONTROLS page (EDGE SCROLL, SCROLL SPEED, MOUSE CONTROLS, RIGHT-DRAG SCROLL, MIDDLE MOUSE: drag the map, DRAG SPEED), STRONG TEAM COLOURS (off by default).
- RENDER SCALE for very big screens: the smaller steps are now drawn sharper, with a new 50 % step and AUTO (lowers the scale only while the graphics card cannot keep up); 100 % stays the default and looks as before.
- unit editor: the SAMPLE FIGHT and CLEAR FIELD texts are corrected, the Series9 Bot is listed once, and CLEAR FIELD also removes goo and scorch marks. On the SELECT GAME FOLDER notice the message line no longer sits under the button.
- a sold tower now folds down as an orange hologram like a sold building; next to an oil patch the power station refusal says TOO CLOSE TO THE OIL; the build tooltips show the damage of one hit and the range in metres (as the unit editor); a research row says RIGHT CLICK: CANCEL while it researches.
- the MAMMOTH TANK fires its two barrels one after the other, left then right (each shell half of the volley), as in OpenZ.
- the WIDOWMAKER throws her net at the biggest enemy in reach first (a tank before a tower, a tower before bikes and soldiers), never misses a standing tower, and a netted tower stops firing for 4 seconds; she still cannot net buildings. A spiderling that catches a soldier rides him down as he falls.
- shipping containers, cranes, pipes and other big metal wreckage are solid: units drive round them instead of through them.
- the WORM CANNON's mouth wells up with thick green goo when it spits, which runs over its lips; the PLASMA CANNON's studs light up one after another with arcs of energy climbing into its head before the first salvo; a destroyed TRIPOD's heat beam goes out at once.
- POWER STATIONS and DRILL RIGS can be upgraded in the Research Lab / Alchemy Hall (to level 3): each level gives a little more (a station about 10 % more credits from every load, a rig about 12 % more oil); the computer opponent upgrades them too.
- a full TANKER sent to a power station (a click on the station or on the ground in front of it) unloads at that station and keeps using it; a tanker sent to a rig and then to a station keeps looping between those two until you change it.
- the MOBILE OUTPOST / MOBILE CLANHALL no longer unpacks from the first click at the start of a match: a click selects it, and a click on it after it has been selected for half a second unpacks it (the DEPLOY button and the D key still work at once).
- the computer opponent builds the new units and towers; every player in a network match needs this version (new rules).

## OpenKKND3D 1.0.26 (28 Nov 2026)

- the MAMMOTH TANK's gunner stands in the open hatch (his legs no longer sink into the turret roof), and the tank's front plate no longer shows a pale sheen beside the Juggernaut.
- captured RELICS and the MAMMOTH TANK: crisp steel edge lines instead of grey smears, plain dark steel tracks, worn steel on the mechs, a darker and dirtier Evolved red.
- RESEARCH and building upgrades in progress can be cancelled: right-click the research row (or right-click the building being researched while the research list is open or a lab is selected); the whole price comes back.
- TOWERS can be sold: RECYCLE now takes your Guard Tower, Missile Battery, Machine Gun Nest and Grapeshot Cannon.
- RECYCLE: drag a box to sell many of your buildings at once (one message with the total); a click still sells one; your last Outpost or Clan Hall stays.
- units your factories cannot build yet are no longer missing when you own two or more factories of a kind: they are shown locked in the first column with the level they need (Anaconda Tank, Barrage Craft, Juggernaut, Mammoth Tank, Monster Truck, War Mastodon, Missile Crab, Mega Beetle).
- tanks and beasts follow a MOVE order: they drive through to the clicked place and fire on the move instead of stopping to fight on the way (Ctrl + order still attacks on the way); ordered Anacondas no longer jink sideways from rockets; the back of a big group moves up into its place instead of stopping short.
- captured relics and the Mammoth Tank stand and fire at a target instead of rolling back and forth; the mammoth and the bison still ram.
- online: very large orders to a big army are no longer lost.
- OPTIONS > GAME: RIGHT-DRAG SCROLL (off by default): hold the right mouse button and drag to move the map; a short right click still gives the order.
- if the game cannot find your KKnD on this PC, the notice has a SELECT GAME FOLDER button: pick the folder where KKnD Xtreme or KKnD 2 is installed; the game checks that game's files there and remembers the folder. When the game is found, nothing changes.
- unit editor: a placed Mammoth Tank shows its own stats, is counted, and comes back as a Mammoth Tank after LOAD; CLEAR FIELD also clears broken tower pieces; the help card, TABLE, BALANCE and SAMPLE FIGHT use the KKnD units of both sides; the stat sets are named GAME, ENGINE, WIKI and CUSTOM.
- the licence texts in the game folder are updated, and LICENSE_EXCEPTION.txt allows the program code to be linked with the Unity engine.
- every player in a network match needs this version (new rules).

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
