# de_m9co

[Русская версия](README.md)

A Counter-Strike 1.6 map made in December 2006. It is a bomb defusal (de) map: a sandy town
built with `cs_dust` textures. In March 2021 there was an attempt to port it to Source for
CS:GO, which was never finished.

**[Fly through the map in your browser](https://olegykz.github.io/history-de-m9co/#en)**

![Plan of the 2006 map](plan/plan-2006.en.png)

## Files

| File | Date | What it is |
|---|---|---|
| `2006/de_m9co.map` | 15 Dec 2006 | the latest version for CS 1.6 |
| `2006/de_m9co-2006-12-07.rmf` | 7 Dec 2006 | an earlier version in Hammer 3 format (RMF 2.2) |
| `2021/de_m9co.rmf` | 21 Mar 2021 | the same 7 December version, resaved by Hammer 4 (RMF 3.7) |
| `2021/de_m9co.vmf` | 22 Mar 2021 | the Source port, revision 20 |
| `plan/` | 2026 | plans of both versions drawn from the `.map` and `.vmf` geometry, in Russian and English (`.en`) |
| `docs/` | 2026 | [the in-browser fly-through](https://olegykz.github.io/history-de-m9co/#en) |

`de_m9co-2006-12-07.rmf` was called `de_m9co.rmx` in the original archive: it is the backup
copy Hammer makes when saving. The 2006 `.rmf` itself is lost, it was overwritten in 2021.
The final version of 15 December exists only as a `.map`.

## Layout

The map is about 1920 × 2500 units (roughly 49 × 64 m), with floors at heights from −672 to −150.

- Counter-Terrorists spawn in the north, Terrorists in the south, 16 spawn points each.
- Bomb site A is in the west, under a glass floor: the bomb is planted below while players can walk on the glass above.
- Bomb site B is in the north-east corner, on the upper floor.
- In the east there is a deep canyon below the upper floor, with a ladder leading up. The second ladder is in the west.
- The crate in the centre explodes when shot (`func_breakable` and `env_explosion`).
- There are no doors, hostages or custom buy zones (`func_buyzone`).
- In the south there is a sealed room with writing made of bullet marks. It cannot be entered.

| | 7 Dec 2006 | 15 Dec 2006 | 22 Mar 2021 |
|---|---|---|---|
| Brushes | 196 | 201 | 184 |
| Spawn points, CT and T | 10 and 10 | 16 and 16 | 5 and 5 |
| Bomb sites | A and B | A and B | A only |
| Ladders | 3 | 2 | 3 |
| Decals | 94 | 249 (104 here) | 94 |

Between 7 and 15 December 2006 the eastern part was rebuilt (the canyon was opened up and site B
changed), the glass above site A became unbreakable, and spawn points were added.

## In-browser fly-through

The page in `docs/` shows the 2006 version: the geometry (`map.json`) and the lighting computed
back then (`light.png`) come from the compiled `de_m9co.bsp`. The textures are drawn by code and
are not Valve's. Decals are not shown. A button switches the language, and `#ru` and `#en` links
open the page in that language. To run it locally you need a web server, for example:

```bash
python3 -m http.server --directory docs
```

## What happened to the 2021 port

![Plan of the 2021 version](plan/plan-2021.en.png)

- It was based on the 7 December version, so the changes of the final week are missing.
- Hammer could not find any of the 27 GoldSrc textures ("Material not found!"). All brushes were
  repainted with the measuring texture `DEV/DEV_MEASUREGENERIC01`, and the sky and ladders with `TOOLS/*`.
- The map was compiled many times, up to revision 20. The log shows no leaks, and the last build
  finished without errors, but with LDR lighting only.
- Left undone: there is no site B and no buy zones, two of the five Counter-Terrorist spawns are
  inside geometry, there are two `light_environment` entities, 94 decals refer to GoldSrc textures,
  and some empty `func_breakable` entities without geometry remain.

## Opening and compiling

- **CS 1.6:** the `.map` and `.rmf` in `2006` open in Valve Hammer Editor 3.x and J.A.C.K.
  Compile with ZHLT or VHLT (the map uses their `zhlt_lightflags` key).
  You need these WADs from an installed game: `halflife`, `decals`, `cstrike`, `cs_dust`, `cs_assault`.
  The WAD paths in the `.map` are old (`\games\cs\...`) and have to be set again in the editor.
- **Source:** `2021/de_m9co.vmf` and `2021/de_m9co.rmf` open in Hammer from the CS:GO SDK.
  Hammer 3.x cannot read this `.rmf`.

There are no Valve textures or models here, the map takes them from the game. Compiled `.bsp`
files are not included either. Neither compiling this copy nor the map itself in the game has been tested.

## What was removed

145 decals were cut from `2006/de_m9co.map`: in the sealed room they spelled out an old email
address of the author. Nothing else in the file was changed. The other sources are as they were.
