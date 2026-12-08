<p align="center"><img src="docs/images/header.png" width="888" alt="CodJumper v1.0.0: the jumping mode for MW3 on Xbox 360, with bounce maps for every map"></p>

<p align="center">
  <a href="#what-you-need"><img src="docs/images/badge-platform.svg" alt="Platform: Xbox 360, MW3 TU24"></a>
  <a href="LICENSE"><img src="docs/images/badge-licence.svg" alt="Licence: GPL-3.0"></a>
</p>

<p align="center">
  <a href="https://discord.gg/ANHJMytHd7"><img src="docs/images/button-discord.svg" width="250" height="40" alt="Join us on Discord"></a>
  <a href="https://www.patreon.com/c/XeCLI"><img src="docs/images/button-patreon.svg" width="250" height="40" alt="Support us on Patreon"></a>
  <a href="https://x.com/saveeditors"><img src="docs/images/button-x.svg" width="250" height="40" alt="Follow us on X: @saveeditors"></a>
</p>

<p align="center">
  <a href="#turning-it-on"><b>Turn it on</b></a> ·
  <a href="#controls-default-button-layout"><b>Controls</b></a> ·
  <a href="#bounce-maps"><b>Bounce maps</b></a> ·
  <a href="#credits"><b>Credits</b></a>
</p>

A jumping mode for private games: save and load positions, fly around, rocket jump and bounce, with no damage and
no time pressure. It runs in Team Deathmatch on any map of Modern Warfare 3 (Title Update 24) on the Xbox 360.

CodJumper was written for CoD Xe by Michael Oliver, who made the Modern Warfare 3 version this one starts from (save,
load, UFO mode, god mode, clones, Old School Mode, pistol cycling, the RPG switch and the speed display).

What CodXe IW5 changes compared with Michael Oliver's version:

- Bounces and all-angle bounces, done in the plugin (`sv_enableBounces`, `sv_allAnglesBounces`). CoD Xe has the
  bounce patch only as commented-out code.
- Old School Mode now raises the jump. TU24 never reads `jump_height`, so CoD Xe's toggle changed nothing; the
  plugin now feeds the value to the game's jump code.
- A menu (X twice) with the settings below, a save history (hold LB and press X to go back through 50 saves), the
  g-flip bind, a position bot and a menu colour. Some of these follow CoD Xe's Modern Warfare 2 CodJumper.
- The compiled scripts carry the right flag byte before each vector constant. Without it the game could free part of
  the script as if it were heap memory.

## What you need

- Modern Warfare 3 (Title Update 24) on an Xbox 360 that runs CodXe IW5.
- CodXe IW5 1.0.0 or later: the bounce settings (`sv_enableBounces`, `sv_allAnglesBounces`) and Old School Mode's jump
  height are part of CodXe IW5, not of these scripts. The scripts alone run on CodXe IW5 without bounces.

The `mod` folder holds the compiled scripts (`.gscbin`) the console loads and their sources (`.gsc`).

## Turning it on

