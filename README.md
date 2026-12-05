# Island Commander

A real-time naval tactics game built in a single zero-dependency HTML5 Canvas file.

Chart courses for your fleet, plot waypoints around reefs, whirlpools, storms, and pirate patrols, and capture every island before time runs out.

## Levels

| # | Name | Islands | Starting Ships | Time Limit | Hazards & Special |
| --- | --- | --- | --- | --- | --- |
| 1 | Coral Cove | 3 | 2 | 120s | Guided 3-step tutorial on calm seas |
| 2 | Stormreach | 5 | 2 | 100s | Reefs, whirlpool, storm, pirate, Shipwright Quay (+1 ship), Skull Fort (needs 2) |
| 3 | Tempest Crown | 6 | 3 | 90s | Reefs, whirlpool, 2 storms, 2 pirates, Anchor Yard (+1 ship), Crown Fort (needs 2) |

## Controls

- **Mouse / Touch**: Click or tap ships to select/group them, click open water to add up to 4 waypoints, and click an island to sail and capture. Right-click deselects.
- **Keyboard**: `1`–`4` select ships, `A` select all, `Backspace` undo waypoint, `Esc` deselect/pause, `P` pause, `R` restart, `M` mute/unmute.

## Scoring

- **Islands**: 500 pts per island, 1,000 pts per guarded fort.
- **Bonuses**: +10 pts per remaining second, +250 pts per surviving ship, +100 pts per remaining hull point.
- **Stars**: 1 star for victory, +1 for zero ships lost, +1 for finishing with at least 50% time left.
- High scores and mute preference are saved in `localStorage`.

## Running Locally

Open `index.html` in any modern desktop or mobile browser.