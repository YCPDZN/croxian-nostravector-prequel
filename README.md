# Croxian · a Nostravector prequel

A third-person exploration game set outside **Ad-Nostra**, East Africa, in the summer of **2124 AD**, the summer before *Nostravector*. You play **General Croxian Mascar** of Terra Imperia command, Human Federation of Sol, whose garrison is camped outside the harbour town for the season.

Play it in the browser: double-click `index.html`, or serve the folder with any web server (it works on GitHub Pages too). It needs an internet connection the first time to fetch three.js.

```sh
python3 -m http.server 8000   # optional; then visit http://localhost:8000
```

Over a web server the page fetches `models/*.glb`. When it's opened straight from the folder (where browsers block those requests) it loads the same models from `models.js` instead, so keep `models.js` next to `index.html`.

## Controls

| Action | Keyboard / mouse | Touch |
|---|---|---|
| Move | W A S D | touch anywhere on the left third: a joystick appears under your thumb |
| Look | mouse (click to lock), wheel to zoom | drag on the right, pinch to zoom |
| Run | Shift | push the joystick to its rim, or toggle RUN |
| Jump | Space | JUMP |
| Scan wildlife / talk | E (T also talks) | SCAN / TALK button, or tap the prompt |
| Journal | J | book icon (top right) |
| Pause menu | Esc or P (or the MENU button) | pause icon (top right) |

The game switches between touch and mouse controls automatically. On phones it asks for fullscreen when you press Begin, and works held either way (sideways gives the widest view).

## The patrol

There is nothing to collect. The objective is a scouting patrol that ends with Croxian meeting Nico:

