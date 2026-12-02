# Croxian · a Nostravector prequel

A third-person exploration game set outside **Ad-Nostra**, East Africa, in the summer of **2124 AD**, the summer before *Nostravector*. You play **General Croxian Mascar** of Terra Imperia, whose garrison is camped outside the harbour town for the season.

Play it in the browser: open `index.html` through any local web server (the page fetches its models, so opening the file directly won't load them):

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Controls

| Action | Keyboard / mouse | Touch |
|---|---|---|
| Move | W A S D | left joystick |
| Look | mouse (click to lock), wheel to zoom | drag on the right |
| Run | Shift | RUN |
| Jump | Space | JUMP |
| Scan wildlife / talk | E (T also talks) | SCAN |
| Journal | J | LOG |

## The cast

- **Croxian Mascar**: you. General of Terra Imperia under Thomas Hawthorne. Born in Kaliningrad in 2094, raised in England.
- **Orion Mascar**: his father. Born 2069, veteran of the Third World War (2080–2095), where he trained a 16-year-old Thomas Hawthorne. Lives on the edge of Ad-Nostra. He and Croxian haven't spoken in years.
- **Talina Mascar** (born Talina Alvarez): his mother. British-Spanish. She took Orion's eye in Dover in 2090.
- **Malia de Toro**: General of Terra Imperia, born in Spain in 2096. Croxian's partner, and the one who writes the patrol rosters.

## What's in the world

- **Ad-Nostra**: the harbour town, laid out after `buildTown()` in Nostravector Remastered. It has the east gate with Federation Guard sentries, the main street, the Harbour Office, The Salt Lantern, the Clinic and General Supplies. There's a market square with its signal tower and baobab, plus warehouses, cranes, piers, dhows and a freighter.
- **Terra Imperia Encampment**: your starting point. It has black walls, watchtowers, tents under crimson banners, the command post, a dropship pad, the garrison, and Malia.
- **Orion's House**: on the edge of town, with the porch facing east. Orion sits in his chair and can be spoken to.
- **Nico's Farmhouse**: out on the savanna east of town.
- **The savanna**: the Watering Hole, the Old War Bunker, the Iron Graveyard, the Old Baobab, Simba Kopje and the HFOS Coastal Station.
- **Wildlife**: zebras, giraffes, elephants, gazelles, ostriches and a lion pride. There are six species to scan into the journal.
- **Ten echoes**: recordings and notes from Hawthorne, Orion, Talina, Malia, Nico and the Federation. The last one, on Orion's porch, appears only after the other nine have been found.
- **Conversations** with Orion and Malia. Topics include Dover (the eye, and Croxian's fall from the sea wall at age four), the Mascar name (Spanish in the 1900s, fled the Falangists to England, fully British now), Hawthorne, the army, and the farmhouse road.
- A full day-and-night cycle, with the town's windows and lamps lit at night. Progress saves in the browser.

## Files

| Path | What it is |
|---|---|
| `index.html` | the whole game (Three.js 0.160 from jsDelivr) |
| `*-model.txt` | the four character models, base64-encoded, as the page loads them |
| `models/*.glb` | the same models as ordinary `.glb` files |

The Orion, Malia and HFOS soldier models come from [Nostravector Remastered](https://github.com/YCPDZN/nostravector-remastered). To refresh one after editing its `.glb`, run `base64 -w0 models/orion.glb > orion-model.txt` (and the same for the others).
