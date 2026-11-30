# scriber-materials

Laser settings for an **xTool M2 with the 10 W blue laser**, tested by hand on real material.
It is a [Scriber](https://github.com/ExeQue/scriber) library: subscribe to it in Scriber and the
materials show up in your library, read-only.

```text
scriber: Machines & materials → Library sources → add ExeQue/scriber-materials
MCP:     subscribe_library {"url": "ExeQue/scriber-materials"}
```

| Material | Cut | Score | Engrave |
|---|---|---|---|
| Rødt glimmerkarton (testet), ~250 g glitter card | 75 % · 30 mm/s · 1× | | |
| 3mm MDF Jem & Fix (testet) | 100 % · 3 mm/s · 1× | 50 % · 140 mm/s | 60 % · 200 mm/s · 120 lines/cm |
| 6mm Birkefiner (testet), birch plywood | 100 % · 3 mm/s · 2× | 70 % · 130 mm/s | 40 / 60 / 80 % · 120 mm/s · 100 lines/cm |
| A5 notesbog, kraft cardboard notebook cover | | 40 % · 140 mm/s | 40 / 60 / 80 % · 140 mm/s · 120 lines/cm |
| Kork bordskåner Harald Nyborg (testet), 18 cm cork trivet | | | 24 % · 260 mm/s · 160 lines/cm |

3mm MDF Jem & Fix also has textures for Scriber's 3D view: a photo of the surface and a near-black cut edge, as the laser leaves it.

Each material's notes say what was tested and what is still a starting value. Materials differ
from batch to batch: run a small test on a scrap first.

Names and notes are in Danish. MIT licensed.
