# ForgePact — Hero Siege Season 10 Offline Mod Panel

A one-click control panel for tuning your **offline, single-player** Hero Siege runs.
Set monster density, special-content rates and drop multipliers from a small local
panel; settings are applied live while the game runs and re-applied on every launch.

[![Latest release](https://img.shields.io/github/v/release/falorfrozen-cmd/ForgePact)](https://github.com/falorfrozen-cmd/ForgePact/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/falorfrozen-cmd/ForgePact/total)](https://github.com/falorfrozen-cmd/ForgePact/releases)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue)](LICENSE)

## At a glance

- **What it is:** a desktop panel and an in-game plugin that change Hero Siege's own
  systems: monster density, special content (rifts, portals, Chaos Towers), drop
  rates, combat stats and dozens of quality-of-life options. Every modifier starts off.
- **Who uses it:** offline Hero Siege players. Its releases on this page have been
  downloaded more than 3,300 times.
- **Actively maintained:** 40 releases since June 2026. After each Hero Siege
  update the plugin is ported to the new game build, with a test suite in
  [`tests/`](tests).
- **Offline only:** it works only with anti-cheat (EAC) off, on a copy of the game
  you play offline. It never runs online and does not bypass anything.
- **Install:** download the latest release, run `ForgePact.exe`, press
  **Install Mod Plugin**, then **Launch Modded Game**. Details are in
  [How to use](#-how-to-use).
- **Part of a toolkit:** ForgePact is one module of the
  [Hero Siege Offline Toolkit](https://github.com/falorfrozen-cmd/hero-siege-offline-toolkit),
  with [HS Offline Launcher](https://github.com/falorfrozen-cmd/HS-Offline-Launcher)
  built into its launch button and [HS Offline Tracker](https://github.com/falorfrozen-cmd/HS-Offline-Tracker)
  built into its Tracker tab.
- **License:** [AGPL-3.0](LICENSE), including the modified Aurie and YYToolkit it ships.

## ✨ Features

| Feature | What it does |
| --- | --- |
| **Monster Density** | 1–5× more enemies in 0.5 steps (1, 1.5, 2 …), through the game's own `Enemy_Creator` spawners |
| **Special Content** | Rift Portals, Battlefields, Cursed Orbs, Summon Portals, Chaos Pillars, Chaos Tower — up to 100× per zone |
| **Drop Rates** | Gold, Dungeon Keys, Angelic Keys, Chaos + Crystal Keys, Bifröst Key, Relics and Prime Evil Parts (Key of Terror, bosses only) — up to 100×. Gold multiplies the amount per drop: each gold drop is still one coin, worth that many times as much; the other drops multiply as before |
| **Mining Ore Multiplier** | Loot → Mining Ore Multiplier, 1–10×. Scales the stack quantity of ore awarded by mining; x1 is normal. A worn Miner's Helmet replaces it with 4× instead of stacking |
| **Mining Ore Extra Rolls** | Loot → Mining Ore Extra Rolls, 1–10, off at 1 (the default). Every mining node you finish pays out that many times: that many sets of the node's ore, and that many chances at the dig's rare bonus finds, which still only come if your character has the find stats for them. Character, guild and mining XP count once per node (measured; mining XP checked in play on 2026-10-19: the extra rolls repeat the ore, not the mining XP); quest progress is meant to as well, but that is not confirmed, so until a dig shows otherwise it may come once per roll. The floating XP texts of the extra rolls are removed as each roll ends, so one XP text shows per node, carrying the dig's real mining XP (seen in play on 2026-10-19). If an extra roll ever fails, ForgePact stops rolling, leaves the node dug out, turns extra rolls off until you restart the game and writes one `miningrolls: an extra roll failed` line to `out.txt`, instead of passing the failure back to the game (the 2.3.0 crash, #222); the 2.3.1 fix was checked in a game session on 2026-10-19, digging with 3 rolls, with no crash. Works together with the Mining Ore Multiplier (each set is multiplied); a worn Miner's Helmet is built to give each set its 4×, but that combination has not been measured in play. Checked in play on 2026-10-02 through the panel: 3 rolls dropped three stacks of a Copper Vein's ore, 1 roll one stack ([details](docs/mining-ore-research.md)) |
| **Miner's Helmet** | A signature helmet forged in the Item Editor. While worn: 4× ore from every mining node, and Vein Resonance - finishing a dig also digs the two nearest veins within 192 units that you could mine yourself (4× each, no chaining). Mods → Items shows whether it is worn ([details](#miners-helmet)) |
| **Angelic / Unholy Drops (Experimental)** | ForgePact's own die per kill; on a hit it builds one of the game's real Angelic / Unholy uniques (never a signature item, see [Signature drops](#signature-drops)). x2 = 1 in 7,500 kills, each step adds a die, typable |
| **Combat Modifiers** | Total Damage, Attack Speed, Faster Cast Rate, Skill Haste, All Skills, Defense, Life/Mana Replenish, physical and spell Critical Chance/Damage ([Skill Haste and All Skills](#skill-haste-and-all-skills)), and for your own skills Projectile Speed, Projectile Amount and Area of Effect, each off by default ([Skill sliders](#skill-sliders-projectile-speed-projectile-amount-and-area-of-effect)). While Total Damage, a physical or spell Critical Chance/Damage, Faster Cast Rate, Skill Haste, All Skills or a skill slider is on, a shortened number too large for the game to show (100 trillion or more, which crashed the game before 2.4.0) reads `99999B` instead; the damage itself is unchanged ([details](docs/damage-number-crash-research.md)) |
| **Character Stats** | Experience, Magic Find and Movement Speed use the character's current total value, including equipment bonuses |
| **Full Map Reveal** | Clears fog of war in every zone, so waypoints, dungeon entrances, chests, shrines and mining nodes show immediately (toggleable; F5 in-game also toggles it). Its sub-toggle marks every monster pack on the map: most packs do not exist until you walk near them, so the map shows one marker per pack, by pack kind, without creating a single monster; the pack is born by the game when you get close and its real dots replace the marker. Mini boss, legion and champion packs, which the game creates as you arrive, are meant to keep their marker until the pack is killed; not yet confirmed, so a marker may disappear early (legion and champion not yet seen in a test). A second, off-by-default sub-toggle keeps the old behaviour of really spawning every pack on arrival, which costs frame time for the whole zone at high density. Markers are small icons by pack kind (ivory skull normal, hooded face ambush, magenta horned mask ancient, cyan helmet champion, gold chest colossal chest, amber skull trio legion, crowned crimson skull mini boss); spawners closer than ~96 px to each other, such as density copies, share one icon with a count badge. The icons are written to `<game>\bin\bp_ipc\packmarks\<kind>.png` on first use and never overwritten, so you can replace any of them with your own PNG (any size, transparent background; `packmarks reload` picks it up in a running game). Plugin command `packmarks` (`stat`, `icons 0|1`, `iconscale <mult>`, `reload`, `cluster <world px|0>`, `badge 0|1`, `style <kind|all> <subimage> <r> <g> <b>`, `radius <kind|all> <px>`, `fill <kind|all> 0|1`, `outline 0|1 [px]`, `alpha`, `ring 0|1`, `scale`, `list`) adjusts the look live; dots by kind are the fallback when an icon cannot be loaded |
| **Pet Collects Quest Items** | While your pet is out it walks to pick-up quest items on screen and collects them one at a time, crediting the objective through the game's own collect, and moves on from an item it cannot collect. Pick-up items only; activate/break/talk objectives are left alone |
| **Pet Collects Relics** | Off by default (plugin command `petrelic 1` / `petrelic 0`). While your pet is out it walks to relics lying on screen and picks them up for you one at a time, through the game's own pickup, raising the relic you own by one level as picking it up yourself does. A relic you already own at 10/10 is never targeted, so with only 10/10 relics on screen the pet stays idle. Separate from Pet Collects Quest Items; with both on, the pet fetches one thing at a time ([details](#pet-collects-relics)). Collect checked in a live game on the research build; relics were placed by a test command, not natural drops |
| **Pet Moves On From Loot It Cannot Pick Up** | Off by default. With a lot of loot on the ground the game's own pet can stay on one item, hopping around it without taking it (#94). With this on, the pet moves on from loot it cannot pick up: an item it has stayed on for about 1.5 s is left alone for about 10 s and the pet goes for the rest. That hold is for items on the ground: a coin (gold) the pet gives up is only turned away from, not held back, so the pet may try it again sooner. A target that is not loot at all - an old item id the game reused for something else on the map - is given up the moment it is seen instead. It picks nothing up itself and does not change what the pet collects. Not yet confirmed in a live game |
| **Mark A Running Toggle Skill** | For a fixed set of toggle skills measured in-game, each either with its toggle sub-talent allocated or a toggle on its own: a soft red outline appears around that skill's skill-bar slot the whole time the toggle is running, and disappears when it stops. A skill outside that set is not covered, and a plain cast lights nothing (off by default) |
| **Stop Double Cast Re-casting A Toggle Skill** | A double cast proc can cast one of that same fixed set of toggle skills a second time on its own, flipping its toggle straight back; with this on, that extra cast is skipped and the toggle stays the way your press left it. It only steps in when you actually have the skill's toggle sub-talent, or the skill is a toggle on its own; your own presses and other skills' double casts are untouched (off by default) |
| **Restart Zone At Any Time** | The pause menu's Restart works straight away, in combat too, instead of waiting until you have been out of combat for a few seconds. Use the mouse: Restart lights up once the cursor is on it (off by default) |
| **Far Scenery Sleep** | Mods → Quality of Life, off by default. A zone's far trees, bushes, hay, rocks and fences are put to sleep, so the game stops walking them every frame, and wake again before they come into view. In Act_01_01 about 4,200 of 6,200 instances sleep and the game's own work per frame falls by about a sixth. Shrines, chests, piles, traps, walls and monsters are never touched; towns, menus and persistent rooms are left alone ([details](#far-scenery-sleep-lighter-frames-in-busy-zones)) |
| **Jump Through Scenery** | Mods → Quality of Life, off by default (plugin command `jumpscenery 1` / `jumpscenery 0`, `jumpscenery stat`). Your universal jump carries you over rocks, fences, carts and other scenery that stop it today, when your mouse cursor is on open ground past the scenery: the landing is checked where the jump is aimed, and a jump aimed into the scenery itself stays blocked as in the game. On at launch, it waits for your character to load before it hooks in. The first jump after loading needs no practice jump, and changing zone keeps what it learned about your jump. Locked doors and zone gates still block it. Some jumps the game itself refuses to start stay refused ([details](#jump-through-scenery-jump-over-the-props-that-stop-it)) |
| **Loot Announcements** | Mods → Quality of Life, off by default (plugin command `lootann 1` / `lootann 0`, `lootann stat`). Offline play shows no chat line when a great item drops; online play announces it. With this on, a Heroic, Angelic or Unholy item the game drops on the ground is announced once in the in-game chat, as a `<your character>: found <item name>` line laid out like the game's online announcement, your character's name in orange and "found <item name>" in the colour that announcement uses for the item's rarity (green Heroic, pale yellow Angelic, crimson Unholy); if the game refuses that line, the old red `SERVER:` line is shown instead (not the game's own online announcement; colours checked in play on 2026-10-23 with placed items). Satanic, Mythic and lower items, gold, gems, materials and relics are not announced, and neither are items you drop yourself from the bag. In the Chaos Tower, where the game holds a floor's drops until the floor is cleared, the line comes when the floor's loot lands at its end (checked in play on 2026-10-23 on a first floor with a placed Heroic item). Checked in play on 2026-10-04: a placed Heroic and Angelic item announced, a Satanic one not, an item dropped from the bag not announced again, nothing with the switch off, and a drop from a kill announced ([details](#loot-announcements)) |
| **Always Show Chaos Pillar Mods** | Mods → Quality of Life, off by default (plugin command `pillartips 1` / `pillartips 0`, `pillartips stat`). A Chaos Pillar shows its box of mods only while your mouse cursor is on it. With this on, every Chaos Pillar on screen shows its box without being hovered, like a strongbox in Path of Exile: the game's own box, text and colours. A pillar that leaves the screen hides it again, and a pillar you have activated stops showing its box. Mouse play only; gamepad is not supported. Checked in a game session with mouse play ([details](#always-show-chaos-pillar-mods)) |
| **Sell Loot Your Filter Hides** | Mods → Quality of Life, off by default (plugin command `autosell 1` / `autosell 0`, `autosell stat`). With this on, an item your loot filter hides is sold the moment it drops: it leaves the ground and you get the gold a merchant would pay for it, through the game's own gold routine. Nothing is added to the merchant's buyback list. Items the filter shows, gold, Gems of Incarnation and anything in town are never touched, and only drops from the moment it is on are sold. With **Sleep loot your filter hides** also on, the sale comes first and only what cannot be sold is put to sleep. Checked in a game session; not yet seen in play: a key, tarot card, material, socketable or relic dropping, the buyback list, stacked items, a Chaos Tower floor and co-op ([details](#sell-loot-your-filter-hides)) |
| **Flight Charms** | Mods → Items, three switches, all off by default (plugin command `flightcharm elf\|wings\|broom 1` / `0`, `flightcharm stat`). Three charms of ForgePact's own: **Pocket Elf** (Satanic, one cell), **Gabriel Wings** (Angelic, 2x2, 1-12% less physical and magic damage taken) and **Witch's Broomstick** (Unholy, 1x5, +10-100% movement speed), each with its own icon and a gold Flight line. While you wear one, you walk through scenery and are drawn in front of it, tree canopies included, and you walk through monsters too, though they still hit you (owner-confirmed in play, 2026-10-13); walls, zone gates, locked doors and the map's edge still stop you, though a few stone walls the game builds as scenery, such as the town church's, can be crossed (measured as scenery in a game session, not yet walked with a charm on). The game counts only one flight charm at a time. Each switch lets its charm drop from the game's own rolls (Pocket Elf among the SS uniques a kill can drop, at the rarity and tier of Aimbot.exe, the other two from the Angelic roll); a charm you own works either way. Offline only. Checked in three game sessions on a research build, drop rates included, plus the owner's play check for monsters, and in a fourth Pocket Elf dropped from a kill, with its share raised for the test ([details](#flight-charms-pocket-elf-gabriel-wings-witchs-broomstick)) |
| **Mark 1 Set** | Mods → Items → **Mark 1 set** and **Mark 1 drops**, both off by default (plugin commands `mark1set bonus 1` / `mark1set bonus 0`, `mark1set drops 1` / `mark1set drops 0`, `mark1set stat`). Four Satanic pieces of ForgePact's own, like the game's own set pieces: the Mark 1 Helmet, Body Armor, Boots and Gloves, each with its own art and its own rolled stats (Defense, Enhanced Defense and more, sockets on the helmet and body armor). With the switch on, the set gives a bonus at 2, 3 and 4 pieces worn (`+500 Defense`; then All Resistances and Replenish Life; then All Skills, `+750 to Life` and Physical Damage Taken Reduced). With all four worn, the skills on your Q, E, R and Y slots cast themselves whenever the game lets them, by priority in Q, E, R, Y order: a skill with a cooldown as soon as it is ready, a skill with no cooldown continuously, fired the way an item's proc fires a skill (a toggle skill is pressed, only while it is off); an automated skill cannot be cast by hand and its icon is drawn grey, each slot outlined; each automated skill drains about 1% of your maximum mana a second, taken off your mana regeneration; your jump always goes three times as far toward your cursor, over scenery, and lands only where you can walk (until it has learned your reach, a jump can stop short of its landing); in exchange you walk at half speed, and a cast still slows you as it does without the set. With **Mark 1 drops** on, the pieces drop from kills (seen in Hell), through the draw the game uses for a kill's unique items, among its SS uniques like the game's own SS set pieces, and join the Heroic roll a vault runs; how often a kill gives one at the normal setting is not measured. Checked in play: the pieces, their art and stat ranges, the set bonus at 2, 3 and 4 pieces, the jump, the half walk, the Q, E, R, Y order with a toggle skill on R, the lock on casting by hand, the grey icons, the mana drain, and all four pieces dropping from kills with their share raised for the test; a piece from a vault not yet ([details](#mark-1-set)) |
| **Goburin's Head pity** | Mods → Quality of Life, off by default (plugin command `gambapity <1-200>` / `gambapity off`, `gambapity status`). A switch and a slider from 1 to 200. Each slot machine explosion without a head counts one, and the explosion that reaches your number drops exactly one Goburin's Head; then the count starts over. If the game drops the charm itself, the count starts over too. The count carries over between machines and between sessions, kept in `forgepact_gamba_pity.json`. Checked in play on 2026-10-06 with the number at 2: the first machine to explode dropped nothing and was counted, the second dropped one Goburin's Head, and the count started over. A head the game drops on its own has not been observed yet ([details](#goburins-head-pity)) |
| **Extra Packs As You Approach** | Mods → Quality of Life, off by default; matters only with Monster Density above 1x. Monster Density's extra spawners are made within about 3,000 px of you, and ahead of you as you move, instead of across the whole zone at once, so the far ones cost nothing until you get there. Up close nothing changes: in Act_01_01 at 5x the spawners and monsters within 1,500 px of the player were the same, while the zone held 430 spawners instead of 1,570 and the game's own work per frame fell from 84% to 70% of a 60 fps frame ([details](#extra-packs-as-you-approach-lighter-frames-at-high-density)) |
| **Timed skill countdown** | For a small set of timed skills measured and tested in-game, plus most other skills with both a duration and a real cooldown, covered by rule and untested: draws how much of the cast is left over its skill-bar slot, in one of four looks (arc / bar / number / fade), disappearing at zero. A few skills are left out where a measurement showed the timer on the skill's own object is not the skill's duration. Companion skills (turrets, totems, hydra) are not covered. A few skills whose duration is a buff on you, measured in-game, are covered too, and other buff-only skills are not. In a fight, hits can add a little time to some skills (roughly 0.2 s each in our test) and the countdown rises slightly to match. A skill switched on as a toggle never gets a countdown. Off by default; a cast already running when you turn it on shows as full until the next cast |
| **Satanic Zone Mods** | Pick which of the game's 25 positive / 26 negative World Section mods can roll onto a Satanic Zone; everything is on by default |
| **Satanic Zone: Choose The Zone** | Off by default. **Every zone counts as satanic** makes the game's own "is this a Satanic Zone?" answer yes everywhere. The `satzone` command pins one exact zone (`satzone pin here`, `satzone pin <index>`, `satzone off`). With the switch off and no pin the game rolls its own zone exactly as before. Not yet confirmed in a live game |
| **Auto-prospect** | Off by default. Every item you drag or click into the Prospect Cube's grid is prospected at once by the game's own Prospect, so the 9×6 grid stops being the limit on a batch. Before each prospect the previous prospect's batch of materials goes to your materials tab (a sub-switch, on by default), so only the newest batch stays in the grid; the item you put in, ore included, is prospected, not moved (one exception: a batch material swapped out and dropped straight back in still goes to the tab); anything left in it when the game saves is lost ([details](#auto-prospect)) |
| **Craft from the stash** | Off by default. At the game's own Crafting Cube, a recipe also counts the materials and socketables in your shared stash's Materials and Socketable tabs, so a recipe the stash covers is no longer greyed out; the game greys a recipe exactly as before, on the bag and those two tabs together. When you craft, only what your bag is short of leaves the stash - onto your bag's stack of it, into a new bag stack, or into the Cube's own grid when the bag has no room - and the game uses it up as it would from the bag; the stash is saved right after. Other stash tabs are never touched, and a move that cannot be confirmed refuses the craft instead ([details](#craft-from-the-stash)) |
| **Move all into the stash** | Mods → Quality of Life, off by default. With the stash open, click the **Move All** button, with the look of the backpack's Sort button, in its row just left of it and under the Extra tab above, or press F4, and every item on the backpack tab you are looking at moves into the stash tab you are looking at, one at a time, by the game's own move for each item. When the tab fills up, the rest stay in your backpack and never spill onto another stash tab or page. A stackable joins a stack of its kind with room for it (up to 999), or starts a new stack on the same tab; on the Socketable tab a socketable joins the one stack of its kind, and a new kind stays in your backpack ([details](#move-all-into-the-stash)) |
| **Gems of Incarnation** | Loot → Gems of Incarnation. Off by default. Every Gem of Incarnation that drops is Mythic, with 4 or 5 mods, rolled by the game itself - and with a filter, with the mods you ticked; every mod on every Gem of Incarnation shows the highest value its best tier can roll. Two switches and a mod filter, nothing written to your save ([details](#gems-of-incarnation)) |
| **Boss soul pieces** | Loot → Boss soul pieces, off by default (plugin command `soulpiece 1` / `soulpiece 0`, `soulpiece status`). Monsters in an act's zones sometimes drop a Piece of that act's boss's Soul (Gurag's in Act 1, the Grim Reaper's in Act 2, and so on), a little more often than a Gem of Incarnation. Right-click a piece in your bag and confirm, and you are taken straight to that act's boss lair for a fresh fight, even if you beat the boss before; no portal opens. In your bag a piece looks like a Gem of Incarnation, and pieces of the same boss stack into one cell (never with a real item); using one from a stack uses one piece. Checked in play for Acts 1 and 2 ([details](#boss-soul-pieces)) |
| **Remove Owned Relics** | A relic you already own at 10/10, worn or in the backpack's relic tab, stops dropping: when the game picks it, it picks again, so another relic drops in its place and every other relic keeps its usual odds |
| **Bosses** | Mods → Gameplay, off by default. Every boss that spawns comes as a Rare ("uber") or Ancient ("uber uber") boss, its rarity set just before the game's own rarity setup runs. Measured live (2026-10-02) on one boss, a Karp King spawned from the research console: as an Ancient, from the rarity and the affixes the mod added, it had about 4.7 to 5.7 times its health, about 2.1 times its damage and 6.25 times its experience, and rolled its loot at the ancient rank; an ancient look, more loot and what Rare changes were not observed. Bosses the game already made rare are left alone by design (not yet seen in a live game), and the Monster Rarity sliders still never touch a boss ([details](#bosses-uber-and-uber-uber-bosses)) |
| **Dungeon chest opens early** | Mods → Gameplay, off by default. A switch and a slider from 50 to 95 % (click the value to type it): in a key dungeon, the chest at the end opens once that share of all the dungeon's monsters is dead instead of every last one, counting every monster the dungeon plans when it loads, spawned yet or not (an estimate from its spawners). When 50 or fewer kills are left, a countdown tells you how many: above your character, in chat, or both, as you pick under the switch. Checked in a live game with this build in the Pumpkin Cellar at 50 %: the chest opened with over 100 monsters left, each countdown form showed where picked, and in the second run, after a fix to the label's font, the label above your character held steady; a boss dungeon not checked yet ([details](#dungeon-chest-opens-early)) |
| **Tracker** | The **Tracker tab**, HS Offline Tracker's offline features built into ForgePact (#185). One switch, **Session tracker**, off by default (plugin command `tracker 1` / `tracker 0`, `tracker stat`). While it is on, ForgePact's own plugin counts this session's gold, experience and kills, records Set, Satanic, Angelic, Heroic and Unholy items that drop on the ground, follows your Satanic zone, and files a run when the game closes. The tab shows the totals and rates, the zone, a journal of the drops, run history with run cards, alert settings, a shopping list and an item codex; a sound plays once per recorded drop, and a small always-on-top overlay window shows the counters beside a windowed or borderless game. Your HS Offline Tracker runs, settings, shopping list and sounds are copied once, read-only. It only reads the game. Offline only ([details](#tracker-hs-offline-tracker-built-in)) |
| **Auto-apply** | Saved settings are re-sent every time the game starts |
| **Frame profiler** | Plugin command `frameprof start [seconds]`: measures what the game spends its frames on - frame times, the heaviest events, scripts and built-ins, what ran during each slow frame, CPU per thread - and writes a report to `bp_ipc\perf`; `tools/frameprof_report.py` turns it into a page. Changes nothing in the game; costs nothing until started ([details](#frame-profiler-where-the-games-frame-time-goes)) |
| **Incident reports** | Always on, nothing to switch on. When the game crashes, freezes or drops frames badly, ForgePact saves a report folder under `bp_ipc\reports\` without a notification of any kind (no pop-up, no message box, and no switch for one): which ForgePact hook or mod was running or busy, for a crash what crashed and where (with a small crash dump), how much frame time each mod took (only ForgePact's own code, never the game work its hook wraps), plus your settings and system. Nothing is uploaded. Setup tab → **Incident reports** lists every report ([details](#incident-reports-crash-freeze-and-fps-drop-reports)) |

ForgePact does not write permanent stat changes into your save or modify the game exe
for individual settings. Features are resolved by script/object name and applied in
memory while the offline game is running. Turning a modifier off restores its normal
value for that session.

High multipliers are throttled automatically. Extra spawn markers are queued and created
a few per frame instead of all at once, and creation pauses while the room is at its
heaviest (during a zone load the game briefly passes through 20–30k instances before
settling). Without this, high settings crashed the game on zone entry.

Drops are **not forced**. Every multiplier feeds the game's own dice: an item's
`droprate.base` is a "1 in N" value, so `x5` divides it by five — five times more
likely, still random, still capped by the game's own rules. The vanilla value is stored
on first touch, so moving the slider twice never compounds. `x1` restores vanilla
exactly.

**Mining Ore Multiplier** is a separate quantity control, not a drop-chance multiplier.
It changes the amount of Copper, Iron, Gold, Ruby, Jade or Tarethium ore in a
normal mining reward. It preserves the chosen ore type and is scoped to the
mining call. By design it rewrites only the ore stack's quantity, so mining XP,
gems, prospecting and monster loot are left to the game. It installs its two
native hooks only when raised above x1, and uses the original
reward unchanged if it cannot validate the reward parameters. Checked in play on
2026-09-23: at x10 a 6-ore reward dropped 60. A worn [Miner's Helmet](#miners-helmet)
replaces it with 4×. See [research and test scope](docs/mining-ore-research.md).

**Mining Ore Extra Rolls** is a separate option beside Mining Ore Multiplier on the
Loot tab; the two work independently and multiply when both are on. It sends the
plugin command `miningrolls N` (a whole number from 1 to 10; the plugin refuses
anything above 10). Where the multiplier changes how much ore one stack holds, extra
rolls make the game run its own dig completion again for the node you just finished,
so each extra roll pays the node's ore stacks again and rolls the dig's stat-gated
bonus finds again. Nothing is forced: a bonus find still needs your character's own
find stats, and an extra roll that pays nothing ends the loop for that node.
Character and guild XP happen once per node (measured), and so does mining XP:
checked in play on 2026-10-19, a dig at 1 roll gained 7 mining XP and a dig at 3
rolls 6, each shown as one XP text, so the extra rolls repeat the ore, not the mining
XP. Quest progress is meant to come once per node as well, but a test dig never showed
the game paying it through the calls the plugin holds back, so that is not confirmed:
until a dig shows otherwise it may come once per roll, ten times at 10 rolls. (The
2026-10-02 check could not read mining XP, because its character's mining XP was at
the cap.) The two sliders are independent and multiply: at 3 rolls with the multiplier at 5, a
node pays three sets of stacks, each 5×; a worn Miner's Helmet is built to give each set its 4×
in place of the multiplier, but that combination has not been measured in play. At 1 it installs nothing, and the multiplier on its own
keeps working exactly as before. If the plugin cannot attach what the extra rolls
need, the rolls stay at 1 with one `miningrolls: unavailable` line in the log while
the multiplier keeps working. Checked in play on 2026-10-02 with the release plugin,
set through the panel: at 3 rolls (multiplier at 1) a Copper Vein dropped
three stacks of ore, 14 ore in all, and back at 1 the next Copper Vein dropped one
stack of 3; how much each stack holds still varies from dig to dig. See
[research and test scope](docs/mining-ore-research.md).

In 2.3.0, with extra rolls above 1, a dig that gives mining XP could crash the
game (#222): ForgePact held back the floating XP text in the extra rolls, but the
game goes on to use that text, and the error that followed was passed back to the
game. Since 2.3.1 the extra rolls make their floating XP text as the game expects
and ForgePact removes those extra texts as each roll ends, so the node shows one, as
without the mod, and that one text is the dig's real mining XP. If an extra roll fails anyway, ForgePact stops the
error there instead of passing it back to the game: it stops rolling, leaves the
node dug out (it keeps what the rolls before paid), turns extra rolls off until you
restart the game, and writes one line to `out.txt` that starts `miningrolls: an
extra roll failed` and names the error's type. Setting the slider again that
session then answers `miningrolls: unavailable - ...`; the multiplier keeps
working. The fix was checked in a game session on 2026-10-19: digs at 3 rolls on a
character still gaining mining XP finished without a crash, the extra rolls' texts
were removed and one XP text showed per node. No extra roll failed in that session,
so the failure path is tested outside the game only ([details](docs/mining-ore-research.md)).

Dungeon Keys, Angelic Keys and Relics are also gated a second time: outside their home
zone the game rolls their drop type at zero chance, so the item can never come up no
matter how good its rate is. ForgePact opens that outer roll for those three families
when you raise them — using the monster's **own** key chance as the base, never a fixed
number; Prime Evil parts, which share the relic roll, are skipped. Every other family
(runes, gems, orbs, scrolls, shards, fragments, ruby keys, Prime Evil parts) only scales its
own roll where the game already drops it, so zone rules stay intact.

**Prime Evil Parts (Key of Terror)** are Gurag's Soul, Death's Sigil, Damien's Eye, Anubis'
Ankh, Karp King's Bellybutton, Satan's Horn and their infernal versions. They come from
bosses, so this slider works on bosses only, and it never touches Relics.

Checked in play on 2026-09-26: Karp King was killed through the game's own death path, and
dropped about 0.7 bellybuttons per kill at x1, 3 at x5 and 9 at x35. Above x35 nothing more
changes. Uber bosses (Damien, Reaper, Endrixia, Anubis) dropped no Prime Evil part, even at
x35. The game's uber drop script (`DropUberParts`) makes Souls, Scrolls of Ra and Colosseum
Fragments and reads no drop rate, so the slider cannot scale it. See
[research and test scope](docs/prime-evil-parts-research.md).

### Using the panel

The default **Ember Forge** theme uses the approved forge artwork and a sidebar:
**Overview**, **Character**, **World**, **Loot**, **Mods**, **Setup** and **Help**.
Overview has customizable quick controls; **Find a setting** / Ctrl+K searches
every section, including Mods switches and Theme, and focuses the chosen control.
All 2.0 settings and their on/off switches remain available.
Long pages have a visible scrollbar and support the mouse wheel and keyboard.
The bottom action bar keeps its own space, so it cannot cover the final settings.
Undo has its own row in that bar; long setting names wrap without hiding Apply.

Ledger, Graphite and Sigil remain available in **Setup → Appearance → Theme**,
with their horizontal tabs. Your explicit theme choice is preserved.
![Ember Forge overview](assets/panel/ember-overview.png)

See [Ember integration and source instructions](docs/ember-ui.md). The header shows
whether the game is running and whether your latest setting has saved. **Auto-apply**
and **Apply all now** keep their existing behavior.

The screenshots below are the panel at 1280 wide in the alternative **Ledger** theme,
taken from the test sandbox, which reports the game open without the mod plugin
(hence the warning icon).

![The Modifiers tab](assets/panel/modifiers-1280.png)
**Modifiers**: the character multipliers in four groups (Utility, Offense, Defense & Sustain, Critical Strikes), each slider with its own switch. A fifth group, **Skills** (Projectile Speed, Projectile Amount, Area of Effect), came after this screenshot was taken.

![The World tab](assets/panel/world-1280.png)
**World**: Monster Density, Monster Rarity and Enemy Movement Speed beside the Satanic Zone mods.

![The Loot tab](assets/panel/loot-1280.png)
**Loot**: the drop-rate multipliers, keys included, each with its own switch.

![The Mods tab, Quality of Life](assets/panel/mods-qol-1280.png)
**Mods › Quality of Life**: every mod not tied to a forged item, one card each.

![The Mods tab, Items](assets/panel/mods-items-1280.png)
**Mods › Items**: the Miner's Helmet, the Custom Forge mechanics for items made in the Item Editor, and ForgePact's own items: the flight charms' drop switches and the Mark 1 set.

![The Mods tab, Gameplay](assets/panel/mods-gameplay-1280.png)
**Mods › Gameplay**: the [Bosses](#bosses-uber-and-uber-uber-bosses) setting, which changes how the bosses you meet are made, and [Dungeon chest opens early](#dungeon-chest-opens-early).

Every slider has **− / +** buttons and an editable value. Click the value, or focus
it and press Enter, to type an exact number; Enter applies and Escape cancels.
Saved decimal values are retained after reopening the panel. Disabled Monster
Density shows **off**; enabling it restores the saved multiplier. Search
**Modifiers** or **Loot**, or choose **Modified**, to find changed settings quickly.
These filters never alter your settings. **How it works** expands the full details
for density, rarity, special content and drops.

Setting names now have matching icons: coin stacks for Gold, distinct portals
and towers for special content, different key families, and combat/stat symbols.
Satanic Zone modifiers use the same visual families. Names remain visible; the
icons do not replace descriptions or selection checkmarks. All artwork is
embedded locally and stays sharp at different display scales.

**Mods** groups related switches in cards. The sidebar shows only the five
main sections: Setup, Modifiers, World, Loot and Mods. The Mods page itself
has three sub-tabs at the top, and each mod sits in its own card: **Quality of Life**,
everything that is not tied to a specific forged item (the relic drop pool
filter, orb pickup radius, map reveal, pet quest pickup, auto-prospect, the
toggle marker/guard, the timed skill countdown and Goburin's Head pity), **Items**, the custom
forge mechanics tied to items made in the Item Editor (Headhunter, Tyrant's
Crown, Beacon), the drop switches of ForgePact's own flight charms and the switch of
its Mark 1 item set, and **Gameplay**, which holds the Bosses setting and Dungeon
chest opens early. Quality of
Life opens first; clicking another sub-tab (or
using the arrow keys) switches which set of mods you see, and the panel remembers
the one you last had open until you close it. Map population depends on
Reveal full map; its switch is unavailable while the parent is off. All
settings still use the existing local configuration and game plugin. The
panel adds no UI dependencies.

**Enabled mods**, just under the Apply controls, lists every mod you have
turned on, with its current value, and says how many are on (**Nothing is on**
when none are). Each entry has a **Turn off** button that switches that mod
off exactly as its own control would, and the entry disappears. Settings that
are only options of another mod (map population, the auto-prospect material
move, the gem mod filter) and the Satanic Zone modifier pools are not listed.

Every slider now has its own on/off switch, like Monster Density's. Turning a
slider off keeps the value you set, while the game plays as if the slider were
at its default; its value box reads **off**. Turning it back on sends your
value again, and Apply all leaves a switched-off slider at the default.

**Theme**, in the **Appearance** card at the end of the Setup tab, picks the
panel's colour theme: click it (or press Enter on it) and a short list opens
with a small colour preview of each theme. Your choice is saved with the panel's other settings, so it is still
there the next time you open ForgePact.

The icon pack (the SVG sprite and which setting uses which icon) lives in
`panel/src/icons.js` and is compiled into the panel's page by `npm --prefix panel
run build`, so a packaged panel carries it with no separate file. To export the
69 individual SVGs and an offline preview gallery, run from the ForgePact folder
(after `npm --prefix panel ci`; a relative path resolves against the folder you
run it from):

```powershell
npm --prefix panel run icons -- "C:\path\to\ForgePact-Icon-Pack"
```

Special content is spawned through the game's **own** mechanic: ForgePact multiplies
the `Spawn_<Name>_obj` marker objects and opens the shared `eSt` gate, then the game
places and runs the mechanic itself. Nothing is faked or hand-placed.

**Chaos Tower and Shadow Realm** need one extra step: the game rolls for them once
per run and then latches a flag so they can never appear again. ForgePact clears
that flag right before each zone's markers activate, so every fresh zone gets its
own honest roll.

**Chaos Tower** and **Shadow Realm** are once-per-run mechanics. Their activation code
reads persistent flags (`Controller_obj.shadowRealmSpawned`, the protected
`chaosTowerStarted` / `chaosTowerSpawnZone`), so multiplying the marker alone changes
nothing after the first copy. While either slider is above x1, ForgePact resets those
flags immediately before each marker copy activates; the game's own placement, roll and
object creation then run unchanged. Both also carry a difficulty gate (Shadow Realm
needs the third tier or higher, Chaos Tower the second) — with the slider on, that single
check is satisfied for the duration of the activation call only, so both can appear on
every difficulty. Verified live on 2026-09-03: two markers gave two Shadow Realm portals
and two Chaos Towers in one zone.

### Enemy Movement Speed
**World → Enemy Movement Speed** adds 0-300 % to how fast monsters run at you, which is the
quickest way to shorten Chaos Tower waves. The plugin hooks `PathFindStartPath`, the single
place the game turns an enemy's base speed into path speed
(`moveSpeedCur = moveSpeed × movementSpdMultiplier` → `path_start`), and scales the base speed
only for the duration of that call: the walk animation stays in step, slows and debuffs still
apply on top, and nothing compounds. **Only inside Chaos Tower** (default on) keeps every other
zone vanilla; goblins and online client movement use their own movement code and are not
touched. Command: `enemyspeed <multiplier> [ct|all]` (`enemyspeed 1.5 ct`), `enemyspeed` alone
prints the status with path-start and applied counters.

### Bosses: "uber" and "uber uber" bosses
**Mods › Gameplay → Bosses** picks how the bosses you meet are made: **Normal (the game's
own)**, the default, which changes nothing; **Rare — "uber" boss**; or **Ancient — "uber
uber" boss**. While it is set to Rare or Ancient, every boss that spawns comes at that
rarity, its rarity set just before the game's own setup runs, through the same
`EnemyRaritySettings` hook the Monster Rarity sliders and Tyrant's Crown use. A raised boss
gets the same affix top-up the sliders give a monster they raise: up to two affixes on a
rare, three on an ancient.

- **Left alone:** a boss the game already made champion, rare or ancient keeps its own
  rarity; the monsters, phases and clones a boss creates during its fight keep theirs;
  ordinary monsters are never touched by this setting. The Monster Rarity sliders on the
  World tab still leave every boss alone. The first two are how the setting is built and
  have not come up in a live game yet: every status line captured so far read
  `notRank1=0` and `enemyBorn=0`.
- **With Tyrant's Crown:** the crown is not kept off bosses. With it on, a boss this setting
  raised to Rare can also get the crown's extra affix ([Tyrant's Crown](#tyrants-crown-custom-forge-mechanic)).
- **Measured in a live game (2026-10-02, research build):** a Karp King set to Rare and to
  Ancient, and Damien, Uber Damien and Uber Anubis set to Ancient, each came out at that
  rarity with its extra affixes. On an Ancient Karp King, spawned from the research
  console, the game built a stronger boss from the rarity and the affixes the mod added:
  about 4.7 times its rank-1 health in one session and 5.7 times in another, about 2.1
  times its damage, exactly 6.25 times its experience, and its death handed the drop roll
  rank 4 instead of 1. Those numbers come from that one boss.
- **Not observed:** an ancient look (its name bar and body looked the same), more or better
  loot (one kill at each rank, 10 against 12 items, too few to tell), extra boss gems, runes
  or parts, and what Rare changes on a boss beyond its rarity. Not observed is not "does not
  happen" ([research and test scope](docs/boss-rarity-research.md)).
- **The shipped plugin (2026-10-02, release build `b235c9fd…5c81`):** the panel turned
  the setting to Ancient and back off in a running game, `bossrarity status` followed it
  (`hook=ok`) and the hook installed on both routes. No boss was fought on that build, so
  the raise itself was measured on the research build.
- **Commands:** the panel sends `bossrarity rare`, `bossrarity ancient` or
  `bossrarity off`. `bossrarity status` (or `bossrarity` alone) prints the mode, how many
  bosses were raised and seen, how many were left alone and why, and whether the hook is
  in (`hook=ok`). `hook=table-only` means bosses the game creates through its compiled
  code's direct calls are not raised. If the hook could not be installed at all, choosing
  Rare or Ancient is refused: the plugin answers `bossrarity: refused <mode> hook=failed`
  and the setting stays as it was.

### Dungeon chest opens early
**Mods › Gameplay → Dungeon chest opens early** is a switch and a slider. Off, the default,
changes nothing: a key dungeon's end chest opens the way the game decides. On, the chest
opens once the share of all the dungeon's monsters the slider is set to is dead, instead of
every last one. The slider runs from 50 to 95 % in steps of 5 and rests at 75; click the value
beside it to type an exact whole number. Moving the slider while the switch is off keeps
the value for later and changes nothing in the game.

- **Progress:** the share is of every monster the dungeon plans, counted when the dungeon
  loads, whether it has spawned yet or not: the total is taken from the dungeon's monster
  spawners when the chest is first seen and stays fixed after that, so each kill brings the
  chest one step closer and the countdown only ever goes down. The total is an estimate:
  the monsters already there plus, for each spawner that has not spawned yet, the average
  pack a test dungeon measured (about 5 monsters). Kills count from the moment
  the chest is first seen; turned on halfway through a dungeon, the share applies to what
  is left. The chest never opens later than the game would open it on its own.
- **Countdown:** when 50 or fewer kills are left to go, a countdown tells you how many
  ("Chest: 23 kills to go"). **Where the countdown shows**, the choice under the switch,
  puts it above your character (the default), in chat (a red line the game marks
  "SERVER:", at 50, 40, 30, 20, 10 and each of the last five kills), or both. The choice is
  greyed out while the switch is off and kept for when you turn it on.
- **Only the dungeon's end chest:** what the chest drops, how often and how good it is are
  the game's own; world chests, Colossal and Abyss chests and the boss-room door are never
  touched. Offline single player only, like every mod here.
- **Checked in a live game with this build** (2026-10-04, two Pumpkin Cellar runs at 50 %).
  Kills were counted, the estimated total came out at 642 and 646 monsters,
  and the chest opened with over 100 monsters left in it (in the second run it became
  openable at exactly half, 323 of 646 kills, with 128 monsters alive; the owner opened it
  a few kills later, between 113 and 103 monsters alive). The countdown showed above the character, in chat
  and both, as picked on the panel. In the first run the label above the character
  changed size on two single frames; after a fix to the label's font, the second run's
  label held steady while standing still. With the switch off the chest stayed shut until
  the last monster died, as the game decides ([research and test scope](docs/dungeon-chest-research.md)). Not checked
  yet: a boss dungeon. The estimate's average comes from one Pumpkin Cellar run, so in
  another dungeon the chest may open somewhat sooner or later than the share you set.
- **Commands:** the panel sends `dungeonchest <percent>` (`dungeonchest 75`) and then
  `dungeonchest countdown <head|chat|both>` while the switch is on, the countdown line again
  whenever you change the choice, and `dungeonchest off` when you turn it off.

### Signature drops
Tyrant's Crown (Great Helm) and Headhunter (Heavy Belt) drop only from the game's own
Angelic roll - the one a Blood Pact or dungeon "Angelic item drop chance" effect turns on - and only while
that item's switch (**Mods → Items → Headhunter** / **Tyrant's Crown**) is on. Forging the item in
the Custom Forge turns its mechanic on, as before, but not this drop: with its switch off, a forged
Headhunter or Tyrant's Crown never drops from the game's roll.

How it drops: the game's Angelic roll picks one entry from its own list of Angelic and Unholy
uniques and then rolls that unique's own drop rate. For the length of each roll, ForgePact adds
one entry to that list for each item whose switch is on, and takes it out again as soon as the
roll is over, so between rolls the list is exactly the game's and nothing else that reads it
(merchants, shrines, crafting, the other drop routines) ever sees the extra entry. The game's
picker and the game's die decide. Each added entry stands in through a real Angelic unique of
the same item type, and drops at that unique's rate: Headhunter through **Liquor Holster**, and
Tyrant's Crown through the more common of the Angelic helmets the plugin finds in the game's pool (**Lucifer's
Crown** or **Mask of the Celestial**, whichever has the lower drop-rate number; the switch-on line in the
log names the one chosen). So the item is exactly as rare as its stand-in, and the stand-in keeps
its own share. A hit can fall to the added entry only when the game's roll landed on the stand-in
itself: ForgePact reads which unique the roll looked up for that hit, and only when that is the
stand-in - its item type included, so another unique that happens to share its other numbers
never counts - does the hit go to the signature item, with the added entry's share (one in two
when the game's own list holds the stand-in once). A hit ForgePact cannot identify stays the
game's own drop. When a hit does fall to the added entry, the game itself builds the signature
item and places it where the monster died: one item per hit, in place of what that roll would
otherwise have dropped. The plugin's Custom Forge hook recognises it the same way it recognises
one from `sigdrop`.

Verified in a live session (Live 3, 2026-10-02) on the research build, with the roll's chance
raised so that hits came quickly and 200 entries added per roll so that they fell to the item:
48 of 48 hits that fell to Headhunter's entry (46 with Headhunter alone on, 2 more with both on)
and 11 of 11 that fell to Tyrant's Crown's were built
by the game as that item, one per hit (`ourHits=` and `built=` grew together, `refused=0`), and
with both switches off every hit stayed the game's own and the list was left as it was. Not
observed: a hit at the game's natural chance (about one in several thousand rolls), and the share
the player build's single entry gets, which is arithmetic on that session, not a measurement.
That session ran the build from before the list check's kind gate (the check now refuses, before
converting it, a value that can never be a list handle). The player path hands the check only
the game's list, a ref, and a later live session (Live 4, 2026-10-02) on the gated build measured
that the list is still accepted and that the research scan no longer raises runner errors.
Record: [`docs/angelic-roll-hook-research.md`](docs/angelic-roll-hook-research.md) § "Session 5:
the id on the built item (issue #74)" and § "Session 6: the scan and the runner errors (issue #74)".

ForgePact adds no die of its own for them and does not change the game's Angelic chance. With
both switches off (the default), no entry is added, neither item drops, forged or not, and the
game's roll is left alone. If the plugin cannot find the game's list on your game, the switch
logs one line saying so and the roll stays the game's own (`list=missing` below). The **Angelic /
Unholy Drops** slider never drops them: its pool is the real uniques only.

`sigdrop status`, `sigdrop crown`, `sigdrop belt` and `sigdrop off` stay a test command that
forces every kill to drop the named item (or turns that off); it does not change the normal drop
rate. `sigdrop status` also reports the game's Angelic roll: `gameRolls=` and `gameHits=` (the
game's own rolls and hits), `injected=` (entries added, over all rolls), `ourHits=` (hits that
fell to a signature item), `untyped=` (hits ForgePact could not identify, which stayed the game's
own), `built=`, `crown=` and `belt=` (the signature items the game built), `anomalies=` (rolls
where the added entry did not show in the list, so that roll carried nothing extra, or where the
list had changed by the time the plugin came to take its entry out, so it left the list as it
found it), `list=` (the game's list by name and length; `none` before the first look, `missing`
when it was not found), `gate=`
(which switch is on), and `cdpCalls=` / `detect=` (whether the plugin can see the game's hits).

### Tier (Custom Forge)
A forged item can carry a Tier letter (`tier=1` C … `tier=5` SS in the runtime file; the Item
Editor 2.15.3 offers it under Appearance). It is the letter the tooltip prints and the value loot
filters use.

### Headhunter (Custom Forge mechanic)
Forge any item in the Item Editor with **Mechanic: Headhunter** and switch on **Mods → Items →
Headhunter** in the panel. Killing a **rare or champion** monster then grants its affixes to
you as 20-second buffs, through the game's own on-kill dispatcher and `BuffAdd`:

| monster affix | buff you gain (20 s) |
|---|---|
| Extra Fast | movement speed |
| Berserker, Raging, Enraged, Extra Strong, Punisher, Sharpshooter, Multishot, Burst Shot | attack speed |
| Vampiric, Venomous | life replenish |
| Fire Enchanted, Pyromaniac, Blazing, Meteoric | fire skill damage |
| Lightning Enchanted, Thunder Caller | lightning skill damage |
| Cold Enchanted | cast rate (no cold-damage buff id measured yet) |
| Arcana's Curse, Possessed | arcane skill damage |
| Manaburn | mana replenish + arcane damage |
| Stoneskin, Thick Skin, Magic Resistant, Antimagus | physical + magic damage reduction |
| Shielding, Fearless, Divine, Fallen Angel | defense |
| Colossal, Champion, Commander, Guardian of Hell, Bloating | max life + max mana |
| Stealthy, Time Lapsing, Wasped, Haunted | dodge |
| Treasure Gobbler | magic find |
| Fractal | experience gain |

**Head labels.** Every stolen affix floats above the character's name bar in gold with its
seconds left (`Extra Fast 17s   Vampiric 19s`, three per row), so you can see what you took
without opening the buff bar. The labels are drawn right after the game's own HUD buff row
(`DrawHudBuffs`) and projected through the active camera, so they follow the character at any
resolution. Commands: `hhlabel on|off`, `hhlabeloffset <px>` (height above the head, default
150), `hhlabelmax <n>` (labels kept, default 12, oldest drops first), `hhlabelfont <index|off>`.

Commands: `headhunter on|off|force|status`, `hhdur <seconds>`, `hhmap <affix> <buffId> [v0] [v1]`,
`hhdefault <buffId>|off`. The panel sends `headhunter force` at every game start while the switch
is on; `force` also stands in for the equipped-item check, which is not finished yet.
The same switch gates the Headhunter belt's own drop: only while it is on can the game's Angelic
roll drop one. A forged Headhunter turns the buff mechanic on but not the drop ([Signature drops](#signature-drops)).

### Tyrant's Crown (Custom Forge mechanic)
Forge a helmet in the Item Editor with **Mechanic: Tyrant's Crown** and switch on **Mods →
Items → Tyrant's Crown** in the panel. While it is on, monsters that spawn near you rise from normal to
**rare** with a 30 % chance (they get two affixes), and every rare or champion carries **one more
affix**. Ancients are never touched. Bosses are not excluded: by a reading of our own code
(not observed live), the crown can raise a rank-1 boss to rare and give a rare or champion
boss its extra affix, including a boss the **Bosses** setting raised to Rare.

How: `EnemyRaritySettings(typeId)` runs from `Enemy_Parent_obj` Alarm 4 with the monster as
self, after the spawner decided `enemyRarity` and filled `enemyAffix` / `affixList`, but before
the stats, affix effects and the health bar are built (live-traced 2026-09-05: entry and exit
state identical). ForgePact changes the rarity and the affix flags at its entry, and the game
builds the monster exactly as if it had rolled that way — yellow name, affix labels and affix
behaviour included. Only live-confirmed affix indices are handed out. Live test: 847 monsters,
259 raised, 354 extra affixes, no crash.

**Rare monsters hunt you.** While the crown is on, every rare or champion also uses the Beacon's
hunt rules (see below): a map-sized aggro range, no leash, and it is kept awake inside the
`beaconwake` radius, so rares come for you from across the zone while normal monsters keep the
vanilla rules. Live check 2026-09-05 at the default 15 %: 243 monsters seen, 30 raised to rare,
64 extra affixes.

Commands: `tyrant on|off|force|status`, `tyrantchance <pct>` (normal → rare, default 30),
`tyrantaffix <pct>` (extra affix on rares/champions, default 100). The panel sends `tyrant force`
at every game start while its switch is on. The same switch gates the crown's own drop: only
while it is on can the game's Angelic roll drop one. A forged Tyrant's Crown turns the rare
mechanic on but not the drop ([Signature drops](#signature-drops)).
Research build: `raritytrace <n>` logs entry/exit
state of the next n monsters.

### Beacon (Custom Forge mechanic)
Forge an amulet in the Item Editor with **Mechanic: Beacon** and switch on **World → Beacon**
in the panel. While it is on, **every monster on the map hunts you** the moment it spawns, and
none of them turns back.

How: an idle monster runs `PathFindScanTick` every few frames: `instance_nearest` finds the
player and, if `point_distance` is below the monster's **`distance`** variable (300 px vanilla;
`aggroRange` is a different value), `PathFindTakeTarget(player)` sets the target and
`PathFindAggroBroadcast` wakes the pack. In chase state `PathFindLeashCheck` drops the target
when the monster strays too far from home. ForgePact hands every scanning monster a map-sized
`distance` (and `aggroRange`; the vanilla values are kept in `fp_distance` / `fp_aggroRange` and
restored when the hunt is off) and skips the leash check; the game's own scan, target and pack
code does the rest, so the behaviour is the vanilla one, only without the distance limit.
Verified 2026-09-05 with the crown: 32 rares chasing at once, 65 monsters widened, 14 700 leash
checks skipped, packs following their rare leader through the game's own broadcast.

**Wake radius.** The game freezes every instance outside the players' view boxes each frame
(`ActivateDeactivateProps` from `Controller_obj` Step), and a frozen monster never scans, so on
its own the range change only reaches monsters near the screen. After that call the Beacon
re-activates every monster (and every `Enemy_Creator*` spawner) within `beaconwake` px of the
player (default 4000 ≈ 3-4 screens) and puts the ones beyond back to sleep, so everything inside
the radius keeps hunting. `beaconwake all` keeps the whole map awake (watch the frame rate in
dense zones), `beaconwake off` leaves the game's own freezing alone, `beaconwake creators off`
stops waking spawners.

**How far "hunts you" reaches.** The game steps monsters from `Controller_obj` through
`EnemyStepHandleNew` and its `monsterHandleArray`, and monsters beyond roughly 1500 px never get
an AI tick even while active (measured: zero scans from farther away, with or without the freeze
pass). So hunted monsters come for you from anywhere inside that update zone (about 1.5 screens,
far beyond the vanilla 300 px) and keep coming once they have you; monsters still farther out
wait until they enter the zone. Forcing their AI tick from the plugin (`beaconfarstep on`,
experimental) crashed the game on zone entry and ships off; `beaconwake every <n>` (default 6)
runs the game's freeze pass every n frames while a hunt is on.

**Spawn as if approached (experimental, off).** The spawner's periodic check (decompiled) calls
`distance_to_object(Player_obj)` and spawns its pack (`alarm[2]`) below 1050 px. `beaconspawn on`
makes that builtin answer 0 to every awake spawner; live it produced no extra packs in the tested
zone (those spawners had already spent their pack at zone load), so it ships off by default.

Commands: `beacon on|off|force|status`, `beaconrange <px>` (default 1000000 = whole map),
`beaconmode all|rare` (rare: only rares and champions hunt you), `beaconwake <px>|all|off`,
`beaconwake creators on|off`, `beaconspawn on|off`. The panel sends `beacon force` at every game
start while its switch is on. Research build: `aggrotrace <n>` logs the target events (take / set /
broadcast) and the scan variables of each monster type, `spawntrace <n>` samples the spawner
checks, `creatorprobe` counts awake spawners.

### Custom Forge identity: name, special affix, description
A forged item's sidecar line can carry three identity extras next to its stats; the Item
Editor (Item Forge → Identity) writes them and the plugin applies them when the item's
struct is created:

| extra | where the game shows it | how it is applied |
|---|---|---|
| `name=` | the tooltip title | written over `itemInfoStruct["28"]` after the game localized it; the magic prefix/suffix fields `["5"]`/`["4"]` are blanked so the item is shown under exactly that name |
| `affix=` | gold rows above the stat list (up to 3 lines) | the struct is tagged `fp_affix`; hooks on `DrawInventoryItemV2` / `DrawInventoryStatsNew` draw the rows in front of the first real stat row and return the added height, so the stats, lore and the box move down with it (see below) |
| `lore=` | the italic description under the stats | private localization key in `itemInfoStruct["29"]` |

**Base stats for the Item Editor.** While the Custom Forge hooks are active the plugin also records
the finished `itemStatStruct` of every item the game builds (keyed by `itemTimeStamp`) and writes
`bp_ipc\itemstats.json` at most once every two seconds. The Item Editor reads it to list an owned
item's exact stats — rolled affixes included — as editable base rows in the Item Forge; without
the file it falls back to its own tooltip model (base rows only) and says so.

Headhunter items without an `affix=` show the built-in line *Steals the affixes of slain
rare monsters for 20s*.

How the affix rows fit in: `DrawInventoryItemV2(x, y, scale, item, …)` draws the whole
inventory tooltip and calls `DrawInventoryStatsNew(x, y, item, statId, label, format, style,
…)` once for every known stat. That helper draws a row only when the item has the stat and
returns the row height (30) or 0, and the caller adds the return value to its y cursor. The
plugin draws its rows at `y`, hands the game `y + rows·30` for its own row, and returns both
heights, so nothing overlaps and the box grows by exactly the rows added.

### Satanic Zone Mods
**World → Satanic Zone Mods** lists every World Section modifier Hero Siege can put on a
Satanic Zone — 25 positive (buffs) and 26 negative (debuffs), names and descriptions from
the game's own data. Everything starts enabled; deselecting one keeps the plugin from
letting a future zone roll it, while the game still rolls the rest itself — nothing is
forced. Positive mods keep a minimum of 3 enabled, negative mods a minimum of 2, since a
Satanic Zone still needs a pool to draw from. Plugin command: `satmods <buff|debuff> <csv
of disabled ids>`.

Click anywhere on a modifier card to enable or disable it. Checked green cards are
positive modifiers; checked rose cards are negative modifiers. Search by name or
effect, or use **All mods / Enabled / Disabled** to narrow the lists. The counters
always show the entire enabled pool, including modifiers hidden by a filter.
At the minimum, enable a replacement before removing another modifier; the panel
explains this next to each list. **Enable all** restores a whole column, including
filtered-out entries. **Restore defaults** enables both pools and leaves every
other ForgePact setting alone. Changes save automatically; existing selections
are retained when reopening the panel. Pending saves lock further pool edits,
and a failed save reads back the stored selections and displays an error.

The lists scroll independently, stack on narrow screens, and support Tab/Space
keyboard selection. These controls change only the eligible pool, not the number
of modifiers that the game rolls.

No single game routine could be pinned down as "the roll" (see the research doc), so this
does not hook one: a poll running every 15 frames off the plugin's existing frame callback
watches `Controller_obj.satanicZoneBuff`/`satanicZoneDebuff` and, the instant either array's
content changes, swaps out any id you disabled for a random still-enabled one — live-tested
correcting a disabled id within one poll tick, leaving every enabled id untouched.

The buff/debuff table lives in [`hs-game-sdk/curated/satanic_zone.json`](../hs-game-sdk/curated/satanic_zone.json)
(hand-verified game knowledge, not extracted from the binary) and is shared with the rest
of the toolkit through the generated `hs_game_sdk` bindings — see
[`tools/generate_satanic_zone_sdk.py`](../tools/generate_satanic_zone_sdk.py). Full method
and live findings are in
[`docs/satanic-zone-mods-research.md`](docs/satanic-zone-mods-research.md).

### Satanic Zone: choose the zone

**World → Satanic Zone** (under the mods card) decides which zone the game treats as
satanic. Its one switch is off by default, and with it off and no zone pinned nothing
changes: the game rolls its own zone exactly as before. While on, the switch is an entry
in **Enabled mods** with a **Turn off** button, like any other mod.

- **Every zone counts as satanic** (`satzone everywhere 1` / `satzone everywhere 0`):
  the game's own "is this a Satanic Zone?" answer becomes yes wherever you are, without
  touching which zone is resolved. Not yet confirmed in a live game: in town it changed
  nothing visible, and a real zone where a kill can drop a relic has not been tested.
- **Pin one exact zone** (command only): `satzone pin here` pins the zone you are
  standing in, `satzone pin <index>` pins a zone by its room index, `satzone off`
  releases it, and `satzone stat` prints what is pinned and how many writes and refusals
  there have been. The game re-rolls its own zone during play, so the plugin re-asserts
  a pin about four times a second. The zone the game keeps is a protected value; the
  plugin reads it with the game's own `GPV` and writes it with the game's own `SPV`,
  reading the key from the live game, so nothing is hardcoded.

Measured live 2026-10-04 (research build): the game asks `LoadSatanicZone` about 150
times a second with the resolved zone's room index, that value can be written and the
write sticks until the game's next roll, and with the zone pinned, entering it put the
zone's satanic buffs and debuffs on the character (seen in play). Two things are not
watched yet: a relic drop in a satanic zone, and the Every zone switch's effect in play.
The world map's red marker is a separate layer this switch does not drive — see
[`docs/satanic-zone-mods-research.md`](docs/satanic-zone-mods-research.md) "Live 4".

## Remove owned relics from drop pool

Mods tab → Quality of Life. While it is on, a relic you already own at 10/10 no longer
drops. That covers relics worn in a relic slot and relics kept in the backpack's relic
tab. When the game picks one for a relic drop, it picks again, so another relic drops
in its place.

Whether a relic drops at all is untouched. Every relic you can still level keeps the
same odds as without the mod: the game picks among them exactly as it always does,
only without the ones you have maxed. If every relic that can drop is already at
10/10, the filter stands down, since there is nothing left to drop instead. Turning
the toggle off restores vanilla behaviour for the session.

**How it works.**
- Every relic the game drops comes from a draw the game repeats while the relic it
  drew is a quest relic (`GetRelicQuest`). That includes ordinary kills and both
  Satanic zone kill rewards. ForgePact answers "quest relic" for your 10/10 relics as
  well, so the game's own draw skips them.
- Before 2.1.0 the filter changed each maxed relic's drop rate instead, and the relic
  pick never reads that value. Its log said `holding back`, and the relic still
  dropped (#125).
- Now and then the game drops a copy of one of your equipped relics, to help you level
  it. It never copies one that is already at 10/10.

The panel sends `relicfilter 1`, which only **arms** the mod. The `GetRelicQuest` hook
goes in later, once a player instance exists. Installing a hook during character
selection stalled the runner for about a minute (measured 2026-09-09), so the plugin
defers it to its frame callback. That is why the mod applies a moment after you are
in-game rather than at launch.

The plugin reports what it is doing in `<game>\bin\bp_ipc\out.txt`:

```
relicfilter -> ON (armed, applies once you are in-game)
relicfilter: hook installed -> ON (GetRelicQuest, native detour)
relicfilter: scan found 1 maxed relics (ids 140)
relicfilter: equipped slots mplr=1 slots=18 ... relics=12:140@10 ... stopped=none
relicfilter: relic tab key=1 profile=0 online=no grid=156 cells=156 nodes=14 strings=14 ... maxed=none stopped=none
relicfilter: skipped maxed relic 140, the game picks again (1 since armed)
```

`out.txt` no longer keeps every session forever. Once it passes 2 MB, the plugin
rotates it to `out.prev.txt` the next time the game starts (never mid-session) and
replaces any older `out.prev.txt`. Old logs no longer pile up, and the previous log is
never lost. The log still grows during a session, so one long session can make either
file larger than 2 MB. **If you're attaching a log to a bug report, attach both
`out.txt` and `out.prev.txt`.** The session you actually want may be the one that was
just rotated into the `.prev` file, for example when the game crashed and you
relaunched before sending the report.

| Line | What it means |
| --- | --- |
| `hook installed -> ON (GetRelicQuest, native detour)` | The hook is in and can act |
| `hook installed -> FAILED (...)` | The filter cannot act on this game build. The reason is in the brackets |
| `scan found N maxed relics (ids ...)` | Printed once when the filter arms: the relics it will skip. The two lines after it say what the equipped slots and the relic tab held, and `stopped=none` means each was read in full |
| `scan did not run (no player yet)` | No character was found when the filter armed |
| `skipped maxed relic N, the game picks again (K since armed)` | Working: the game drew relic N and drew again. The first 20 are listed one by one, then every 100th |
| `every droppable relic is maxed, filter stands down (nothing left to drop instead)` | Every relic that can drop is at 10/10, so the filter lets the game's pick through |

`relicfilter status` prints the hook's state and how many maxed relics were skipped
since the filter was armed. A session with relic drops and no `skipped` line can mean
you own no relic at 10/10, or that none of your maxed relics came up. The arm lines
and `relicfilter status` tell those apart.

`tests/test_relic_filter_behavior.py` runs the real hook through the game's own draw
against every line in this table.

### Known limitation — The Abyss
`Spawn_Abyss_obj` is **not** supported. It is the only mechanic in its family that
sets `discoverable = true`, which puts it behind a two-stage discover-then-activate
gate. The mechanic can be made to run, but it still declines to place its objects for
a reason we have not identified. Details and every ruled-out hypothesis are in
[`docs/S10-special-content-notes.md`](docs/S10-special-content-notes.md).

## Auto-prospect

Mods tab → Quality of Life → **Auto-prospect items put in the Prospect Cube**. Off by
default. The cube's 9×6 prospect grid fills long before a full inventory is through
it; with this on, every item you drag or click into the grid is prospected straight
away by the game's own Prospect, exactly as if you had pressed the button.

- **The previous batch goes to your materials tab.** A Prospect leaves one single-cell
  stack per material type in the grid. With the sub-switch **Move the previous materials
  to your materials tab** (on by default under Auto-prospect; `autoprospect bag 1|0`),
  each new insert first moves the materials the previous prospect made to your materials
  tab - the game's own stack move, the one a click on a material makes - and then
  prospects, so only the newest batch stays in the grid. Only that batch moves: what
  moves is what ForgePact's own last prospect produced, and of that only materials,
  identified by their item type. The item you put in is prospected and not
  moved, ore included, and a material you put in the grid yourself stays - with one
  exception, not seen yet: a batch material you swap an item onto and drop straight
  back in is still part of the batch, so it goes to the tab instead. After the
  cube is reopened, Auto-prospect is turned off and on, something is taken out of the
  grid, or the grid changes without an insert landing, ForgePact forgets the batch and
  the next prospect moves nothing. A material with no stack in the materials tab yet
  (the first of its kind) takes the route the game's own click takes for it: the game's
  preferred grid for the item, then a place into it - measured landing in the main bag,
  not the materials tab. A material
  the game will not take stays in the grid, and the reason is logged once each:
  `autoprospect: no-preferred-grid - …` (the game named no grid for a new type),
  `not-placed` (the place was not confirmed), `not-added` (the stack add was not
  confirmed) or `move-failed` (the move could not be made or checked; the line
  names the step that failed); a refusal has not been observed yet (a full bag or
  materials tab was not tested). A material is
  cleared from the grid only after the game reports the move succeeded; if one leaves
  the grid without that (`vanished`), or the grid cannot show it gone after it
  (`cell-kept`), the move turns itself off for the session and says so. With the
  sub-switch off, materials stay in the grid as after a normal Prospect.
- With fewer than 6 free cells, auto-prospect holds back and leaves the item in the
  grid; the first time in a session it writes
  `autoprospect: grid-full - holding back - N free cells, needs 6; empty some of the grid`
  to `bp_ipc\out.txt`.
- **Anything still in the prospect grid when the game saves is lost.** The game
  itself does not keep that grid across a save (measured with an unmodded grid: items
  left there were gone after a save and a relaunch). With auto-prospect on, the newest
  batch of materials sits in the grid, so empty it before you leave the cube.
- ForgePact runs the game's Prospect, and its stack move, at a moment the game did not
  choose. The Prospect was tested with junk items; the move to the materials tab is
  being re-tested on this build (an earlier build also moved an inserted ore back to
  the tab unprospected). Prospecting an ore only has a chance of giving materials - the
  game's own Prospect, pressed by hand with the mod off, used an ore up and gave nothing
  on the same call that gave materials before - so an ore that vanishes with nothing in
  its place is the game, not the mod. Back up `%LOCALAPPDATA%\Hero_Siege` first.
- It says what it did. If the hook it needs cannot see the game's own inserts, it turns
  itself off with an `autoprospect: hook TABLE-ONLY -> OFF` line; otherwise
  `autoprospect: hook installed -> ON`, and `autoprospect: first prospect - …` once the
  first item has turned into materials, and `autoprospect: first move to bag - …` once
  the first batch has gone to the materials tab. If a Prospect it runs leaves the grid unchanged,
  it says that once too: `autoprospect: the Prospect ran but the grid did not change - …`
  (or `… could not be read afterwards - …` when it could not check).

How it works, and the research that proved ForgePact can run the Prospect itself, is in
[`docs/prospect-window-research.md`](docs/prospect-window-research.md) (§ Stage B; the
move to the materials tab in § Stage C; first-of-its-kind materials and the ore finding
in § Stage D).

## Restart zone at any time

Mods tab → Quality of Life → **Restart zone at any time**. Off by default.

The pause menu's Restart normally refuses while the game counts you as in
combat, and only works once you have been out of combat for a few seconds.
With this on it works straight away. ForgePact does not restart anything
itself: while the mouse is on Restart, it changes the one value the game
uses to grey the button out, inside the game's own call for the button under
the cursor, and the game's own Restart does the rest. The game sets that
value again every frame, so in combat the button still looks greyed until
the cursor is on it, and moving the mouse away puts the wait back.

- **Mouse only.** Keyboard navigation does not reach the pause menu's
  buttons, and a controller has not been tried.
- **Enemies nearby.** A restart while enemies are alive and attacking is
  accepted as the player's choice; the game's own Restart handles it.
- `restartanytime stat` prints `written=` (frames the in-combat wait was lifted),
  `passed=` (Restart was already allowed), `otherNode=` (another button had
  the cursor), `unreadable=` (the button's value could not be read, so
  nothing was written) and `hook=`.

How the value was found, over three research rounds, is in
[`docs/restart-always-available-research.md`](docs/restart-always-available-research.md).

## Craft from the stash

Mods tab → Quality of Life → **Craft from the stash**. Off by default.

The Crafting Cube counts only what is in your bag, so a recipe stays greyed
out while what it needs sits in your shared stash. With this on, a recipe also
counts what the stash's **Materials** and **Socketable** tabs hold, and the
game greys a recipe exactly as it does today, on the bag and those two tabs
together. ForgePact does not craft anything itself:

- **At the craft**, only the amount your bag is short of moves out of those
  tabs, by the game's own routines: onto your bag's stack of it, into a new
  stack in the bag, or into the Cube's own grid when the bag has no room. The
  game then uses it up exactly as it would from the bag. A shortfall that
  spans several stash stacks empties whole stacks first.
- **The stash is saved** right after the craft, the way closing the stash
  saves it. Your character is saved by the game as usual.
- **Never a source:** the ordinary stash tabs, the guild stash and the Unique
  tab.
- **Refused, not guessed.** If a move cannot be confirmed on both sides, or a
  recipe's amounts cannot be read, the craft is refused and the log says
  `refused`. If the game's craft did not use up exactly what it needed, the
  mod turns itself off until the game is restarted (`consume mismatch`), and
  so does a move that could not be put back (`off for this session`).
- Each craft that moved something writes one line to the log naming the
  units, the material, the tab, where they went and whether the stash was
  saved, for example `craftmats: moved 2 class=15 b=1 from socketable to
  bag-stack; saved=yes`.

How the game counts, consumes and saves was measured over several research
rounds, in
[`docs/crafting-materials-research.md`](docs/crafting-materials-research.md);
its `## Ship design` describes this mod and what has not been observed live.

## Move all into the stash

Mods tab → Quality of Life → **Move all into the stash**. Off by default.

With the stash open, click the **Move All** button - it sits in the
backpack's **Sort** button's row, just left of it, under the last-but-one
**Extra** tab above it, as **Sort Tab** sits under the last, and looks like
the backpack's **Sort Tab** button, while the switch is on - or press
**F4**, and every
item on the backpack tab you are looking at moves into the stash tab you are
looking at, one item at a time,
top-left first, row by row. Each item goes by the game's own move for it -
the same routines a Ctrl + left click runs, called in the same order - so it
lands exactly as a hand move would have put it, and the stash is saved when
you close it, as after a hand move. ForgePact writes nothing into the stash
itself.

- **When the tab fills up**, the first items that fit move and the rest stay
  in your backpack. They never spill onto another stash tab or page: an item
  is only ever handed to the tab on show, and only after that tab has been
  read to have room for it. The log names each item that stayed and why
  (`no room on the shown tab`).
- **Which tabs.** Any Personal or Shared stash page, from the backpack page
  on show. The **Materials** tab, from a backpack page or from the
  backpack's Materials view. Anything the tab does not take (the Materials
  tab takes only materials) stays in your backpack.
- **Stacks.** A stack in the stash holds up to 999, and the Materials tab
  (like a stash page) can hold several stacks of one kind. A stackable item -
  a material, a key - joins a stack of its kind that still has room for its
  whole count, the way the game's own Ctrl + left click does; when every
  stack of its kind is too full to take it, or the tab has none, it starts a
  new stack in a free cell of the same tab. It is never split between two
  stacks, and with no free cell it stays in your backpack (`no room on the
  shown tab`).
- **The Socketable tab**, from the backpack's Socket view only. That tab
  holds one stack per kind: a socketable whose kind is already on the tab
  joins that stack, whatever its count, and one whose stack is full stays in
  your backpack (`its stack on the shown tab is full`) - the tab never gets a
  second stack of a kind. A kind the tab does not have yet stays in your
  backpack (`a new kind stays in the bag`), because which empty slot of the
  tab takes which kind has not been worked out. The game itself refuses
  jewels and Gems of Incarnation on that tab, and they stay too.
- **Not supported yet:** the Unique tab, and the backpack's Key, Tarot and
  Relic views. The button and F4 there move nothing, and the log says
  `refused`. A stackable item whose stack on a Shared page cannot be
  identified stays in your backpack too.
- **Refused, not guessed.** If a move cannot be confirmed afterwards - the
  item not where the game said it put it, or still in your backpack as well,
  or the stash tab on show changed - the run stops, ForgePact takes the item
  back out of the stash tab when it can, and the mod turns itself off until
  the game is restarted (`off for this session`); the panel then shows
  `off (this session)` beside the switch.
- **The button** is there only while the switch is on and the stash is open
  with the backpack's Sort button showing. It sits in the Sort button's row,
  just left of **Sort**: its left and right edges are those of the
  last-but-one **Extra** tab of the backpack's tab row above it, as **Sort
  Tab**'s are the last one's, and its top and bottom are the Sort button's.
  Its width follows that tab. The mod reads that tab's place from the game
  each time the button is made or checked; if the tab cannot be read, the
  button takes the same column worked out from the Sort button's own place
  and size, by how the tab row sits above Sort (measured at one interface
  scale only). It looks like the backpack's **Sort Tab**
  button, drawn with that button's own sprite and scale and with its **Move All** label centred inside it: the
  mod copies onto it, from the Sort button itself each time, the Sort button's
  sprite and scale and the 13 settings whose copy in a research session drew
  the label centred like the Sort button's (Live 5). Five of those settings
  hold the Sort button's own place and the box the game lights up under the
  mouse, so they are moved onto the Move All button's own place and size as
  they are copied, and the button lights up where it is drawn rather than
  over Sort (checked in play on 2026-10-08 at 2560x1440 fullscreen and at
  1920x1080 windowed, `docs/stash-move-research.md` § Live 8 and Live 9
  results; fullscreen 1920x1080 not tried). Otherwise each is written as the
  Sort button has it - a number, a true/false, a text or an asset - and read
  back; one that reads as anything else is not written and counts as not
  read, and the log names the first setting that did not read back the same.
  Checked in play (ForgePact #131, `docs/stash-move-research.md` § Live 6
  results): all 16 copied settings reading back as the Sort button's, and the
  label centred like Sort's, on the first opening and again after the stash
  was closed and reopened. Its place under the **Extra** tab was checked in
  play too (`docs/stash-move-research.md` § Live 7 results): on the first
  opening and again after a close and reopen, its left and right edges
  equalled that tab's and its top and bottom the Sort button's, with
  `button_ref=tab`, at one interface scale only (2560x1440); the fallback from
  the Sort button's own box (`button_ref=grid`) was not seen in play. A
  moment after it appears the mod checks
  where and how the game drew it and moves it once if needed; the log says
  where it ended up, once a session (`stashmoveall: button - placed in the
  column of the Extra tab above it, box ...`, or `stashmoveall: button -
  placed ... off the column of the Extra tab above it` if the game draws it
  somewhere else), and
  says so once on a line of its own if it does not have that column's size or
  if a copied setting did not read back as the Sort button's, naming the first
  that did not (`stashmoveall: button - its size ... is not the Extra tab
  column's ...`, `... it did not take the Sort button's look (textFont differs;
  15/16 members the same) ...`). If the tab cannot be read the log says so
  once (`... the Extra tab above it did not read, so its column is worked out
  from the Sort button's box`), and if no place can be worked out at all it
  sits beside Sort as before and the log says so once, when it first happens
  (`... sits beside Sort by the old rule`). The button and F4 still work
  either way. The bare `stashmoveall` line carries what it read
  (`button_place=`, `button_box=`, `button_look=`, `button_size=`,
  `button_ref=`, `button_tab=`, `button_look_same=`): `button_ref=tab` means
  the box was taken from the Extra tab read from the game, and `button_tab=`
  gives that tab's box (left, top, right, bottom); `button_ref=grid` means the
  tab could not be read and the column was worked out from the Sort button's
  box, with `button_tab=none`; `button_ref=sort` is the old place beside Sort.
  `button_look_same=16/16` counts the copied settings that read
  back as the Sort button's (`none` before the button is made). Turning the
  switch off takes it
  away at once, and closing the stash closes it with the window. Turned on
  while the stash is already open, the button may only appear after you
  click a stash tab; F4 does not need the button. A click on
  it does exactly what F4 does, once per click. If the button cannot be
  shown, the log says so once (`stashmoveall: button - ...`) and F4 keeps
  working.
- The button and F4 do something only while the switch is on, the game is
  the window in front and the stash is open, and never with Alt, Ctrl or
  Shift held - so Alt + F4 still only closes the game.
- Each press writes one line per item and a summary to the log, for example
  `stashmoveall: moved 5 of 7 from bag tab 0 to stash tab 1; skipped 2`.
  Tools can run the same move with the `stashmoveall run` command, or move
  one item with `stashmove <fingerprint>`.

How the game's own move was measured, over six research sessions, is in
[`docs/stash-move-research.md`](docs/stash-move-research.md); its
`## Ship design` describes this mod and what has not been observed in play.

## Pet collects relics

Mods → Quality of Life → **Pet collects relics** (plugin command `petrelic 1` /
`petrelic 0`, issue #124). Off by default, and a switch of its own, separate
from Pet collects quest items.

The game's own pet never takes relics (its pickup leaves the relic class out),
and nothing picks a relic up when you walk over it, so a dropped relic waits
for your click. With this on, while your pet is out it walks to the relics
lying on screen and picks them up for you, one at a time, through `PickupLoot`,
the pickup script the game's own pet and your own click both call. Each pickup
raises the relic you own by one level, exactly as picking it up by hand does
(a relic you do not own yet goes into the relic tab).

- **10/10 relics are left alone.** Whether a relic can be picked up depends on
  the copy you already own, in the relic tab or equipped: a dropped relic is
  always level 1. The plugin reads the levels of the relics you own through
  `hs-game-sdk` (the same scans Remove owned relics uses, but it works with
  that switch off), refreshes them about once a second and straight after
  every pickup, and never sends the pet to a relic you own at 10/10. It reads
  them again just before each pickup. A read that could not see the whole
  relic tab and every equipped slot does not count: the pet then fetches
  nothing rather than guess. With a 10/10 relic and a lower one on the ground
  the pet takes the lower one; with only 10/10 relics on screen it stays idle.
- **One fetch at a time.** With Pet collects quest items on as well, both
  share the one pet: whichever picked a target first walks it, and the other
  waits until that walk ends.
- **When the game says no.** A pickup the game turns down destroys nothing:
  the relic stays on the ground, and the pet holds it back for a while and
  goes for the next one, the way Pet collects quest items does. The pickup
  script leaves removing the picked-up relic from the ground to its caller,
  and it can answer "done" without raising anything, so the plugin removes
  the relic itself only once it sees your relic's level go up by one (or the
  relic newly in your relic tab); a pickup that raised nothing leaves the
  relic where it is.
- **What it did.** `petrelic 0` turns it off and prints one `petrelic stat:`
  line: relics collected, candidates skipped (maxed, not a relic, inactive),
  pickups refused with the last reason, pickups that answered "done" and left
  the relic on the ground, ground relics the plugin removed,
  lost targets and travel timeouts, how many are held back, the maxed relic
  ids it last read, the route and whether the pet is travelling. The research
  build (`build.bat dev`) adds `petrelic stat` (the same line without turning
  it off), `petrelic census` (one line per ground relic on screen: its id, your
  owned level, maxed or not), `petrelic route a|b` (try `PickupRelic` directly
  instead of `PickupLoot`) and `petrelic trace 1|0` (logs every `PickupLoot`
  call, your own clicks included).

Checked in a live game on 2026-10-02 (the collect on the research build, the
panel switch on the player build); a relic the game itself drops, collected by
the pet, is not observed yet. The pickup call, what the game's code was read
to do, what was measured and what is not established yet:
[`docs/pet-relic-collector-research.md`](docs/pet-relic-collector-research.md).

## Gems of Incarnation

Loot → **Gems of Incarnation**, the card before Boss soul pieces: **Mythic Gems of
Incarnation** and **Max-roll Gems of Incarnation**, and under them
**Filter...**, the mod filter. Both switches are off by default; the filter
starts with every mod.

A Gem of Incarnation goes into the Incarnation tree's sockets. The game rolls
most of them Superior with one or two mods; 1 in 50 comes out Mythic, with 4 or
5.

- **Mythic Gems of Incarnation.** Every gem that drops is Mythic. The game
  still rolls it: ForgePact hands it a seed the game has already rolled Mythic
  for the same kind of drop, so the drop is an ordinary Mythic gem. Gems you
  own keep their seed. The seeds are found by having the game roll sample gems,
  once per game version, a few milliseconds per frame (most of it at the main
  menu, under a minute); they are kept in
  `%LOCALAPPDATA%\Hero_Siege\forgepact_gem_tables.json`. A gem that drops
  before the seeds for its kind of drop are ready keeps the game's roll, and
  the log says so once.
- **Filter...** lists all 36 mods a Gem of Incarnation can roll, in six
  groups: Attack, Skills, Elemental skills, Defense, Life & mana, Loot. Tick
  the ones you want and press **Save filter**: every Mythic gem that drops then
  carries as many of the ticked mods as any Mythic gem the game rolled for
  that drop does - tick Increased Attack Speed and Increased Magic Find, and
  the gems have both. Tick many, and each gem has as many of them as fit in its
  4-5 mods. The rarest mod, +All Skills, is on under 1 in 100 Mythic gems, so
  gems filtered for it often repeat the same few rolls. Everything ticked means
  no filter, and saving with nothing ticked is refused. The filter works with
  Mythic Gems of Incarnation on. The list is drawn like the World tab's Satanic
  Zone Mods: a search (by a mod's name or its group) and an **All mods** /
  **Enabled** / **Disabled** filter, which only show and hide rows - **Tick
  all**, **Untick all**, a group's **all** / **none** and **Save filter** still
  act on every mod, shown or not. Until you press **Save filter**, the row says
  **Unsaved changes** while the ticks differ from the saved filter; closing and
  reopening the list discards the change.
- **Max-roll Gems of Incarnation.** Each mod on a gem has a tier, and the tier
  sets its range. Every mod on every gem - new, owned, in the Vault - shows its
  best tier's top value, and its range reads as that tier's (in the ALT view
  too). A skill grant keeps its skill. Nothing is saved: switch it off, and a
  gem shows its own rolls again the next time the game loads it.
- **The loot filter** does not look at Gems of Incarnation at all (the game
  checks only the Uncut Jewels among socketables), so it cannot hide them. With
  both switches on there is nothing left worth hiding.

How the game rolls these gems, measured on 14,521 of them, and what the mod
changes: [`docs/incarnation-gems-research.md`](docs/incarnation-gems-research.md).

## Boss soul pieces

Loot → **Boss soul pieces**, the card after Gems of Incarnation (plugin
command `soulpiece 1|0`, `soulpiece status` for its state). Off by default.

With this on, an ordinary monster killed in a zone of an act sometimes drops a
**Piece of <boss>'s Soul** for that act's boss: Gurag in Act 1, the Grim Reaper
in Act 2, Anubis in Act 3, Damien in Act 4, the Karp King in Act 5, Satan in
Act 6, Mevius in Act 7, Odin in Act 8 and Cthulhu in Act 9. Only Gurag and the
Grim Reaper have been met this way; for Acts 3 to 9 the name comes from each
lair's look, and the lair itself brings out whatever boss it always does.

- **Using a piece.** Right-click it in your bag and confirm, the way you use an
  Edible PAS Logo. You are taken straight to that act's boss lair
  (`Act_01_Boss` for Gurag, `Act_02_Boss` for the Grim Reaper, and so on) and
  the piece is used up. No portal opens. It works from a town or any zone of an
  act. Inside a boss lair, an uber realm, or a room that belongs to no act, the
  use is refused and you keep the piece.
- **A fresh fight every time.** Just before the move, ForgePact makes the game
  forget the lair's saved state, so the boss comes out again, even if you beat
  it before. Anything else the game kept for that lair may go with it (loot
  left on its floor, for instance; not tested). Whether beating a boss again
  this way counts again for quests or act completion is not known yet;
  ForgePact changes neither.
- **How often.** Every time the game rolls a gem drop for a dying monster, the
  piece rolls its own fixed 1 in 7,200 chance (four fifths of the Gem of
  Incarnation's drop-rate denominator, 9,000); how that compares with how
  often a gem actually drops is not measured. The chance is fixed, so
  whatever makes the game roll gems more often (more monsters from Monster Density, a
  monster's own gem chance, a change to the gem's drop rate) gives more pieces
  too. Bosses, chests and towns drop none, and neither do boss lairs or uber
  realms.
- **In your bag.** A piece shows a Gem of Incarnation's icon in your bag
  (lying on the ground it keeps the plain item's pickup icon, and its tooltip
  shows its name and no icon). Pieces of the same boss stack: a Piece of
  Gurag's Soul you pick up joins the Gurag stack already in your bag, and a
  Piece of the Grim Reaper's Soul starts or joins its own; the bag draws the
  count on the stack, and a stack holds up to 999. A piece never joins a real item.
  Right-click a stack and confirm, and one piece is used: the rest stay in the
  stack, and the last one leaves the cell empty. Stacking happens only while
  the switch is on; pieces picked up with it off take a cell each.
- **Your save.** A stack keeps its count through the game's own save of your
  bag and a reload. The game writes your bag to your save when you close the
  stash or save and exit to the main menu; closing the game does not always
  do it, so close the stash or save to the menu before you stop if you want
  the stacks you just built kept. A piece is the game's own Edible PAS Logo underneath, so a save
  holding pieces needs no new item from ForgePact to load. What a piece shows,
  and what using it does, with ForgePact removed has not been checked.
- **Switching off** stops the drops and the stacking. A piece you already
  have stays in your bag, and while ForgePact is installed its use is refused
  and the piece kept.
- **Checked in play** on 2026-10-12 with a player build from before the
  stacks were added, in Acts 1 and 2: monsters dropped Pieces of Gurag's Soul
  and of the Grim Reaper's Soul, and none with the switch off; a right-click and confirm,
  in a zone or in town, took the character straight into the Act 1 or Act 2
  lair with no portal and used one piece, and was refused with the switch
  off; Gurag came out, was beaten, and came out again on the next piece; the
  Grim Reaper came out in his lair; and a save holding pieces loaded again.
  The gem icon and the stacks were checked on 2026-10-12 in research sessions
  with a test build: pieces of one boss joined one stack on pickup, a piece of
  the other act and a real Edible PAS Logo each kept their own cell, the bag
  drew the stack's count, each use from a stack of three used one piece, and
  a stack of three and one of two were back with their counts after the game
  saved the bag at a stash close and the game was restarted. A player build
  with the stacks was then checked on 2026-10-12 in Acts 1 and 2: two pieces
  of each boss made one stack per act with the gem icon and the count 2, using
  the Gurag stack took the character to the Act 1 lair and left one piece, and
  both stacks were back with their counts after the stash was closed and the
  game restarted. A save was not
  loaded with ForgePact removed. Only the Act 1 and Act 2 lairs were visited;
  how often pieces drop unforced was not counted (the checks forced a drop on
  every gem roll).

`soulpiece status` prints one line: whether the switch is on, the room and its
act, the chance in use, the gem rolls seen, the pieces dropped, the pickups
stacked onto a piece already in the bag, the pieces used and the moves made,
any refusals by reason, and whether the stacking hook is in place. How the game rolls the
gem, uses an item and keeps a room's state, and what was measured:
[`docs/boss-soul-pieces-research.md`](docs/boss-soul-pieces-research.md).

## Menu layout (for tools that drive the menus)

`menulayout` is a read-only command for tools that play through the main menu
and character select for you, such as the toolkit's `hs-drive` helper. It
lists the live instances of a fixed set of menu objects, and the interface
pieces under them, each with its position on the game window, so such a tool
clicks where the game says a button is instead of at a fixed spot. It changes
nothing in the game and has no switch in the panel.

The reply is a header, one row per instance and a footer:

```
menulayout: room=<RoomName> gui=<W>x<H> window=<W>x<H> fullscreen=<0|1> view=<x>,<y>,<w>,<h>
  obj=<ObjectName> id=<id> gui=<x>,<y> win=<cx>,<cy> bbox=<l>,<t>,<r>,<b> visible=<0|1> sprite=<SpriteName|none> ... text=<label>
menulayout: listed=<n> absent=<names or none> capped=<0|1>
```

`win` is the point on the window's client area, computed from the game's own
GUI and window sizes. `menulayout <ObjectName>` lists that one object the
same way.

The listing also covers the town stash and the bag: the windows that show
the bag (among them the stash window), the stash's tab strip and tab
buttons, the bag's tab buttons, the item grids, the split-stack dialog, the
stash drop-down and Socketable container, close buttons, the inventory's
drag object (`UI_Inventory_Drag_obj`), the inventory data holder, and two
objects that live in the room rather than on screen - the stash in town and
the player. For those two `gui=` is a room position and `win=` means
nothing. Where `...` stands in the row above, a row prints whichever of
these the instance carries, in this order: `label`, `name`, `slot`,
`index`, `page`, `selected`, `uiNodeCallstack`, `activationArgs`,
`enabled`, `tabNumber`, `tabType`, `stashTabSelected`, `tabSelected`,
`nodeGridWidth`, `nodeGridHeight`, `gridScale`, `gridName`. An array value
prints as `[a,b,...]` (the first 32 elements, then `,...+N`), a nested array
as `<array>`, a reference, struct or pointer by kind only, as `<ref>`,
`<object>` or `<ptr>`, any other kind as `<kind N>`, and a value that could
not be read as `<read-failed>`. A stash tab button is told apart by its
`tabNumber` (Personal 0, Shared 1-19, Socketable -2, Materials -4, Unique
-5) and a bag sub-tab button by its `uiNodeCallstack`; on the stash window,
`stashTabSelected` is the stash tab on show and `tabSelected` the bag
sub-tab - two different settings
([`docs/stash-bag-layout-research.md`](docs/stash-bag-layout-research.md)
§ Decision).

Each item grid's row is followed by one row per filled cell:

```
  cell=<x>,<y> grid=<grid id> fp=<item fingerprint|none> o=none
```

`fp` is the key the game files the item under. A cell holds no count, so
`o` is always `none`; an item that covers several cells prints one row per
cell. A grid with more than 200 filled cells prints the first 200, row by
row, and its own row carries `cellcap=1`. Cell rows do not count toward the
200-row limit on instances.

It also covers the skill bar and the talent screen: the bar
(`UI_Hud_Talent_obj`), the talent screen and its buttons, the sub-talent
buttons and panel, the allocate button and the talent tree's node parent.
After the stash list, those rows print `talentId` when the instance carries
it - the talent buttons, the sub-skill buttons and the sub-talent panel do
(the other six candidate fields showed on no row in the skill research's
second session and were dropped). The bar's row is followed by one row per
skill slot:

```
  slot=<row>,<i> talent=<talentId|none> gui=<x>,<y> win=<cx>,<cy>
```

one for each entry of the bar's two slot rows, with the talent id bound
there and where that slot's button is drawn (`none` for a field the entry
does not carry). A slot row the bar does not have prints
`slot=<row>,* absent`, and an empty one `slot=<row>,* empty`. What these
fields turned out to mean is in
[`docs/skill-actions-research.md`](docs/skill-actions-research.md) § Decision
(`slotRule`). An older
ForgePact answers `command unavailable in player build: menulayout`. How the positions were measured, and which objects are
the save cards and `PLAY`, is in
[`docs/menu-layout-research.md`](docs/menu-layout-research.md).

## Skill bar and talents (for tools that drive a test session)

Two more commands exist for the toolkit's `hs-drive` helper, so a test session
can read your skills and put a talent point in without anyone at the keyboard.
Neither has a switch in the panel, and nothing in play changes unless a tool
sends one.

- **`skillstate`** reads, and changes nothing. It prints one line per skill bar
  entry, `  slot=<row>,<i> talent=<id> ability=<abilityId> timer=<n>`, ending
  with ` effect=<n>` when the skill has an effect object the skill-timer mod
  knows by name - the number of those objects alive right now, which a tool
  compares before and after a key press. For the toggle skills the toggle
  research measured, one alive means the toggle is on. The count was measured
  moving for Mana Orb, a timed effect rather than a toggle (0 to 1 on a
  press, back to 0 on its own about 13 s later); for the aura Dark Oath it is
  still not measured - the owner reported that no key switches it, only a
  click through the bind/expanded-skills popup; then
  `  global.mySkills=[<id>,...]` (the talents your character has learned),
  and a `  sub=<id> s<NN>=<n> ...` line per skill on the bar (its sub-talent
  nodes, `none` when it has none). A value that cannot be read prints
  `unreadable`. It prints no points left, no talent level and no key: the
  research found no reader for any of them.
- **`talentalloc <talentId>`** puts one point into a talent you have not
  learned yet, and **`talentalloc <talentId> sub <n>`** puts one into the
  `n`th sub-talent node the talent's panel lists. Both open the talent screen
  if it is closed and press the talent's own button the way the game does
  (the game's own handler, so the game checks and records the point itself),
  then report `talentalloc: before=... after=...` and `confirmed` or
  `not confirmed` from your learned talents or that talent's sub-talent line.
  A talent you already have, a talent with no button on the screen, or a
  screen that will not open is refused with nothing pressed. The screen is
  left open for the tool to close.

There is no command to bind a skill to a slot or to reset your talents: the
research could not repeat either by name. How all of this was measured, and
what it does not cover, is in
[`docs/skill-actions-research.md`](docs/skill-actions-research.md).

## Stash and bag (for tools that set up a test session)

Five more commands exist for `hs-drive`, so a test session can put your
character at the town stash, switch its tabs, close it and hand your
character the items a test needs, without anyone at the keyboard. None has
a switch in the panel, and nothing in play changes unless a tool sends one.
Each prints one `<command>: before=... after=...` line from its own re-read,
or a line starting `<command>: refused - ` that says why nothing (or nothing
more) was done.

- **`playerwarp <x> <y>`** sets your character's room position - the tool
  uses the town stash's own position from `menulayout`, 48 below it, then
  presses the interact key to open the stash. It prints
  `playerwarp: before=<x>,<y> after=<x>,<y>`.
- **`stashtab <tabNumber>`** switches the open stash to that tab through
  the tab button's own handler (the one the button holds, called the way
  the research repeated it), and prints
  `stashtab: before=<stashTabSelected> after=<stashTabSelected> handler=<name>`.
  Personal, Shared, Materials and Socketable were repeated by name in the
  research; a tab whose handler is none of those is refused.
- **`bagtab materials|socket`** switches the bag beside the open stash to
  its Materials or Socket tab through that tab's own handler, and prints
  `bagtab: before=<tabSelected> after=<tabSelected> activeNode_before=<id> activeNode_after=<id>`.
  Only those two tabs, and only with the stash open, were measured; any
  other name is refused `route_not_measured`. It changes the tab setting;
  whether the bag's keyboard focus (`activeNode`) follows was not observed.
- **`stashclose`** closes the stash through its close button's own handler,
  which is the route that saves the stash, and prints
  `stashclose: before=listed after=none`.
- **`giveitem bag <fingerprint> <count>`** makes one more copy of an item
  your character already holds (`<fingerprint>` is its key, as a `cell=`
  row prints it) with the game's own item loader - the route the crafting
  materials mod uses to hand a unit back to the bag - and puts it in the
  bag grid the game prefers for it. A stackable copy gets `<count>` units,
  up to the stack it was copied from. It prints `giveitem: key=<new key>
  before=<items> after=<items> o=<count|none>`, counting the items in that
  grid, then `giveitem: confirmed - ...` when the new key is both in your
  item map and in the grid, or `giveitem: not confirmed - ...`. The stash is
  not a destination: `giveitem stash ...` is refused `route_not_measured`.
  A stackable material at count 1 is confirmed placed in the same session
  (verification live 3, V0; not dragged, saved or reloaded, and the session's
  save backup was restored afterward); a non-stackable template (class 18)
  was tried in the same session (V0b) and was refused `give_refused` - the
  verb found no grid it could use in what `GetItemPreferredGrid(1, item)`
  returned, or the call failed - so the non-stackable case is not
  established as working.

There is no command that opens the stash by name (a by-name open ended the
game once in the research, so the tool uses the interact key). Moving items
from the bag into the stash is [Move all into the stash](#move-all-into-the-stash)'s
`stashmoveall run` and `stashmove <fingerprint>`, which need that mod
switched on; nothing moves an item the other way. How each was measured,
and what it does not cover, is in
[`docs/stash-bag-layout-research.md`](docs/stash-bag-layout-research.md).

## Frame profiler (where the game's frame time goes)

`frameprof` measures what the game itself spends its frames on, so a slow
scene can be pinned on the code that makes it slow instead of guessed at. It
changes nothing in the game and costs nothing until you start it. There is no
panel switch: send it with `tools/ipc.ps1` (or anything that writes
`bp_ipc\cmd.txt`) while the game runs.

- **`frameprof start [seconds] [rate]`** samples the game's frame thread for
  `seconds` (1-600, default 30) at `rate` samples a second (20-2000, default
  250). Play normally meanwhile, where the game is slow. It answers
  `frameprof: sampling the frame thread ...`.
- **`frameprof stop`** ends a capture early; **`frameprof stat`** says whether
  one is running and names the last report.

When a capture ends, a short summary appears in `out.txt`: frames per second,
the median and worst frames, how the frame thread's time split between game
code, the graphics driver, the GameMaker runtime, mods and waiting, and the
heaviest events, scripts and built-ins. Three files land in `bp_ipc\perf\`:
`frameprof-<date>-<time>.json` (the full report), `.stacks.txt` (every call
stack with its sample count, in the format flame-graph tools read) and `.txt`
(the summary). `py tools/frameprof_report.py` turns the newest capture into a
page you can open in a browser: the numbers, the heaviest code, the slow frames
and what ran during each, a per-second chart with the monster count, CPU per
thread and a chart of the call stacks.

How it works: a background thread pauses the game's frame thread 250 times a
second for well under a tenth of a millisecond, notes where it is, and lets it
go; the rest of the work happens on another CPU core. The report states what
the pauses cost (under about 2% of the frame thread's time on a quiet PC), and
the profiler slows itself down whenever they add up to more than 3%. Design,
measurements and limits: [`docs/frame-profiler.md`](docs/frame-profiler.md).

## Incident reports (crash, freeze and FPS-drop reports)

When the game crashes, freezes or drops frames badly, ForgePact notices and
saves a report you can attach to a bug report as it is, without a notification:
the reports are listed on the panel's Setup tab. It answers the
questions a bug report about a slow or crashing game needs: which ForgePact
hook the game was inside, which of ForgePact's mods was on or busy at the
time, and how much of each frame ForgePact's own code was taking. It is
always on, in both builds, because a report that is missing because a switch
was off is the one outcome it exists to prevent. It changes nothing in the
game: it puts a name tag around each ForgePact hook as the hook is installed,
and it watches Windows' own exit call to write the clean-shutdown line.
Nothing is uploaded.

What counts as an incident:

- **FPS drop** (`perf`): one frame over 250 ms, or frames 2.5 times slower than
  the usual median for 2 seconds. "Usual" is the median of the last 600 frames
  before the drop. Not reported in the first 5 seconds after a room change
  (loading a zone is slow by design), while the game window is in the
  background or minimised, or more than once every 30 seconds. `incident stat`
  prints the worst frame of the session and, apart from it, the worst frame
  that was actually judged (not loading, not in the background), so you can
  tell a slow load from a slow scene.
- **Freeze** (`freeze`): no frame for 3 seconds. The report is written once
  frames come back (or after 15 seconds if they never do), and a gap that
  ends with a zone change is a load, not a freeze, so loading a zone or a
  character is never reported. A gap that begins in a menu room (the login,
  main menu and character screens) is a load too, such as the save loading
  when you click a character slot, so a hang on those screens leaves no
  freeze report. The report names the ForgePact hook and the
  ForgePact mod the game was inside when the frames stopped, or `none`. When
  the mod's hook had handed over to the game's own work (the game function
  the hook wraps), the mod is marked so, for example `in-mod hudlabels (game
  original)`: the game stopped inside its own code, called from that hook.
  `none` also covers the few ForgePact hooks that cannot be tagged (the
  population hooks; `incident stat` counts them as `untagged`), so `none`
  does not clear ForgePact: it says only that none of the tagged hooks was
  running.
- **Crash** (`crash`): the previous session ended without a clean shutdown.
  On a normal exit the plugin writes a line starting `==== clean shutdown` to
  `out.txt` at the moment the game asks Windows to exit, and again, as a
  fallback, when the plugin is unloaded; a crash or a killed process leaves
  no such line, and the next time the plugin loads it writes the crash report.
  Since 2.3.1 the crash report also says what crashed: as the game dies,
  ForgePact writes down the error code Windows raised, the file it happened in
  (the game, ForgePact's plugin or another DLL) and where in that file,
  whether it was the game's main thread, and which ForgePact hook and mod were
  running at that moment (or `none`). The next load folds that into the report
  (`report.json`'s `trap` entry and its in-hook and in-mod fields), and the
  `CRASH ...` line names the file even without the panel. A game that was
  killed, or that ended itself at once without raising an error, leaves no
  such record: its report says `unknown` for the hook and mod, as before.
  While the panel is open it also reads the game's exit code when the game
  closes, and what Windows recorded about the crash in its Application log
  (the faulting module and offset), and that goes into the same report. If
  another mod file aborts while the game is closing, after ForgePact's clean
  shutdown line (the tracker producer ForgePact shipped through 2.2.x does,
  see the module guide's Known Limitations; 2.3.0 ships none, and **Install
  Mod Plugin** moves that old build out of the game), that is
  noted in `out.txt` and on the panel's card as an exit
  after a clean shutdown, not reported as a crash.

Each report is a folder, `bp_ipc\reports\<date>-<time>_<perf|freeze|crash>\`:
`report.json` (the kind, the time, the plugin, panel and game versions, the
frame summary with the room and monster and instance counts, and the per-mod
table for the last minute and for the episode), the last 500 lines of
`out.txt` and of `out.prev.txt`, your `forgepact.json` settings and the
mods' state, `mods.txt` (every file in `mods\aurie\` and `AurieCore.dll` with
its size, version and SHA-256) and `system.txt` (Windows build, CPU, graphics
card and driver, memory). Every report also holds `yytoolkit-tail.txt` and
`aurie-tail.txt`, the last 500 lines of the game's `bin\YYToolkit.log` and
`bin\aurie.log`; for a crash they are copies taken at the crash, because
both logs start over at every launch (when no copy could be taken, the file
says so in one line). A crash report adds `trap.txt`, ForgePact's record of
what crashed, and `crash.dmp`, a small crash dump (Windows' `MiniDumpNormal`
type): the stack of every thread of
the game and the list of loaded files, which is what a developer needs to see
the function that crashed, and none of the game's other memory. The dump and
the two log copies are taken the moment ForgePact first sees a crash-type
error (an access violation, say), before anything else gets to handle it, and
are staged in `bp_ipc\crashtrap\`, at most once a minute and four times a
session. The next start keeps them in the report only if the game then really
crashed from that error, and deletes them otherwise, so an error the game
survived leaves nothing behind. Errors inside ForgePact's own guarded memory
reads never take one. `incident stat` says whether the dump is ready and how
many were taken this session. Your user folder in every
text file is replaced with `%USERPROFILE%`; `crash.dmp` is binary and is left
as it is, so the paths of the loaded files in it are the real ones. The ten
newest folders are kept, dumps included. A line also lands in
`out.txt`, for example `PERF hitch 412 ms frame | baseline 16.7 | room ... |
top mapreveal 0.3/frame`, `FREEZE 4 s without a frame | in-hook none | in-mod
none`, `CRASH
previous session ended without a clean shutdown | exit 0xC0000005 | module
...` and `incident: report written <folder>`.

Finding them: every report, crash, freeze or FPS drop, is saved without a
notification, with or without the panel: nothing pops up, no message box is
shown, and there is no switch for one. The panel's Setup tab has an
**Incident reports** card: the latest reports of every kind, how the game last
closed, and a button that opens the reports folder. The plugin limits itself to 50 episodes and 10 report
folders a session, at most one folder every 5 minutes.

`incident stat` (send it with `tools/ipc.ps1`) prints what the monitor sees
right now. Its first line starts `incident: frames ` and gives the frames
seen, the median, the worst frame of the session and whether it was judged,
the worst judged frame (a frame the monitor actually judged: not loading,
not in the background), how many judged frames took 250 ms or more, and
whether the game window was found (without it freezes cannot be noticed),
and whether the current room is a menu room (`menu yes|no`).
Then whether the grace period after a room change is active, whether the
game has focus, which hook the frame thread is in, episodes and reports so
far, how many hooks are tagged and how many are not, how many report files
failed to write, and each mod's average and worst milliseconds a frame over
the last minute.

What a mod's time counts: only ForgePact's own code. When a mod's hook calls
the game function it wraps (drawing the HUD, dropping an item, creating a
monster, and the extra drops or monsters a multiplier asks for), the mod's
clock is paused for that call, so the game's own work is never charged to the
mod. Each row is that mod's own time, the `setup` row is the one-time setup
ForgePact does a few seconds after the game starts (loading its settings and
installing its hooks, one slow frame in the main menu, described in `out.txt`
by an `incident: setup` line), and the `frame` row is the frame callback's
own code outside the named mods, so the rows add up to ForgePact's total.

How it works: the game's frame thread only reads the clock and stores numbers
(a few readings a frame); a background thread in the plugin wakes four times a
second, reads only those numbers, and does every comparison and every file
write. It never calls into the game or pauses it. A crash is caught after the
fact rather than inside the crashing process. Each release keeps the plugin's
symbol file (PDB) as a CI artifact, so a maintainer can map the crash offset
in a report to one of ForgePact's functions. Design, decisions and limits:
[`docs/incident-report.md`](docs/incident-report.md).

## Far scenery sleep (lighter frames in busy zones)

Mods → Quality of Life → **Far scenery sleep** (plugin command `farsleep 1|0`,
`farsleep stat` for its state). Off by default.

A Hero Siege zone holds thousands of props - trees, bushes, hay, rocks,
fences - and the game hides the far ones, but hidden is not asleep: the
GameMaker runtime still walks every one of them several times a frame. With
this on, props farther than about 2,300 px from every player are put to sleep
with the runtime's own deactivation and woken again when a player comes within
about 1,700 px, well before they can come into view (both follow the camera's
size). In Act_01_01, with about 4,200 of 6,200 instances asleep, the game's
own work per frame fell from about 56% of a 60 fps frame to about 45%; at
density 5x, in a fight that held the game below 60 fps, it went from 52.5 to
57.3 fps.

- **Only scenery.** Never shrines, dungeon entrances, chests, piles, quest
  objects, traps, walls, blocks or monsters, and never an object whose own
  code runs every frame. Solid props stay awake as far out as the Beacon keeps
  monsters hunting.
- **Where.** Zones only: towns, menus, developer rooms and persistent rooms
  are left alone, and nothing happens until a zone has settled with a player
  in it.
- **Cost.** The work is spread over frames (a few hundred runtime calls a
  frame at most); a teleport wakes the new spot at once. Switching it off
  wakes everything it put to sleep.

Measurements, the rules and what is not known yet:
[`docs/far-sleep-research.md`](docs/far-sleep-research.md).

## Jump through scenery (jump over the props that stop it)

Mods → Quality of Life → **Jump through scenery** (plugin command
`jumpscenery 1|0`, `jumpscenery stat` for its state). Off by default.

A universal jump aimed across a rock, a fence, a cart or another prop does not
move the player at all: in its take-off frame the game checks a line of points
along the jump, and one blocked point stops the whole jump. With this on, the
player's own collision queries during a jump answer "no collision" for the
game's collision family, so the jump crosses, but only when the jump would land
on open ground inside the room. Otherwise the game's own answers stand and the
jump behaves as without the mod.

- **On at launch, hooked once a character is loaded.** With the switch on as
  the game starts, the panel's launch command only arms it; its hooks go in
  once a character is loaded, never at the character screen, where installing
  a hook stalls the game. `jumpscenery stat` ends with `install=`
  (`waiting-for-character`, then `installed`).
- **Aim past the scenery.** A jump goes to the mouse cursor, up to a maximum
  length. Each jump is decided once, at its first blocked query, and its
  landing is checked where it is aimed: the take-off point plus the distance
  to the cursor in the jump's direction (the cursor is read when the jump
  starts). With the cursor on open ground past a rock, the jump carries you
  over it; with the cursor inside the rock, the landing is inside it and the
  jump stays blocked. That point, and the points 16 px before and after it,
  must be inside the room and free of the collision family; if not, the jump
  is refused and stays blocked.
- **The longest jump.** When a jump in the open ends well short of its cursor
  (more than 24 px), that jump's length is your maximum (`cap=`), and a cursor
  farther away than that is checked at the maximum instead. A later jump in
  the open that goes farther replaces it.
- **No practice jump, and zones keep it.** The first jump after loading a
  character is checked at its cursor like any other. If the cursor cannot be
  read, the landing is checked at the length of your last jump in the open,
  and before you have made one, at 175 px (an open-ground jump measured on a
  level 100 character). Changing zone keeps the maximum and the last jump's
  length: the game gives the player a new identity in every zone, and the mod
  no longer forgets what it learned when that happens.
- **Still blocked.** Locked doors (`Lock_obj`) and zone gates
  (`Gate_Parent_obj`) keep the game's answer. A jump the game refuses by a
  route these queries do not cover (one aimed to land inside a carriage, for
  example) stays refused.
- **Only the local player's universal jump.** Not walking, not leap, dash or
  charge skills, and other players in co-op get the game's own answers.
- **Cost.** Five collision builtins and the jump script are hooked once, by
  name, when the switch is on and a character is loaded; while the mod is off
  each hook returns the game's own answer at once.
- **Checked in play** on 2026-10-03 (slot 14, Town of Inoya, switched on in
  game): with the mod off, a jump at a prop did not move the player; with it
  on, the same jump crossed the prop (125 px) and the player never ended
  inside scenery. A jump aimed to land inside a horse carriage did not move
  the player even with the mod on, and no room edge could be reached, so
  neither the landing check nor the room check has been seen working in play;
  both are tested outside the game only.
- **Why 2.2.1 changed it** (#206). Switched on before the game started, 2.2.0
  hooked in at the character screen, and its landing check used the length
  of your last jump in the open rather than where the jump was aimed. In a
  test session on 2026-10-09 every jump at scenery was refused that way, in
  town and outside it, and the first jump after loading and the first after a zone change had
  no length to check at all.
- **2.2.1 checked in play** on 2026-10-10 (slot 14, the 2.2.1 plugin):
  `jumpscenery 1` sent at the character screen, the line the panel's launch
  commands carry, armed it and hooked nothing until the character loaded.
  The first jump after loading crossed the town prop with no practice jump
  (133 px, the cursor 139 px away), and with the mod off the same jump did
  not move. A jump in the open with the cursor 300 px away went 246 px,
  which became the maximum (`cap=246`). After a waypoint into the Outskirts
  of Inoya the mod still had its reach and maximum, and a large tree that
  stopped the jump with the mod off was crossed with it on (198 px, the
  cursor 199 px away). The cursor read in room coordinates through
  `mouse_x`. Not seen in play: a jump checked at the maximum because the
  cursor lay beyond it, and a jump checked without a readable cursor.

`jumpscenery stat` prints the reach and the counters: jumps, `granted=`,
`answered=`, the refusals by reason, `landed-inside=`, `excluded=`, the
maximum (`cap=`), the cursor it reads now (`cursor=`), where the last decided
jump's distance came from (`last-target=`: `cursor`, `cap`, `reach`, `start`)
and the distance it was checked at (`last-check=`), the room size the guard
uses and `install=`. Measurements, the mechanism and what is not known yet:
[`docs/jump-scenery-research.md`](docs/jump-scenery-research.md) § Phase 2
and § Phase 3.

## Loot announcements

Mods → Quality of Life → **Loot announcements** (plugin command `lootann 1|0`,
`lootann stat` for its state). Off by default.

Online, the game announces a great drop in the chat; offline it shows nothing.
With this on, an item of Heroic, Angelic or Unholy rarity that the game drops
on the ground is announced in the in-game chat.

- **Which items.** Heroic, Angelic and Unholy only, read from the item's own
  rarity. Satanic, Mythic and lower, gold, gems, materials and relics are not
  announced.
- **Once per item.** Each item is announced once. An item counts only when
  the game has just made it, so an item you drop from your bag, or drop again
  after picking it up, is not announced. In co-op, an item another player
  drops is made anew on your side, so it can be announced.
- **In the Chaos Tower.** The game keeps a floor's drops off the ground until
  the floor is cleared, so an item that drops there is announced when the
  floor's loot lands at its end (checked in play on 2026-10-23 on a first
  floor with a Heroic item placed there by a development command; the floor's
  own drops were seen held back and landing, none of them an announced
  rarity; an item you drop from your bag on a floor stays
  unannounced by the same rule as above, not yet tried in play).
- **How the line is shown.** A chat line laid out like the game's online
  loot announcement, for example `[22:51] Sorak: found Headhunter`: your
  character's name in orange, the colour that announcement gives the name,
  and "found" with the item's name in the colour it uses for the item's
  rarity, green for Heroic, pale yellow for Angelic and crimson for Unholy.
  A chat line can carry only two colours, one for the part before the colon
  and one for the part after it, which is why "found" takes the item's
  colour. If the game refuses the
  coloured line, the mod shows the old all-red `SERVER: <your character>
  found <item name>` line instead and logs why. It is not the game's own
  online announcement: that one does not run offline, so the mod writes
  this line itself. Like the game's other chat lines, it goes to the general
  channel, so with the game's general chat switched off it may not appear.
  Checked in play on 2026-10-23 (on the research build): a placed Heroic,
  Angelic and Unholy item each got its line with the name in orange and
  "found" and the item's name drawn in exactly its rarity's colour. The red
  fallback line was not seen
  in play (the coloured line was never refused), and neither was a coloured
  line for an item dropped by a kill.
- **The game's online behaviour is untouched.** Nothing is sent over the
  network on purpose, and the switch changes nothing while it is off.
- **On when the game starts.** With the switch already on at launch, the mod
  waits at the character select screen and starts once your character is
  loaded; until then `lootann stat` reads `install=waiting-for-character`.
  Checked in play on 2026-10-08: switched on at character select by command
  (`lootann 1`), it waited, started once the character was loaded, and
  announced a placed Heroic item. The panel's launch-command route was not
  observed live, though it sends the same command string.
- **Checked in play** (2026-10-04, on the research build): a placed Heroic
  and a placed Angelic item were each announced once, a placed Satanic item
  was not; the Heroic item, picked up and dropped from the bag, was not
  announced again; with the switch off a placed Heroic item was not
  announced; about five minutes of kills (215 drops, none of them Heroic or
  better) announced nothing, and with Magic Find raised a drop from a kill
  was announced (which item it was was not recorded). Dropping several items at once and co-op
  were not tried.

`lootann stat` prints whether the switch is on and its counters.

## Always show Chaos Pillar mods

Mods → Quality of Life → **Always show Chaos Pillar mods** (plugin command
`pillartips 1|0`, `pillartips stat` for its state). Off by default.

A Chaos Pillar shows its box of mods (pack size, magic find, experience,
extra loot and the rest) only while your mouse cursor is on it. With this on,
every Chaos Pillar on screen shows its box without being hovered, like a
strongbox in Path of Exile.

- **It is the game's own box.** Each pillar already has its box of mods; the
  game shows it when the cursor reaches the pillar and hides it when the
  cursor leaves. The mod shows it the same way, so the text, translations and
  colours are the game's own.
- **Which pillars.** Every pillar on screen, and a little way past the edge
  of the screen, that you have not activated. A pillar that goes off screen
  hides its box again, so pillars far away cost nothing.
- **Activated pillars.** A pillar you have activated stops showing its box.
  The box can stay up for about half a second after you activate it; then it
  is hidden, and the game usually replaces the pillar with its fight soon
  after.
- **Switching off** returns every pillar to hover-only at once. While off,
  the mod reads and changes nothing.
- **Mouse play only.** Gamepad play is not supported and was not tested.
- **Several boxes** can overlap when pillars stand close together, and a box
  can sit over an open window: they are drawn as the game draws them.
- **Checked in a game session** on 2026-10-11, with mouse play, in the
  Outskirts of Inoya with 35 pillars: with the switch on, a pillar's box
  showed with the cursor away from it and stayed after the cursor passed over
  it; moving away from the pillars hid it; switching off brought back the
  game's hover-only box. A pillar activated through its own dialog read as
  activated within two seconds and its box was hidden, and the game then
  replaced the pillar with its fight, so showing its box on hover again was
  not seen. The mod added about 0.02 ms to a frame.

`pillartips stat` prints whether the switch is on and its counters (pillars
seen, on screen, shown, activated and unreadable, and any writes or pillar
counts it could not make).

## Flight charms (Pocket Elf, Gabriel Wings, Witch's Broomstick)

Mods → Items → **Pocket Elf drops**, **Gabriel Wings drops** and **Witch's
Broomstick drops** (plugin command `flightcharm elf|wings|broom 1|0`,
`flightcharm stat` for the state). All three off by default.

Three charms of ForgePact's own. Each draws its own icon in the bag and on the
ground, and its tooltip shows its name in its rarity's colour and a gold
**Flight** line. Pocket Elf, which has no other stats, shows its **Flight**
line too.

| Charm | Rarity | Size | Also |
| --- | --- | --- | --- |
| Pocket Elf | Satanic | 1 cell | nothing else |
| Gabriel Wings | Angelic | 2x2 cells | 1-12% physical and 1-12% magic damage reduction |
| Witch's Broomstick | Unholy | 1 wide, 5 tall | +10-100% movement speed |

- **Flight.** While one of them sits in your charm slots, you walk through
  rocks, fences, carts, trees, the edge of a ravine and the other scenery that
  stops a walk, and your character is drawn in front of scenery instead of
  disappearing behind it, tree canopies included. A room's colour filter
  (its tint or lighting overlay) still covers you as it does on the ground, so
  in the few rooms that put scenery in front of their filter, that scenery
  stays in front of you. You also walk through monsters instead of being
  held up by them, but they still hit you and you still hit them: only
  bumping into them changes (owner-confirmed in play, 2026-10-13). Walls (zone gates count as walls), locked doors
  and the edge of the map still stop you. A few stone walls are built by the
  game as scenery rather than as walls, such as the town church's, and those
  you would walk through: a game session measured that the church wall is
  scenery, not a wall, but nobody has walked it with a charm on yet.
  Flight's checks start the first time you wear a flight charm in a session,
  within about a second of putting it on; a charm you only carry in your bag
  or stash leaves them off.
- **One flight charm at a time.** The game itself counts only one flight charm
  at a time: wear two and only one of them works, stats included.
- **Taking one off inside a prop.** Nothing moves you on its own. If you take
  the charm off while you stand inside scenery or a monster, flight stays on
  until you have walked out of it, and then ends.
- **Drops.** Each switch lets one charm drop from the game's own rolls: Pocket
  Elf among the unique items a monster drops, Gabriel Wings and
  Witch's Broomstick from the game's Angelic roll (the one a Blood Pact or
  dungeon "Angelic item drop chance" effect turns on). For the length of each
  roll ForgePact adds the charm to the roll's list in place of one real unique
  of the same kind (its stand-in), and a hit on that stand-in goes to the
  charm with the added entry's share; the stand-in keeps its own rate and
  ForgePact adds no die of its own. So the charm is about as rare as one
  particular unique, and no drop chance changes: Gabriel Wings and Witch's
  Broomstick each come as about 1 in 50 of the Angelic roll's drops (the
  same share as Headhunter and Tyrant's Crown). Pocket Elf joins the draw
  the game itself uses for a kill's unique items, which picks from one of
  its unique lists: it stands in for one SS Satanic unique, the rarity and
  tier of Aimbot.exe, on each of the lists that draw can pick from. SS
  uniques are rare. A Pocket Elf has dropped from a kill this way in a
  test where its share was raised 400-fold; how often a kill gives one at
  the normal setting is not measured. It also still joins the game's named
  unique roll (about 1 in 51 to 1 in 222 of that roll's draws), which
  kills seldom run. If the plugin cannot set a roll up safely on
  your game, the switch says why and the roll stays the game's own.
- **You keep what you have.** A charm you already own works, and keeps its
  look and size, whether its switch is on or off. With ForgePact removed it
  loads as a plain Small Charm.
- **Size after a reload.** If a charm's full size no longer fits where it was
  saved (for example after you played without ForgePact, where it is one
  cell, and put it next to other items), it loads at one
  cell in its own place instead of disappearing, and every other item keeps
  its place. It is full size again on the next load where its cells are free.
- **Offline only.** Online and in co-op, flight stays off.

`flightcharm stat` prints the three switches, whether flight is installed and
on, which charms you wear, how many collision answers it changed or kept, how
many icons loaded, the size fixes after a load, and the drop counters.

Checked in three game sessions on a research build of the plugin (2026-10-12
and 2026-10-13), plus the owner's own play check: walking through scenery and stopping at walls, being drawn
over tree canopies in town and in the Outskirts of Inoya, the icons and the
**Flight** line on all three charms, the sizes after a reload, and the drops,
where at the normal one entry per charm Pocket Elf came once in 100 ordinary
unique draws and Witch's Broomstick twice and Gabriel Wings never in 102
Angelic drops, all within what the shares above predict; to see that many
drops, the sessions raised the Angelic roll's chance and called the unique
roll directly, so how often those rolls happen in normal play was not
measured. Walking through monsters came after the first two sessions: the
third tried it on the town's training dummies, but they do not stop you even
without a flight charm, so it showed nothing either way; it did check that
walls still stop a flying walk. Walking through monsters, with monsters still
hitting you and you still hitting them, is owner-confirmed in play,
2026-10-13: the owner played with a Pocket Elf on the research build and
reported it working as intended. That is the owner's report, not a measured
test. A later session (2026-10-21) checked Pocket Elf dropping from kills
through the game's own draw: with its share raised 400-fold and magic find
raised, one Pocket Elf dropped in Hell, among 67 unique items that draw
built.

## Mark 1 set

Mods → Items → **Mark 1 set** (plugin command `mark1set bonus 1|0`) and
**Mark 1 drops** (plugin command `mark1set drops 1|0`), with `mark1set stat`
for the state. Both off by default.

Mark 1 is an item set of ForgePact's own: four Satanic pieces, like the game's
own set pieces, **Mark 1 Helmet**, **Mark 1 Body Armor**, **Mark 1 Boots** and
**Mark 1 Gloves**. Each piece has its own stats, rolled within a range like
any item's, and the set gives more for every piece you wear.

- **The pieces' own stats.** Every piece has Defense and Enhanced Defense.
  The **Helmet** also has All Resistances, All Skills, +35 Vitality and 1 or
  2 sockets; the **Body Armor** Life, All Skills, 125% Faster Hit Recovery
  and 3 or 4 sockets; the **Boots** Life after each Kill and All Resistances;
  the **Gloves** All Skills and +20 All Attributes. A piece's stats are its
  own and count whatever the Mark 1 switches say, and they stay the same
  after saving and loading. A piece you got before the pieces had stats keeps
  being a piece, with every stat at the bottom of its range.
- **The set bonus, by pieces worn.** With 2 pieces: `+500 Defense`. With 3:
  also `+35% to All Resistances` and `Replenish Life 25%`. With all 4: also
  `+1 to Automation` (below), `+5 to All Skills`, `+750 to Life`, `Physical
  Damage Taken Reduced by 20%` and `-50% Movement Speed`. The set bonus works
  only while the **Mark 1 set** switch is on. Your character sheet (the
  talent screen, T) shows the set's Life, Defense and its other lines too,
  as your HUD does; your mercenary and monsters never get the set bonus.
  The character sheet's Mercenary tab shows your mercenary's own numbers,
  without the set bonus or the mana drain.
- **The tooltip.** Each piece's tooltip reads `Satanic Set <type>` under its
  name, shows the piece's own stats, then the set's bonus lines, each lit
  while you wear enough pieces for it and grey otherwise, with what
  Automation does underneath `+1 to Automation` in the game's smaller grey
  description text, then the set's name and its four pieces, the ones you
  wear in green. The piece's sockets are listed under the set. Wherever the
  game shows its own items' roll ranges, each rolled stat line shows its
  range after it in grey, as theirs do, for example
  ` [120-180]`, and the Defense line and the sockets line show the piece's
  own ranges; the fixed lines (Vitality, Faster Hit Recovery, All
  Attributes) show none.
- **Your skills cast themselves.** With all four worn, the skills on your
  skill bar's Q, E, R and Y slots are cast for you. A skill that is not a
  toggle fires the way an item's proc fires a skill: at once, with no cast
  time, and without the game's usual checks before a cast, so holding a
  button yourself, such as the right mouse button, never keeps it from
  firing. Each one fires on its own timer: its cooldown (shortened by your
  Skill Haste) plus its cast time (shortened by your Faster Cast Rate), so a
  skill with no cooldown, such as Shadow Bolt, fires continuously, and when
  two are due at once they go in Q, E, R, Y order. These casts cost no mana,
  so instead **each automated skill drains about 1% of your maximum mana a
  second** while the bonus is on, taken off your mana regeneration: how
  many automated skills your regeneration keeps going depends on how much
  you have, and a drain larger than your regeneration empties your mana, so
  the skills you cast yourself have less to spend. When
  your mana runs out the automated skills keep firing. A skill under automation cannot be cast by
  hand: pressing its key does nothing while the set casts it for you, and
  its icon on the skill bar is drawn grey, the way the game greys a skill
  you cannot use. Each of those slots is also outlined, as Mark A Running
  Toggle Skill outlines a running toggle. A toggle skill is still pressed for
  you, as its key would be, and the game checks it as usual: it is switched
  on and left on, pressed only while it is off, so you cannot switch it off
  while the bonus is active. An aura slot and an empty slot are left alone.
  Because a fired skill skips the game's checks, a skill the game would
  sometimes refuse to cast, such as Mana Orb while its orb is still out,
  can be fired anyway, and they stack: in a test session Mana Orb fired
  this way had 7 orbs out at once.
- **Your jump goes three times as far.** The universal jump always goes three
  times your jump's normal reach, in the direction of your cursor however near
  the cursor is, and passes over rocks, fences, carts and other scenery. It
  lands only where you could walk: when that spot is blocked, it lands on the
  farthest walkable spot along the way that is still past your normal reach,
  and when there is none you get your normal jump. It never crosses a zone gate
  or a locked door. Your normal reach is learned from your own jumps on open
  ground, the same way Jump through scenery learns it, and shared with it;
  until your first such jump a starting guess is used. While that guess, or a
  reach learned on a character who jumps farther, is longer than your own
  jump, a jump can stop short of the spot it checked, somewhere along the way
  that was not checked; one jump on open ground with the cursor far away
  teaches your real reach.
- **In exchange, you walk at half speed** (`-50% Movement Speed`). The set halves your walk through
  your movement speed, so while the bonus is on, what else reads your
  movement speed, such as the character sheet, can show the changed value
  too.
- **A cast still slows you.** Casting a skill slows your walk for about a
  second, as it does without the set, and the set does not remove that. The
  slowdown comes on top of the half speed.
- **Its own art.** Each piece shows its own icon in the bag and on the
  ground from the moment you have one, whatever the Mark 1 switches say: a
  piece loaded from your save, one that drops and one placed for a test
  alike. If its art cannot load, a piece looks like the base item it is built
  on. A piece put on the ground within about a second of your character
  loading can show a missing-sprite icon there.
- **Getting the pieces.** Switch on **Mark 1 drops** (Mods → Items, off by
  default, apart from the set's own switch). The pieces then join the draw
  the game itself uses for a monster's unique items: when a kill drops
  loot, the game picks one of its unique lists and may draw a unique from
  it. Each piece stands in for one of the game's SS Satanic uniques of its
  kind on each of the lists that draw can pick from; only when the game has no SS item of a piece's kind
  does it stand in for a lower one. So the pieces drop from kills
  (seen in Hell). SS uniques are rare, and how often a kill gives a piece at the
  normal setting is not measured. The pieces also still join the
  game's named unique roll, which kills seldom run, and the
  game's own Heroic roll, the one that runs when you open a vault from your
  bag (and, as far as is known, for one Chaos Tower NPC), each about as
  likely as any single Heroic unique that roll can give. A dropped piece
  shows its own art on the ground and in the bag. If the game holds no
  fitting item of a piece's kind on a roll, that piece cannot drop from it
  (`mark1set stat` shows it as `none`); the other pieces still can. With the
  switch off every roll is the game's own. The pieces are **SS tier**, so a
  loot filter that shows SS items shows them.

`mark1set stat` prints the switch, whether you wear the full set and where
each piece was found, the casts it pressed, the skips, the casts that landed
and the times each of the four slots was passed over or rested, the jumps it
lengthened or left alone and the reach it used, how many of the pieces' icons
loaded, how many set displays it drew in the pieces' tooltips, and how many
movement-speed answers it halved. The tooltip counts are for tooltips you
hover on screen only. The game draws a tooltip once when you start hovering
and then shows a copy of it for as long as you stay, so: `tip-armed=` the
tooltips drawn for a piece (one per hover), `tip=` the set displays drawn in
them, and of those tooltips `typeline=` the ones whose line under the name it
changed to `Satanic Set <type>` and `typeline-miss=` the ones where it did
not; `tip-cached=` the frames the game showed its own copy instead of
drawing again; and `typeline-hook=` whether the hook that changes that line
is in (`in`), could not go in (`failed`), or has not been tried yet
(`not-tried`). A second line, beginning `mark1set bonus:`, shows the set
bonus (how many pieces you wear, which bonus lines are lit and how often they
were applied), the automation's priority (which slots hold a skill with no
cooldown, how often it held back a button you held, how often it kept a key
from casting an automated skill), the description's font, the icons drawn
grey, and the pieces dressed with their rolls. A third line,
beginning `mark1set drops:`, shows the drops: the switch, how many Heroic
rolls, named unique rolls and kill draws it saw and added the pieces to,
each piece's drops from each, and the game's item each piece stands in for on
each.

The set was checked in play on a research build of the plugin (2026-10-19):
the pieces, their art in the bag, on the ground and on the worn body armour,
the full-set read, the outlines and the jump all worked. In that session, with
every slot pressed at once, Shadow Bolt was cast 20 times and Heavenly Fire
beside it not once, which is why one skill is pressed at a time.
A second session (2026-10-20) checked the earlier rule, the skills taking
turns, on that same bar: in about 32
seconds with no key pressed, Shadow Bolt was cast 31 times, Heavenly Fire 30
and Healing Zone 3, each counted in `mark1set stat` as it landed. The same
session measured the walk with the set on at half its normal step, and a
cast's slowdown coming on top of that: while a cast slows you, you walk at
about a third of your normal speed. An earlier session found no way to lift
the cast slowdown. A later session (2026-10-21) checked the drops from
kills: with the pieces' share raised 400-fold and magic find raised, kills
in Hell dropped all four pieces through the game's own draw (2 Helmets, 4
Body Armors, 1 Boots and 1 Gloves among 67 unique items that draw built),
and the ones seen on the ground were labelled SS. A piece dropping from a vault has not been seen in play
yet.

The set display in the tooltip, the `Satanic Set <type>` line and the art
showing from the moment you have a piece came after those sessions and were
checked in two more (2026-10-21). The pieces showed their own art with every
Mark 1 switch off, on the ground, in the bag and worn, and again after
saving and loading the character. Each piece's tooltip read `Satanic Set
<type>` and showed the set on the ground, in the bag and worn: the names of
the pieces worn in green, `+1 to Automation` lit only with all four worn and
the set's switch on, and every line inside the tooltip. `mark1set stat`
counted one drawn tooltip per hover and the game's copy for every frame
after it.

The pieces' stats, the set bonus, the priority order, the casting through a
held button, the lock on casting an automated skill by hand and the grey
icons came from the owner's playtest (2026-10-22). A session later that day
on a research build checked that a skill fired the way an item's proc fires
one is cast at the skill's own level, the grey icons in the game's own dark
look and the 20% lower maximum mana with three automated skills, and found
the roll ranges missing from the pieces' lines, which they now show. A
second session that day checked these settings together on a research
build: each rolled line's range in grey, and the Defense and sockets lines'
own ranges; the set's bonus lines lit with 2, 3 and 4 pieces worn; the
set's values added to your stats as the game reports them (with all four
worn your maximum life on the HUD went from 4901 to 5651); half speed; the
skills firing in Q, E, R, Y order; Shadow Bolt, which has no cooldown,
fired 20 times in 10 seconds against 21 casts from holding its key; the
skills kept firing while the right mouse button was held, and the right
button's own skill kept casting (16 times in 8 seconds); pressing an
automated skill's key cast nothing, where with the lock switched off for
the test the same key cast 9 times; and the grey icons, back to normal when
the set's switch went off. Those counts are the times the set fired a
skill, not casts seen landing in the game. That build cut your maximum
mana by 20% per automated skill, the cost then; the mana drain replaced
it.

A third session (2026-10-23), on a research build carrying the mana drain,
checked the drain at 1%: with two automated skills your mana
regeneration fell by about 1.5% of your maximum mana a second (each
skill's 1% came off the game's mana replenish stat, which the game turned
into about three-quarters of 1% a second), and a drain larger than your
regeneration does empty your mana rather than stopping at zero. That
session also measured how much mana the game takes for each point the drain
removes, and this version scales the drain by it, aiming at about 1% of your
maximum mana a second per automated skill. It checked
the character sheet too: with all four worn it showed the set's Life,
Defense and Physical Damage Taken Reduced, the same numbers the game's own
stat calls return for you, while your mercenary and summons got none of
the set bonus and no monster asked for it. It also found the sheet's Mercenary tab showing the
bonus and the drain on your mercenary's numbers; this version leaves that
tab with the mercenary's own numbers.

A fourth session (2026-10-23), on the build with that change, checked it:
the Mercenary tab showed your mercenary's own numbers with nothing of the
set added, and going back to your own tab showed the set's Life again.
With all four worn and the switch on, each of four times a monster hit
you the game asked for your Physical Damage Taken Reduced, which the set
answers with its 20% added (the session read the ask, not the number the
game got back), and once, not at a hit, for your Defense. Not checked in
play yet: whether the set's Defense and Physical Damage Taken Reduced make
a hit do less damage (your life stayed full), how soon the HUD shows a
lower maximum after you take a piece off, and whether every fired skill
casts.

A fifth session (2026-10-23), on this version's drain, measured it inside
the game: on the test character, with two automated skills, each one took about 1.1% of your
maximum mana a second at about 144 frames a second, and a little less,
about 0.96%, with the game running at 60 frames a second, because the game
gives mana back in slightly fewer steps a second at the lower frame rate.

## Goburin's Head pity

Mods → Quality of Life → **Goburin's Head pity** (plugin command
`gambapity <1-200>` / `gambapity off`, `gambapity status` for its state). Off by
default.

In the game, Goburin's Head, the one-of-a-kind charm the slot machine can give,
is pure luck. With this on, ForgePact guarantees it after a number of machine
explosions you choose.

- **The slider.** From 1 to 200 (default 10), the number of slot machine
  explosions without a head; click the value to type it. The explosion that
  reaches that number drops Goburin's Head at the machine, and the count
  starts over. The slider keeps its number while the switch is off, but
  nothing counts then.
- **One head per explosion.** An explosion drops at most one head. If the
  game drops the charm itself at that explosion, ForgePact adds none.
- **A head of the game's own resets the count.** Whenever ForgePact sees the
  game drop Goburin's Head at an explosion, at any count, the count starts
  over.
- **The count carries over** between machines and between sessions. It is
  kept in `forgepact_gamba_pity.json`, next to the panel's settings in
  `%LOCALAPPDATA%\Hero_Siege`. Spins and the machine's payouts don't change
  it; only explosions do. Checked in play on 2026-10-10
  (`forgepact-v2.2.1-hotfix-live-2`): a count of 7 was still 7 after the
  game was quit and relaunched, read back by the launch's own `gambapity`
  command.
- **What is not seen.** A charm the game drops later than about a second
  after the explosion, or farther from the machine, would not be seen, and
  that explosion could then give two. With **Sleep loot your filter hides**
  on, a charm your filter hides would not be seen either.
- **Checked in play** (2026-10-06, on the player build): with the number at
  2, spinning changed nothing, the first machine to explode dropped nothing
  and was counted, and the second dropped exactly one Goburin's Head at the
  machine and the count started over. Across five natural machine explosions
  in three test sessions, the
  game never dropped the head on its own, so **a head the game drops on its
  own, and the reset that follows, have not been observed** in a live game
  yet.

`gambapity status` (or bare `gambapity`) prints whether the switch is on, the
count, your number and its counters; `gambapity off` turns it off and keeps the
count. The research build's `gambaprobe` explosion watch is not in the player
build.

## Extra packs as you approach (lighter frames at high density)

Mods → Quality of Life → **Extra packs as you approach** (plugin command
`densityroll 1|0`, `densityroll <px>` for a reach between 1,500 and 20,000 px,
`densityroll stat` for its state). Off by default, and it only matters with
Monster Density above 1x.

Monster Density works by copying every spawner in a zone: at 5x each one gets
four copies. Without this switch all of them are made within the first seconds
in the zone, and each one then keeps a timer in the game that asks, over and
over, whether a player has come near - about 1,500 spawners in Act_01_01 at 5x.
With it on, a copy is made only when a player comes within about 3,000 px of
where it belongs; until then it waits in ForgePact's own list and costs the
game nothing. A spawner releases its pack when a player comes within 1,050 px,
so each copy is in place well before its pack could appear. The idle monsters
that stand in a zone before you arrive come with their spawner too, so a
copy's appear when it is made, still far outside the screen.

- **Measured.** Act_01_01 at 5x, a fresh game, the same spot: with the switch
  on, 120 of 1,260 copies had been made and the rest were waiting; the zone
  held 430 spawners and 460 monsters instead of 1,570 and 939. Within 1,500 px
  of the player the counts were identical (34 spawners, 184 monsters). The
  game's timer pass fell from 8.7% to 2.1% of the frame, and all of the game's
  own work per frame from 84.0% to 69.7% of a 60 fps frame.
- **Moving.** Three teleports of about 4,500 px each, onto ground where
  nothing had been made yet: every copy within reach (200 to 300 each time)
  was there at the first check, 3 to 4 seconds later. Switching the mod off
  there, which makes every copy still waiting, did not change the number of
  spawners within 1,500 px of the player.
- **When it steps aside.** With Reveal full map's **Really spawn every pack on
  arrival (heavy)**, every copy is made at once as before, because that pass
  needs all of them. While the Beacon or Tyrant's Crown has monsters hunting
  you, the reach grows to their wake radius plus 500 px (4,500 px by default;
  the whole zone for a whole-map hunt), so the hunt finds what it would find
  without the switch. A zone you come back to gets its spawners back from the
  game's own zone memory, copies included, exactly as without the switch.
- **Pack markers.** A copy made on approach is not marked as a new pack on the
  map.

How it works and the measurements:
[`docs/population-performance-analysis.md`](docs/population-performance-analysis.md#8-rolling-density-copies-2026-09-28).

**Dense zones and frame time.** Dense zones are handled two ways by default:
**Reveal full map** marks the packs that do not exist yet instead of creating
them, and Monster Density's extra copies of a spawner are created over the
following frames, nearest first. The optional **Really spawn every pack on
arrival (heavy)** sub-toggle, which populates the whole zone early, still lags
at high density: its v3 run at 4x recorded latest scheduled work at 7.694
seconds and a peak frame interval of 232.430ms against a five-second target,
and those counters do not prove every group finished spawning.

The next local candidate shares caller classification within each existing
creation hook. Its production-body fixture reduced 2000 caller-object reads to
1000 per 1000 births, preserving nested enemy-chain behavior. This is a lookup
reduction, not a measured live frame-time improvement. It does not defer native
map objects, reduce density or add hooks to the player build.

The separate `build.bat profile` candidate measures nine map-generation stages
alongside AI/hunt/draw paths. Capture can start before preset-data generation;
the summary retains work before the first frame report. Player builds contain
none of these diagnostic hooks or the recorder. See
[capacity behavior and test scope](docs/population-capacity.md).

## Skill Haste and All Skills

Modifiers → Offense → **Skill Haste** and **All Skills**, beside Faster Cast
Rate (plugin command `statadd skillhaste <points>`, `statadd allskills <levels>`,
and `statadd list` for all three). Both are off by default. Like Faster Cast
Rate, each **adds** to your own total after the game has worked it out, so your
gear and buffs still count underneath.

- **Skill Haste** adds Skill Haste points, the stat your gear shows as "Skill
  Haste Increased by N%". The game runs every skill cooldown down faster by half
  a percent per point: 100 points make a cooldown take 2/3 of its time. The
  game counts **at most 200** in total, where a cooldown takes half its time,
  so the slider stops at 200.
- **All Skills** adds levels to every skill you have put at least one point in,
  like "+N to All Skills" on an item, in whole levels up to 100. A skill with no
  points stays locked.
- **Measured** (a Samurai with 40 Skill Haste from gear, Blade Barrier's 8 s
  cooldown, counted in frames): 392 frames with nothing added; 280 with +100
  and 265 with +120, as the half-percent rule says; 238 with +160, and still 238
  with +200 and +300, because 240 and 340 count as 200.
- **Measured** (the same Samurai, 28 All Skills from gear, For Honor with one
  point; the game describes it as more attack damage and movement speed): its
  buff's two values were 137.8 and 72.5 at level 29, and 228 and 120 with
  **All Skills +19**, at level 48. Both grow with the level, so the +19 reached
  the skill.
- **Two things to know.** Stat Forge's boosts of the same names work on the
  same game functions, so run one or the other, never both at once. And
  levels far above what gear can give (the game's own items reach about +70)
  have not been played through.

The first time the game reads a boosted value, the log says so, for example
`statadd StatSpellHaste: first boosted call 40 -> 140`.

## Skill sliders: Projectile Speed, Projectile Amount and Area of Effect

Modifiers → **Skills** → **Projectile Speed**, **Projectile Amount** and
**Area of Effect** (plugin command `skillslider projspeed <percent>`,
`skillslider projamount <count>`, `skillslider aoesize <points>`, and
`skillslider list` for all three). Each is off by default, with its own switch.
Like Skill Haste, each **adds** to what the game has already worked out for
your skill, after it has counted your gear and buffs.

- **Projectile Speed** (up to +100%): your skills' projectiles fly that much
  faster. The plugin adds to the projectile-speed percent the game reads while
  it sets up your skill, so +50% makes a projectile 1.5 times as fast.
- **Projectile Amount** (up to +5, whole): each cast fires that many more
  projectiles. It adds to the count the game's two shared projectile helpers
  return, for spells and for ranged skills.
- **Area of Effect** (up to +100): adds to your skills' Area of Effect stat.
  **Healing Zone keeps its own size**: it does not take the game's skill
  modifiers and caps its own scale, so the slider does not grow it.
- **Whose casts.** Your own character's, and the repeat a double-cast effect
  makes of them; the plugin decides on each call, from what is casting. Your
  mercenary and the enemies are left exactly as the game made them.
  The sliders are not built to change your basic attack, but that has **not
  been observed** for any of the three (no basic attack was seen in the
  research sessions).
- **An item effect may get the extra projectiles too.** Many casts make a
  second projectile count of 6 alongside the skill's own, which the research
  takes to be an item effect. The plugin cannot tell it from the skill's own
  count, so Projectile Amount raises it as well (6 to 8 at +2).
- **Checked in play** on 2026-10-04 on a White Mage, with a development build
  of this plugin: +2 projectiles turned one Shadow Bolt into three; +50% speed
  took a Shadow Bolt's speed from 2.916667 to 4.375; +50 Area of Effect grew a
  Soul Spurn from 7.5 to 8.0. At the top of each slider, +5 made six bolts,
  +100% doubled the speed and +100 grew the Soul Spurn to 8.5. With the sliders
  back at 0, the speed and the size were the game's own again. A Healing Zone
  at +50 did not grow. The mercenary's calls reached the plugin and were left
  alone; no enemy was seen reaching it. A basic attack was not cast, so its
  being unchanged is by design and not yet seen in play.
- **A Shadow Bolt sometimes makes 2 or 3 bolts on its own.** In the same
  check, single casts with every slider off made 1, 1, 1, 1, 2, 3, 2, 1 bolts,
  so an extra bolt now and then at 0 is the game, not the slider.
- **If the plugin cannot set a slider up** on your game, the slider stays at 0
  and the log says which game function it could not reach, for example
  `skillslider: ReturnExtraSpellProjectiles hook is TABLE-ONLY - the game calls
  it directly, so the bonus could never apply; not armed`.

The first time a boosted value reaches the game, the log says so, for example
`skillslider ReturnExtraSpellProjectiles: first boosted call 1 -> 3`.
`skillslider list` shows each slider's value, whether its hooks went in, and
how many calls it met from you, from a double cast and from anything else.

## Sleep loot your filter hides (lighter frames under hidden loot)

Mods → Quality of Life → **Sleep loot your filter hides** (plugin command
`hiddenloot 1|0`, `hiddenloot stat` for its state, `hiddenloot key <vk>` for
the show key). Off by default.

An item your loot filter hides is still on the ground, invisible, and the game
keeps updating it every frame. With this on, a drop your filter hides is put
to sleep with the runtime's own deactivation at the end of the frame it
dropped in. The mod never decides what to hide: it reads the verdict the
game's own filter just left on the item. Switching it on also puts to sleep
what the filter already hides on the ground; switching it off wakes
everything it put to sleep.

- **Show hidden loot while held.** While the key picked here is held and the
  game window is in front, the slept items wake and are drawn despite the
  filter, so you can see and pick them up; on release they go back to hidden
  and asleep. Left Alt (virtual key 164) by default; None turns the key off.
  The left and right mouse buttons are refused, and generic Alt, Right Alt
  and F10 are not offered.
- **Never touched.** Items the filter shows, gold, and anything in a
  persistent room.
- **What it saved.** In the research session that led to it, 2,736 hidden
  items in one zone made the frame 14.20-18.30 ms awake against
  7.54-7.73 ms asleep: about 2.4-5.6 µs per hidden item per frame.
- **Limits.** Loosening the filter does not reveal slept items (hold the key,
  or switch the mod off); only the verdict at drop time counts; the pet
  ignores slept items as it ignores hidden ones.

Measurements, the mechanism and what is not known yet:
[`docs/hidden-loot-research.md`](docs/hidden-loot-research.md).

## Sell loot your filter hides

Mods → Quality of Life → **Sell loot your filter hides** (plugin command
`autosell 1|0`, `autosell stat` for its state and counters). Off by default.

An item your loot filter hides still drops on the ground, where you never see
it. With this on, such a drop is sold at the end of the frame it dropped in:
the item leaves the ground and you are credited the gold a merchant would pay
for it, through the game's own gold routine, and the sale is written to the
game's gold log, so ForgePact's tracker and the HS Offline Tracker count it as
income. The mod never decides what to sell: it reads the verdict the game's
own filter just left on the item, and whatever the filter hides is sold,
uniques and sets included.

- **Never touched.** Items the filter shows, gold, Gems of Incarnation and
  anything else the filter gives no verdict, and anything in a persistent
  room such as town. An item whose price comes out at nothing, or whose gold
  the game refuses to credit, is left where it fell.
- **Never sold: what a merchant will not buy.** Keys, tarot cards, materials,
  socketables, and relics, the items the game marks "Item cannot be sold",
  are never sold, even when your filter hides them. They stay on the ground
  where they fell, or are put to sleep when **Sleep loot your filter hides**
  is on.
- **No buyback.** A sold item is not added to the merchant's buyback list
  (how the sale is built; not yet looked at in a game session), and the
  merchant window is never opened or used.
- **With Sleep loot your filter hides.** The sale comes first: a hidden drop
  that can be sold is sold, and only one that cannot be sold is put to sleep
  as before.
- **Limits.** Only drops from the moment it is switched on are sold: items
  already on the ground, and items **Sleep loot your filter hides** already
  has asleep, stay where they are. An item you drop from your own bag that
  the filter hides is sold too, outside town. Near the game's offline gold
  cap a sale may add less than its price; the item is still sold. If the game's drop hook could not be fully installed,
  `autosell 1` says so, and drops that pass it by are not sold. On a Chaos
  Tower floor, where the game holds drops until the floor is cleared, whether
  an item is sold when it falls or when the floor's loot lands is not known
  yet.
- **Checked in play.** In game sessions on 2026-10-24, in Act 1 on Hell, a
  ring sold by hand paid exactly the price the switch gives it (57 gold), and
  in about two minutes of kills 81 hidden drops were sold, each paying exactly
  its price; with Sleep loot your filter hides also on, 30 more were sold and
  none was put to sleep; with the switch off nothing was sold. Not seen in
  play yet: a key, tarot card, material, socketable or relic dropping while
  it is on, the merchant's buyback list, stacked items, a Chaos Tower floor
  and co-op.

The mechanism, what it mirrors of the game's own merchant sale and what is
not known yet: [`docs/auto-sell-research.md`](docs/auto-sell-research.md).

## Tracker (HS Offline Tracker, built in)

The **Tracker** tab → **Session tracker** (plugin command `tracker 1|0`,
`tracker stat` for its state). Off by default; with it off, ForgePact tracks
nothing, and a player who never turns it on gets no tracker folder and no
import of HS Offline Tracker's data.

HS Offline Tracker used to be a second program beside ForgePact, with its own
sensor in the game. Its offline features now live in ForgePact (#185), and HS
Offline Tracker itself takes no new features.

- **What it counts.** ForgePact's own plugin counts the gold, experience and
  kills you earn, records each Set, Satanic, Angelic, Heroic and Unholy item
  that drops on the ground (lower rarities are not recorded, and neither is an
  item you drop yourself from the bag), and follows the room you are in and
  your Satanic zone with its buffs and debuffs. It only reads the game and
  changes nothing in it. In two research sessions in October 2026 the
  experience and kills it counted matched what the character's save gained,
  and in the second the gold did too.
- **Session.** The totals and their rates per hour, the drops by rarity, the
  zone, charts of the session and a journal of the recorded drops, newest
  first. The clock can be paused, and **End run** files the run by hand.
- **Runs.** A session is filed as a run when the game closes. Runs lists them,
  each with a run card you can copy.
- **Alerts.** A sound plays once for each recorded drop of a rarity you turn
  on, at its own volume, and, if you turn it on, once when your Satanic zone
  changes. Gear below the lowest grade you pick stays quiet. The bundled
  sounds are HS Offline Tracker's own; you can pick your own sound file for
  any of them. Sounds play from ForgePact's main window, whichever tab is
  open. A panel opened in a browser plays nothing until you click in it once.
- **Overlay.** A small window that stays on top of the game, with your
  counters, the newest drops and a card for a great find. It can open with
  the game, be locked in place, show counters only, and be scaled from 50 to
  200%. It is a solid plate, not see-through (a see-through window did not
  draw through on Windows when we tried it), and it needs the game in
  windowed or borderless mode: a game in exclusive fullscreen draws over it.
  It opens only from ForgePact's own window, not from a browser tab.
- **Shopping list and Item codex.** A list of items you are hunting, which
  always play their alert when one drops, and a book of every named item with
  its drop chance and where to farm it.
- **Your HS Offline Tracker data.** The first time the tracker is on,
  ForgePact copies HS Offline Tracker's runs, settings, shopping list and your
  own alert sounds into its own folder, `%LOCALAPPDATA%\Hero_Siege\tracker\`.
  It copies only what is missing and never writes to HS Offline Tracker's
  files.
- **Not carried over.** The Tracker's online-only parts (mail, purses,
  pickups, magic find), its Game Link installer, and its keys and resources
  counter, which never counted offline. Discord status is built in but
  hidden: it needs a Discord application of ForgePact's own, which this
  release does not have yet.

ForgePact no longer installs HS Offline Tracker's sensor; see
[How to use](#-how-to-use) for what Install does with an old one.

## 🔧 How to use

**Running from source:** Python opens the control panel, but the game also needs
the compiled plugin. In a full toolkit checkout, run `Prepare-Plugin.bat` once
(requires Python and Visual Studio C++ Build Tools). It verifies the pinned
dependencies and builds the player plugin into `modfiles_shipped/`, without
changing your game. Then open `src/forgepact.py` and use **Install Mod Plugin**
with the game closed. A source zip does not include the ignored DLLs; a complete
release zip does.

**Game open** reports the game process, not a confirmed plugin connection. If
the installation is incomplete, a warning appears on every tab with a shortcut
to Setup. **Commands sent** means settings were handed to the plugin's command
file; it does not claim the game has already applied them.

Since 2.3.0 ForgePact installs no **HS Offline Tracker** sensor (`HSOfflineTrackerProducer.dll`): its own [Tracker tab](#tracker-hs-offline-tracker-built-in) counts from inside ForgePact's plugin. Up to 2.2.x ForgePact shipped that sensor, and the build it shipped crashes the game every time it closes. So when **Install Mod Plugin** finds that build in `mods\aurie\` (it decides by the file's hash), it moves it to ForgePact's backup folder, `%LOCALAPPDATA%\Hero_Siege\backup\`, as `HSOfflineTrackerProducer-<hash>-<time>.dll`, never over another file, checks the copy, and says what it moved and why. If the file cannot be moved (HS Offline Tracker still has it open, for example), Install says so and carries on with everything else. Any other sensor, such as HS Offline Tracker 0.1.4's fixed one or a newer one, is left where it is, without a word. Starting the game from ForgePact never moves or replaces a sensor: with the crashing build in place, its launch message says so and points at Install. **Remove Plugin** leaves every sensor where it is.

1. Run `ForgePact.exe` and set the path to your Season 10 `Hero_Siege.exe`.
2. Press **Install Mod Plugin**. ForgePact will back up your exe, copy the mod files into the
   game folder, and patch the exe so it loads Aurie on start.
3. Press **Launch Modded Game**. HS Offline Launcher is built into this button:
   it uses your ForgePact game path, starts Steam if necessary and sets the Steam
   environment before launching. You do not need to install or open a second
   launcher. Play with offline characters; saved modifiers apply through the plugin.

The Setup page keeps the launch result visible, including missing Steam/runtime
files or protection that is still active. It checks for an existing game and
inactive EAC before launch and after waiting for Steam. It never stops EAC or
falls back to launching without those checks. After a successful request, one
startup check reports whether the game process is still running; this is not a
confirmation that every gameplay modifier has applied.

After a Hero Siege update, press **Install Mod Plugin** again before launching. Steam replaces
the patched game exe during updates; ForgePact safely keeps the previous backup and prepares the
new game build.

After a **ForgePact** update, the plugin in your game is still the old one until it is replaced.
ForgePact compares it with the plugin it ships, by reading the file, never by loading it. When
the game's plugin is older, Setup, the status bar and the warning icon say so and point at
**Install Mod Plugin**. **Launch Modded Game** replaces an older plugin itself before the game
starts: only with the game closed, only the plugin file (never YYToolkit, AurieCore or an HS
Offline Tracker sensor), and only when YYToolkit and
AurieCore in the game are already the ones this ForgePact ships. Otherwise it launches as before and asks you to
press **Install Mod Plugin**. Run from source, ForgePact only warns, since a plugin in the game
may be your own build. Starting the game from Steam skips the launch step, so press
**Install Mod Plugin** once after updating.

All gameplay modifiers are **Off by default** for a new player. No manual hook,
command file or DLL copying is required; the two buttons above handle installation
and launch.

### What gets installed
Into the game's `bin` folder:

```
Hero_Siege.exe                   PATCHED IN PLACE by AuriePatcher
Hero_Siege.exe.aurie_backup      your original exe, kept for restore
AurieCore.dll                    Aurie Framework  (AGPL-3.0, modified — see aurie-modified/)
mods/aurie/YYToolkit.dll         YYToolkit        (AGPL-3.0, modified — see yytoolkit-modified/)
mods/aurie/BloodPactPlugin.dll   this project's mod plugin
bp_ipc/                          the panel's command channel (created on first launch)
```

**Your `Hero_Siege.exe` is modified.** The original is saved next to it as
`Hero_Siege.exe.aurie_backup`, and **Remove Plugin** in the panel restores it and
deletes the mod files. It leaves an HS Offline Tracker sensor in `mods\aurie\`, if
there is one, where it is: that file is HS Offline Tracker's, not ForgePact's. Install
on an offline copy of the game, not on the one you play online with.

ForgePact verifies that the backup belongs to the same game build before restoring
it. If a game update has already replaced the exe with a newer clean copy, the old
backup is preserved as `Hero_Siege.exe.aurie_backup.stale-<date>` and the main
backup is refreshed. A missing, patched, or mismatched backup is never restored
over the current exe.

## ⚠️ Offline only — read this

This works **only** with anti-cheat (**EAC**) disabled. It does **not** work on the
normal online Steam client and never will — EAC blocks it by design. This is a
**single-player / offline** tool.

It does **not** include, provide, or explain any anti-cheat bypass, crack, or any way
to obtain the game — you must already have a copy set up for offline play. **Do not
use it online.** Modding online games is against their rules, and the mod will not
load there anyway.

## 📦 Source layout

- `src/forgepact.py` — the control panel's backend (Python; packaged with PyInstaller for
  releases): the local HTTP server, its `/api` routes, the plugin commands, the launcher
  and backups. It serves the built frontend from `panel/dist` (`PANEL_DIST`; the
  `FORGEPACT_PANEL_DIST` environment variable points it elsewhere).
- `panel/` — the control panel's frontend: a Svelte 5 + Vite project (`src/App.svelte`,
  one component per tab under `src/tabs/`, the stylesheet in `src/app.css`). `npm --prefix
  panel run build` writes the static page to `panel/dist/` (not tracked). Its browser
  tests (`npm --prefix panel test`, `run e2e`, `run oracle:replay`) drive the installed
  Microsoft Edge headless through `playwright-core`; nothing downloads a browser.
- `plugin/ModuleMain.cpp` — **the mod plugin** (BloodPactPlugin). This is the active
  implementation: it hooks the GameMaker runtime through YYToolkit and receives the
  panel's commands over `bp_ipc`.
- `yytoolkit-modified/` — a pointer at the modified YYToolkit's real source: the
  patch series in the toolkit hub's `third_party/yytoolkit/`, at the commit the
  shipped DLL was built from. Not the source itself, and not where a change to
  YYToolkit is made.
- `aurie-modified/` — the same for the modified `AurieCore.dll`: its notice
  (`AurieCore-NOTICE.md`) and build record (`AurieCore-BUILD-INFO.json`), pointing at
  the patch series in the toolkit hub's `third_party/aurie/`. `AuriePatcher.exe` stays
  upstream's release binary, unmodified.
- `modfiles_shipped/` — the binaries copied into the game folder.
- `plugin_build/build.bat` — builds the plugin. `build.bat release` produces the shipping
  build (features only); `build.bat dev` produces the development build, which additionally
  carries the diagnostic commands used to investigate the game; `build.bat profile`
  produces `BloodPactPlugin_profile.dll`, a local measuring build: the shipping features
  plus a bounded CPU-timing recorder (see
  [population-capacity.md](docs/population-capacity.md)), never copied into
  `modfiles_shipped` or `dist`. The literal `dev` or `profile` argument is required: those
  are the only special-cased values, so a bare `build.bat` with no argument produces the
  *shipping* build, not a development or profile one.
- `build_release.py` — packages `dist/ForgePact/` (the release zip contents).
- `tools/` — developer helpers, not shipped to players: `ipc.ps1` sends one command to
  the running plugin and prints only its reply, `ghidra/ImportSymbols.java` names the
  stripped game binary in Ghidra from the game's own script table, and beside it
  `ghidra/` holds the read-only reading scripts (decompile to local files, find callers,
  name variable slots; see [`tools/ghidra/README.md`](tools/ghidra/README.md)), `panel_smoke.py`
  starts a packaged `ForgePact.exe` and checks it opens its window and serves the built
  panel, `package_size.py` builds the exe from a git ref or a working tree in a
  temporary directory and prints its size, `itemtruth_memrun.py` launches the game
  to the main menu, queues Item Truth checks and samples the game's private memory from
  outside (with a positive control for the research build), and `frameprof_report.py`
  turns a `frameprof` capture into a summary and a self-contained HTML page.
- `docs/S10-special-content-notes.md` — the Season 10 reverse-engineering log, in our own
  words: object, script and variable names with their indices, the special-content gates
  and what opens each, measured values and crash thresholds, our own commands and hooks,
  and every approach that did not work (written in Turkish).
- `docs/dungeon-key-research.md` — how the two-stage key/relic drop system was found:
  the outer `LoadDrops` chance gate, the per-item `droprate.base` roll, and why keys
  outside their home zone can never drop without opening the outer gate (Turkish).

### Building the plugin

`plugin_build/build.bat` compiles `plugin/ModuleMain.cpp` against three header-only
dependencies:

- **Aurie Framework** headers (`Aurie/shared.hpp`) — expected in
  `plugin_build/include/`, which is not tracked by this repository (the headers are
  upstream's, not ours). Run `py tools/fetch_toolchain.py` before the first build: it
  downloads this and every other pinned header/binary from its upstream commit or
  release and verifies its SHA-256 before writing anything, all-or-nothing (see
  `tools/toolchain-pins.json`). This is also what CI runs (`forgepact-release.yml`).
- **YYToolkit** shared headers (`YYToolkit/YYTK_Shared.hpp`, plus
  `YYTK_Shared_Types.cpp`, which `build.bat` compiles alongside `ModuleMain.cpp`) —
  same place, same tool, same reason.
- **hs-game-sdk** (`hs_game_sdk/hs_game_sdk.hpp`) — the typed Hero Siege object/player/room
  wrappers `ModuleMain.cpp` uses. This one is not yet a submodule of this repository; it
  lives in the
  [hero-siege-offline-toolkit](https://github.com/falorfrozen-cmd/hero-siege-offline-toolkit)
  super-repo (see `hs-game-sdk/` there) on its default branch. Until it is published as its
  own pinned dependency, building ForgePact standalone means checking that repo out
  alongside this one and pointing `build.bat` at `hs-game-sdk/cpp/include`. Building from
  inside a full toolkit checkout (where ForgePact is already a submodule next to
  `hs-game-sdk/`) needs no extra setup.

Without `hs-game-sdk/cpp/include` on the include path, compilation fails immediately at
the `#include <hs_game_sdk/hs_game_sdk.hpp>` line (`fatal error C1083`). The Python test
suite (`py -m unittest discover -s tests`, or the same tests on every core with
`py -3 tools/run_tests_parallel.py`) checks the plugin's *source* against its
documented contracts and does not compile it, so a green test run does not confirm the
plugin actually builds.

### Packaging the panel

The panel's page is built first, with Node 20.19+ or 22.12+:

```
npm --prefix panel ci
npm --prefix panel run build      # writes panel/dist/
py build_release.py
```

`build_release.py` refuses to package while `panel/dist/index.html` is missing, and
otherwise bundles `panel/dist` inside `ForgePact.exe` (PyInstaller `--add-data`), where
the frozen panel serves it from its unpack directory. The page loads nothing from the
network: every script, stylesheet and font is in the build. `forgepact-release.yml` runs
the same two `npm` steps before the contract tests. To check a finished package, `py
tools/panel_smoke.py --exe dist/ForgePact/ForgePact.exe` starts it, finds its port, fetches
the page, one script and `/api/state`, looks for the `ForgePact` window, prints one line
(`window=found url=… index=ok assets=ok api=ok`) and stops only the processes it started.

For working on the page, run the backend and Vite's dev server side by side: `py
src/forgepact.py` (listens on `127.0.0.1:8780`) and `npm --prefix panel run dev` (serves
the page on `127.0.0.1:5178` and forwards `/api` to 8780), so an edit to a `.svelte` file
shows without a rebuild.

The panel's redesign is drawn in Figma, at
<https://www.figma.com/design/75EleO8U3zngY8JU9adWpk>, which is the design's source.
The fonts it uses, IBM Plex Sans and IBM Plex Mono, are already bundled: the two variable `.woff2`
files sit under `panel/src/fonts/`, each beside its licence (SIL Open Font License 1.1),
and `CREDITS.md` lists them. `panel/src/fonts.css` declares them and `app.css` applies them
across the page, so the build carries them and never fetches a font from the network.

`src/offline_launcher.py` is a normal Python import bundled into ForgePact.exe.
Keep it beside `src/forgepact.py` when running from source. Its launch engine is
included in this repository; neither source use nor release packaging needs an
HS-Offline-Launcher installation or checkout. The build refuses a missing module.
Its MIT license is included in `CREDITS.md`, which ships in the release package.

`build_release.py` needs hs-game-sdk too, for a different reason and from a different
path: `src/forgepact.py` imports `hs_game_sdk` for the Satanic Zone buff/debuff pool, so
the packager puts `hs-game-sdk/python` on PyInstaller's analysis path.

This is a hard requirement, and the script fails rather than warns — twice, once before
the build if the directory is missing and once after it if PyInstaller still reports the
module as missing. The panel's own import falls back to empty pools, and its runtime
`sys.path` fallback cannot rescue a frozen build (PyInstaller resolves imports when it
builds; the exe unpacks to a temp directory with no toolkit checkout above it). A package
built without the SDK therefore builds, starts, and looks completely normal — except the
World tab's Satanic Zone section has no rows under its heading. That shipped in every
release up to 1.3.18.

### AI review of a pull request

Reviews are requested, never automatic: add the `ai-review` label to a pull
request, or comment `@claude review` (anything after the phrase narrows the
scope, e.g. `@claude review only plugin/`). `.github/workflows/ai-review.yml`
runs the code-review plugin and posts one comment. When the pull request changes
the panel's source under `panel/`, the same comment also carries an
**impeccable audit** section (the `impeccable` plugin's code-level audit, with
its detector run over the changed panel files) and a **review-animations**
section (the vendored motion-review skill from the toolkit hub's
`.claude/skills/`, applied to any motion change), each with its findings, "No
findings." or the reason it did not run; the job fails if either is missing.
There is no browser in that job, so screenshot and live checks
(`impeccable-finish-reviewer`, the panel's `e2e:*` suites) stay local steps.

## 📜 License — AGPL-3.0

ForgePact is released under the **GNU Affero General Public License v3.0** (see
[LICENSE](LICENSE)). It loads **Aurie Framework** and **YYToolkit**, both AGPL-3.0,
so the copyleft applies to this project as a whole.

You may use, study, modify, and redistribute it under the same license. If you
distribute a modified version, you must also make its complete source available
under AGPL-3.0.

## 🙏 Credits

- **Aurie Framework** — https://github.com/AurieFramework/Aurie (AGPL-3.0)
- **YYToolkit** — https://github.com/AurieFramework/YYToolkit (AGPL-3.0)

See [CREDITS.md](CREDITS.md) for the full notices, `yytoolkit-modified/NOTICE.md`
for where the modified YYToolkit's complete corresponding source is, and
`aurie-modified/AurieCore-NOTICE.md` for the modified `AurieCore.dll`'s.

ForgePact is an independent, fan-made project and is **not affiliated with or
endorsed by** AurieFramework, Panic Art Studios, or Hero Siege.

## Miner's Helmet

A high-defense signature helmet (Great Helm base, SS tier: +1000 Defense, +500%
Enhanced Defense, +20% Movement Speed, +20% All Resistances, +5 Light Radius)
with two mining mechanics that ForgePact runs while it is worn:

- **4× ore.** Every mining node gives exactly four times its ore. The helmet
  replaces the Mining Ore Multiplier slider rather than stacking with it; take it
  off and the slider applies again. By design it rewrites only ore amounts, so
  mining time and XP are left to the game (not measured separately).
- **Vein Resonance.** Finishing a dig also digs the two nearest veins within
  192 units of that node that you could mine yourself, through the game's own
  dig, with 4× ore each. Used-up veins, veins being dug and
  veins above your mining level are skipped, and a vein dug this way never
  starts another. `minerhelm veins 0|1` turns it off and on.

Forge it with the Item Editor (Item Forge → Forge a signature item → Miner's
Helmet). Mods → Items shows whether it is worn and how many veins Vein
Resonance has dug. `minerhelm status` prints the equipment read and the last
reward decision; `minerhelm probe [seconds]` logs the nearest node's dig state
for troubleshooting. Both mechanics were verified in play on 2026-09-23. The
golden pulse drawn at a finished dig is cosmetic and not yet confirmed on
screen. An earlier crash report against an experimental build (2026-09-21) was
not reproduced in those sessions; its cause was never identified. Design,
evidence and tests: [docs/miner-helmet-prototype.md](docs/miner-helmet-prototype.md).


## Item truth for the Item Editor

A save keeps only an item's seeds; the game computes every line of it each time it
builds the item, and game updates change that computation. So that the Item Editor
(2.16.0+) can show an item exactly as the game does, ForgePact writes down what the
game built:

- **When:** only while the Item Editor asks for it, by the file
  `%LOCALAPPDATA%\Hero_Siege\itemtruth\capture.request` (checked at setup and every
  ~10 s; removing it pauses the capture). With no such file nothing is hooked.
- **What:** after the outermost `CreateItemNew` returns - random stats, runewords,
  sockets and the display name done, the Custom Forge dressing applied - one line
  with the item's `itemTimeStamp`, `itemType`, `itemDataHash`, and its definition,
  stat and info structs as the game serialises them (plus the stats before the
  dressing when a forge entry changed them), and the game build
  (`pe-<link stamp>-<.text size>`, the same for a clean and an Aurie-patched exe).
- **Where:** `itemtruth\journal\live-<build>-<start>-<pid>-<part>.ndjson` (16 MB
  parts) and `itemtruth\status.json`. The game thread only serialises and queues;
  a background thread writes. A distinct item is written once per session; a full
  queue drops lines and counts them instead of growing.
- Nothing is written into the game or the saves; the Item Editor reads the files
  and deletes journals it has fully read after three days.
- **Checks on request.** The editor can ask the game to build items it has not
  built yet (a character not loaded, the Vault): `itemtruth\requests\<id>.req`,
  one `<item key>\t<save data json>` per line. Once setup has run and capture is
  on, ForgePact claims the oldest request, builds its items through the game's
  own save loader (`InitItemFromJson`, as `BuildAngelicPool` does) for at most
  4 ms per frame, journals each finished item with `"src":"eval"`, writes progress
  lines into the same journal and deletes the request. The items are never
  dropped, placed or saved. A request that was being built when the game closed is
  renamed `.stopped` at the next start and never resumed on its own. Measured:
  342 items in about 2 s at the main menu.
- `status.json` is refreshed at least every 30 s while the game runs, so the
  editor knows the game is there.
- **The game's own tooltip text.** The first time in a session the game draws an
  item's inventory tooltip (`DrawInventoryItemV2`), ForgePact records every text
  draw of that pass - text, position, colour, alignment and the
  `DrawInventoryStatsNew` call it belongs to - as one `"kind":"tooltip"` line, and
  once per session every stat call of one pass (`"kind":"tooltip-table"`: the stat
  lines a tooltip can draw, with label, format and colour). The hooks only read;
  nothing is drawn differently.
- **Drawing requests.** For items the player never hovers, the editor writes
  `itemtruth\tips\<id>.req` (lines like a check request). While the player has an
  item tooltip open, the game's own tooltip pass also builds a few of those items
  through the save loader and draws their tooltips into a small surface nobody
  sees - at most 6 items and 3 ms per frame, before the player's tooltip, which is
  drawn last as always - and the draw state is put back. Each drawing is journaled
  with `"req":"<id>"`; progress lines are `"kind":"tipdraw"`; a request cut short
  is set aside as `.stopped` at the next start. Measured: 7,607 tooltips in about
  2 minutes, no failures.
- **Memory.** A check keeps nothing: the game's own garbage collector frees every
  item a request builds. Measured on 2026-09-26 at the main menu: 20,000 checks
  moved the game's private memory by 7-10 MB, and it stayed flat afterwards. So
  there is no limit on checks per game session. The same 20,000 held on purpose
  (the positive control) grew it by 106-117 MB. `tools/itemtruth_memrun.py` measures
  it; the record is [docs/item-truth-memory-research.md](docs/item-truth-memory-research.md).

The older `bp_ipc\itemstats.json` snapshot (Custom Forge base stats) is now taken
on the same final pass; it used to be taken halfway and missed the socket count.
Code: `plugin/include/ForgePact/ItemTruth.hpp`; tests:
`tests/test_item_truth_behavior.py` (compiled harness) and
`tests/test_item_truth_contract.py`.

## AFK FARM independent reward compatibility (local, 2026-09-22)

AFK FARM 0.5.0 owns its MF, XP, Gold and loot settings. During its short native
reward scope, ForgePact passes through reward stats, drop-repeat hooks, extra
LoadDrops gates and the relic filter. Outside that scope its normal settings
remain active. Combat/density modifiers are unchanged. Neither plugin rewrites
ForgePact's configuration. ForgePact is not required to use AFK FARM.

The shared `hs_game_sdk/reward_scope.hpp` publishes compatibility and original
repository denominators through a process-local named mapping; no cross-plugin
symbol calls are used. Both DLLs must be rebuilt against that header. Older
ForgePact DLLs have no isolation protocol and AFK refuses independent rewards
with an update message, rather than silently stacking multipliers.