1. The [CodXe IW5](https://github.com/xecli/codxe/tree/iw5) zip already puts the `codjumper` folder in
   `_codxe\games\iw5\mods\`. If it is missing, download `codjumper-v1.0.0.zip` from the
   [Releases page](https://github.com/xecli/iw5-xenon-codjumper/releases) and copy its `codjumper` folder there.
2. In `_codxe\games\iw5\codxe.json`, set `"active_mod": "codjumper"`. CodJumper then replaces the current active mod
   until you set the line back. Base mods such as `bot_warfare` stay loaded; take them out of `base_mods` to play
   CodJumper on its own.
3. Start Modern Warfare 3, open Private Match (or System Link, or split screen), choose Team Deathmatch and any
   map, and start.

## Controls (default button layout)

Playing:

- Save position: press RS (melee) twice quickly. Only on the ground.
- Load the newest save: LB.
- Load an older save: hold LB and press X; every X press goes one save back. 50 saves are kept.
- UFO mode on and off: RB.
- In UFO mode, X turns off the invisible walls (player clip) at your position until the map is loaded again.
- G-flip: d-pad left while in the air. You drop prone in mid-air and land prone, as in trickshot clips. Turn the
  bind off or on in the menu.
- Clone of yourself where you stand: d-pad up (the clone before it is removed).
- Old School Mode (higher jumps) on and off: d-pad down.
- Next pistol: d-pad right.
- Open the menu: press X twice quickly.

In the menu (you stand still while it is open):

- LT and RT move up and down.
- X chooses.
- RS goes back one page, and closes the menu on the first page.

## Menu

- Bounces, and All-angle bounces: on and off for everyone (host only).
- Old School Mode, Speedometer (the speed and height numbers at the bottom left), G-flip bind, Cycle pistol.
- Clones: spawn one, or remove them all.
- Position bot: a bot that stands where you were three seconds after you choose it, for practising jumps over a
  player. Remove the bot from the same page.
- Menu colour.

## What the mode sets

- Bounces and all-angle bounces start on. A slope you land on while falling sends you along it instead of stopping
  you, as in the original release of Modern Warfare 2.
- No fall damage, unlimited sprint, no slowdown after a jump, no death or radiation zones, endless ammo.
- An RPG and a Five-seveN. After an RPG shot the pistol comes back up, and loading a position gives you the RPG
  again.
- Effects and depth of field are off, the field of view is wider, aim assist, melee lunge and overhead names are off.

## Bounce maps

One picture per map, worked out from the map files, showing the slopes where a bounce should work. None of these
spots has been confirmed in game yet. Click a map to open it full size.

<p align="center"><img src="docs/bouncemaps/key.png" width="100%" alt="Key: green is a good spot (a wide slope with a floor at its foot), yellow is a maybe (narrower, or no floor below), numbers 1 to 10 are the best spots, white squares are landmarks (Domination flags, bomb sites, team starts). Darker areas are outside the play area. North is up."></p>

To bounce, run at the slope, jump, and land on it while still moving into it. Dropping onto it from above does not
bounce.

### Stock maps (16)

<p align="center">
<a href="docs/bouncemaps/mp_plaza2.png"><img src="docs/bouncemaps/thumbs/mp_plaza2.jpg" width="190" alt="Arkaden (mp_plaza2) bounce map"></a>
<a href="docs/bouncemaps/mp_mogadishu.png"><img src="docs/bouncemaps/thumbs/mp_mogadishu.jpg" width="190" alt="Bakaara (mp_mogadishu) bounce map"></a>
<a href="docs/bouncemaps/mp_bootleg.png"><img src="docs/bouncemaps/thumbs/mp_bootleg.jpg" width="190" alt="Bootleg (mp_bootleg) bounce map"></a>
<a href="docs/bouncemaps/mp_carbon.png"><img src="docs/bouncemaps/thumbs/mp_carbon.jpg" width="190" alt="Carbon (mp_carbon) bounce map"></a>
<a href="docs/bouncemaps/mp_dome.png"><img src="docs/bouncemaps/thumbs/mp_dome.jpg" width="190" alt="Dome (mp_dome) bounce map"></a>
<a href="docs/bouncemaps/mp_exchange.png"><img src="docs/bouncemaps/thumbs/mp_exchange.jpg" width="190" alt="Downturn (mp_exchange) bounce map"></a>
<a href="docs/bouncemaps/mp_lambeth.png"><img src="docs/bouncemaps/thumbs/mp_lambeth.jpg" width="190" alt="Fallen (mp_lambeth) bounce map"></a>
<a href="docs/bouncemaps/mp_hardhat.png"><img src="docs/bouncemaps/thumbs/mp_hardhat.jpg" width="190" alt="Hardhat (mp_hardhat) bounce map"></a>
<a href="docs/bouncemaps/mp_interchange.png"><img src="docs/bouncemaps/thumbs/mp_interchange.jpg" width="190" alt="Interchange (mp_interchange) bounce map"></a>
<a href="docs/bouncemaps/mp_alpha.png"><img src="docs/bouncemaps/thumbs/mp_alpha.jpg" width="190" alt="Lockdown (mp_alpha) bounce map"></a>
<a href="docs/bouncemaps/mp_bravo.png"><img src="docs/bouncemaps/thumbs/mp_bravo.jpg" width="190" alt="Mission (mp_bravo) bounce map"></a>
<a href="docs/bouncemaps/mp_radar.png"><img src="docs/bouncemaps/thumbs/mp_radar.jpg" width="190" alt="Outpost (mp_radar) bounce map"></a>
<a href="docs/bouncemaps/mp_paris.png"><img src="docs/bouncemaps/thumbs/mp_paris.jpg" width="190" alt="Resistance (mp_paris) bounce map"></a>
<a href="docs/bouncemaps/mp_seatown.png"><img src="docs/bouncemaps/thumbs/mp_seatown.jpg" width="190" alt="Seatown (mp_seatown) bounce map"></a>
<a href="docs/bouncemaps/mp_underground.png"><img src="docs/bouncemaps/thumbs/mp_underground.jpg" width="190" alt="Underground (mp_underground) bounce map"></a>
<a href="docs/bouncemaps/mp_village.png"><img src="docs/bouncemaps/thumbs/mp_village.jpg" width="190" alt="Village (mp_village) bounce map"></a>
</p>

### DLC maps (20)

<p align="center">
<a href="docs/bouncemaps/mp_aground_ss.png"><img src="docs/bouncemaps/thumbs/mp_aground_ss.jpg" width="190" alt="Aground (mp_aground_ss) bounce map"></a>
<a href="docs/bouncemaps/mp_morningwood.png"><img src="docs/bouncemaps/thumbs/mp_morningwood.jpg" width="190" alt="Black Box (mp_morningwood) bounce map"></a>
<a href="docs/bouncemaps/mp_boardwalk.png"><img src="docs/bouncemaps/thumbs/mp_boardwalk.jpg" width="190" alt="Boardwalk (mp_boardwalk) bounce map"></a>
<a href="docs/bouncemaps/mp_shipbreaker.png"><img src="docs/bouncemaps/thumbs/mp_shipbreaker.jpg" width="190" alt="Decommission (mp_shipbreaker) bounce map"></a>
<a href="docs/bouncemaps/mp_courtyard_ss.png"><img src="docs/bouncemaps/thumbs/mp_courtyard_ss.jpg" width="190" alt="Erosion (mp_courtyard_ss) bounce map"></a>
<a href="docs/bouncemaps/mp_cement.png"><img src="docs/bouncemaps/thumbs/mp_cement.jpg" width="190" alt="Foundation (mp_cement) bounce map"></a>
<a href="docs/bouncemaps/mp_hillside_ss.png"><img src="docs/bouncemaps/thumbs/mp_hillside_ss.jpg" width="190" alt="Getaway (mp_hillside_ss) bounce map"></a>
<a href="docs/bouncemaps/mp_moab.png"><img src="docs/bouncemaps/thumbs/mp_moab.jpg" width="190" alt="Gulch (mp_moab) bounce map"></a>
<a href="docs/bouncemaps/mp_crosswalk_ss.png"><img src="docs/bouncemaps/thumbs/mp_crosswalk_ss.jpg" width="190" alt="Intersection (mp_crosswalk_ss) bounce map"></a>
<a href="docs/bouncemaps/mp_park.png"><img src="docs/bouncemaps/thumbs/mp_park.jpg" width="190" alt="Liberation (mp_park) bounce map"></a>
<a href="docs/bouncemaps/mp_restrepo_ss.png"><img src="docs/bouncemaps/thumbs/mp_restrepo_ss.jpg" width="190" alt="Lookout (mp_restrepo_ss) bounce map"></a>
<a href="docs/bouncemaps/mp_qadeem.png"><img src="docs/bouncemaps/thumbs/mp_qadeem.jpg" width="190" alt="Oasis (mp_qadeem) bounce map"></a>
<a href="docs/bouncemaps/mp_roughneck.png"><img src="docs/bouncemaps/thumbs/mp_roughneck.jpg" width="190" alt="Off Shore (mp_roughneck) bounce map"></a>
<a href="docs/bouncemaps/mp_overwatch.png"><img src="docs/bouncemaps/thumbs/mp_overwatch.jpg" width="190" alt="Overwatch (mp_overwatch) bounce map"></a>
<a href="docs/bouncemaps/mp_nola.png"><img src="docs/bouncemaps/thumbs/mp_nola.jpg" width="190" alt="Parish (mp_nola) bounce map"></a>
<a href="docs/bouncemaps/mp_italy.png"><img src="docs/bouncemaps/thumbs/mp_italy.jpg" width="190" alt="Piazza (mp_italy) bounce map"></a>
<a href="docs/bouncemaps/mp_meteora.png"><img src="docs/bouncemaps/thumbs/mp_meteora.jpg" width="190" alt="Sanctuary (mp_meteora) bounce map"></a>
<a href="docs/bouncemaps/mp_terminal_cls.png"><img src="docs/bouncemaps/thumbs/mp_terminal_cls.jpg" width="190" alt="Terminal (mp_terminal_cls) bounce map"></a>
<a href="docs/bouncemaps/mp_burn_ss.png"><img src="docs/bouncemaps/thumbs/mp_burn_ss.jpg" width="190" alt="U-Turn (mp_burn_ss) bounce map"></a>
<a href="docs/bouncemaps/mp_six_ss.png"><img src="docs/bouncemaps/thumbs/mp_six_ss.jpg" width="190" alt="Vortex (mp_six_ss) bounce map"></a>
</p>

## Known limits

- Bounces work in Private Match, System Link and split screen. In public Xbox Live matches they stay off, whatever
  the settings say.
- Bounces need CodXe IW5 on every console in the game; a console without it predicts the old movement and
  its player sees small corrections after a bounce.
- Double bounces (a value of 2 on some PC servers) are not there: 2 works like 1.
- The g-flip does nothing on the ground or in UFO mode.
- The menu cannot change the map: end the match and pick the next map in the lobby.
- Walls turned off in UFO mode come back only when the map is loaded again.

## Credits

- Michael Oliver: CodJumper and CoD Xe, the base of this mode (the Modern Warfare 3, Modern Warfare 2 and Call of Duty 4
  console versions).
- xoxor4d: the research on bouncing in Modern Warfare 2 that the bounce patch follows.

## Licence

GPL-3.0, as CoD Xe, which this mode comes from. See `LICENSE`.