1. **Orders.** General de Toro is by the command post with the roster. A ranger drone logged a cart at the Watering Hole this morning, heading north, from somewhere that isn't on Terra Imperia's maps. Find whoever it is and introduce yourself.
2. **The Watering Hole.** Scout the north shore (the drone's survey log opens there).
3. **The cart tracks.** Two wheel ruts and a worn strip of ground run north through the grass. From here the objective gives no distance to the farm. You follow the tracks, and the map only draws the stretch you've walked.
4. **The farmhouse.** The tracks end at a gate with a hand-painted board: *ASK, DON'T TAKE*. Someone is working the crop rows behind the house.
5. **Nico.** A first meeting. She has heard the name Mascar before: from a one-eyed old man who buys eggs on Thursdays. You can offer to fix the pump, and next time ask her about the stars over the porch.
6. **Report back** to Malia, who puts the farmhouse road on the patrol rotation.

The HUD shows the current step, and the compass and map mark where to go, except while you follow the tracks. The patrol is worked out from what you've done, so you can wander off and pick it up again anywhere. Each place on the map also has a **field note** (Hawthorne's orders, Orion's recordings, Talina's carving, Malia's roster and so on). You get it the first time you reach that place and can read it in the journal (J).

## Pause menu, saving and loading

Esc, P or the MENU button pauses the game. Switching tabs, locking your phone or letting go of the mouse lock also pauses it (without saving). From the pause menu you can resume, save, load, open the journal, change graphics, turn sound on or off, toggle fullscreen, or quit to the title screen.

The game **never saves on its own**. Progress is kept only when you save to one of the **three slots** from the pause menu. Each slot shows where you were, your field notes and species, the in-game time and when it was saved. Saving over a used slot or deleting one asks you to press again to confirm.

The pause menu tells you when you have unsaved progress. Quitting to the title with unsaved progress asks for a second press, and closing or reloading the tab makes the browser ask first. On the title screen, **Begin** always starts a new game and **Load game** opens your slots. If an autosave from an earlier version is still in the browser, it appears in Load as **Old autosave** (load or delete it); nothing new is ever written there. Saves live in the browser's local storage, so they belong to that browser on that device.

## Graphics

The pause menu has a **Low / Medium / High** switch. Phones and tablets start on Medium, computers on High. If the frame rate drops, the game first lowers its resolution, then steps down one quality level and tells you.

- **High**: bloom, sky-lit reflections, 4× MSAA, 2048 px shadows, full grass field
- **Medium**: bloom and reflections, lighter grass, 1536 px shadows
- **Low**: no post-processing or reflections, short grass radius, 1024 px shadows

The world look: a sky shader with drifting clouds, a sun disc and moon. The sky is baked into an environment map for reflections, water ripples, terrain grain with rocky slopes, and a dense grass field that wraps around the camera and parts as you walk through it. Dust motes drift by day and fireflies come out at night. Characters are merged into a few meshes per moving part when they load (about 800 draw calls fewer).

## The cast

- **Croxian Mascar**: you. General of Terra Imperia command, Human Federation of Sol. When he introduces himself, he says exactly that. Born in Kaliningrad in 2094, raised in England.
- **The Federation in 2124**: President **Darius Ancin** is head of state. **Thomas Hawthorne** is Prime Minister (head of government), working under him, and Croxian's orders come from Hawthorne. The title Grand Imperarch only comes later, when he leads Terra Imperia's breakaway from the Federation, so this game never uses it.
- **Orion Mascar**: his father. Born 2069, veteran of the Third World War (2080–2095), where he trained a 16-year-old Thomas Hawthorne. Lives on the edge of Ad-Nostra. He and Croxian haven't spoken in years.
- **Talina Mascar** (born Talina Alvarez): his mother. British-Spanish. She took Orion's eye in Dover in 2090.
- **Malia de Toro**: General of Terra Imperia, born in Spain in 2096. A fellow general (not yet anything more), and the one who writes the patrol rosters.
- **Nico**: born in 2000, frozen in 2030, woken in 2123 into a world that had fought a Third World War without her. A year on, she has a farmhouse on the savanna, past the edge of Terra Imperia's maps, and a husband, Daniel. Croxian hasn't met her yet. That's the patrol.

## What's in the world

- **Ad-Nostra**: the harbour town, laid out after `buildTown()` in Nostravector Remastered. It has the east gate with Federation Guard sentries, the main street, the Harbour Office, The Salt Lantern, the Clinic and General Supplies. There's a market square with its signal tower and baobab, plus warehouses, cranes, piers, dhows and a freighter.
- **Terra Imperia Encampment**: your starting point. It has black walls, watchtowers, tents under crimson banners, the command post, a dropship pad, the garrison, and Malia.
- **Orion's House**: on the edge of town, with the porch facing east. Orion sits in his chair and can be spoken to.
- **Nico's Farmhouse**: out on the savanna north of the Watering Hole, at the end of the cart tracks. Nico stands in the crop rows behind the house.
- **The savanna**: the Watering Hole, the Old War Bunker, the Iron Graveyard, the Old Baobab, Simba Kopje and the HFOS Coastal Station.
- **Wildlife**: zebras, giraffes, elephants, gazelles, ostriches and a lion pride. There are six species to scan into the journal.
- **Ten field notes**, one per place: recordings and notes from Hawthorne, Orion, Talina, Malia, the Federation and Nico's gate board. Nothing to pick up. Reaching the place adds its note to the journal.
- **A codex** in the journal (J), open from the start: the Human Federation of Sol (founded in 2095 after the Third World War, and in decline ever since), President Darius Ancin (elected head of state in a landslide in 2123), Thomas Hawthorne (Prime Minister), Terra Imperia command, the Third World War and Ad-Nostra.
- **Conversations** with Orion, Malia and Nico. Topics include Dover (the eye, and Croxian's fall from the sea wall at age four), the Mascar name (Spanish in the 1900s, fled the Falangists to England, fully British now), Hawthorne, the army, and the farm.
- A full day-and-night cycle, with the town's windows and lamps lit at night.

## Files

| Path | What it is |
|---|---|
| `index.html` | the whole game (Three.js 0.160 from jsDelivr) |
| `models/*.glb` | the five character models |
| `models.js` | the same five models, base64-encoded, for when the page is opened without a server |
| `*-model.txt` | older base64 copies; no longer used, safe to delete |

The Orion, Malia, Nico (*Lady Luck*, `assets/models/companions/nico_lady_luck.glb`) and HFOS soldier models come from [Nostravector Remastered](https://github.com/YCPDZN/nostravector-remastered). After editing a `.glb`, rebuild `models.js`:

```sh
python3 -c "import base64;m={'croxian':'croxian_unhelmeted','orion':'orion','malia':'malia','hfos':'hfos_soldier','nico':'nico'};open('models.js','w').write('window.CROXIAN_MODELS={'+','.join(f'\"{k}\":\"'+base64.b64encode(open(f'models/{v}.glb','rb').read()).decode()+'\"' for k,v in m.items())+'};\n')"
```
