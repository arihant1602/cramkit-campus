# CramKit campus data

Room and cabin locations for VIT Vellore, read by the College Map on [CramKit](https://www.cramkit.space/dashboard/college-map). Not an official VIT source: check a cabin or its hours before relying on them.

- `cabins.json`: teachers' cabins and open hours. `in` is the building's short name, and `room` is set when the room is in `rooms/`. `review` is the teacher's id in CramKit's Faculty Review. No photos, emails or phone numbers.
- `rooms/sjt.json`, `rooms/tt.json`, `rooms/prp.json`: where each room is, floor by floor.

## Room files

Positions are metres east and north of 12.9705, 79.1615, so rooms sit inside the building's real outline.

| Field | What it is |
| --- | --- |
| `level`, `label` | The floor, 0 is G |
| `rooms[].at`, `shape` | A point inside the room, and its rough outline as x, y, x, y… |
| `rooms[].door` | The point in `points` where its door is |
| `points`, `halls` | Corridor points as x, y…, and the pairs of them that join up |
| `links` | Lifts, stairs and entrances: type, number, point. The same number on two floors is the same lift |

Outlines are simplified. PRP's are approximate, because its floor plan isn't drawn to scale.

## Credits

Room locations: [vit-map](https://vit-map.vercel.app/), from floor plans by VinnovateIT's Atlas. Cabins and hours: vit-map, from VIT's faculty pages and VTOP. Building outlines: © OpenStreetMap contributors (ODbL).

To have an entry corrected or removed, open an issue.
