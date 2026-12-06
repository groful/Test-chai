# Chai Wala 3D – updated game

**File:** `ChaiWala3D_Tips_WallFix.html`
**How to play:** open the HTML file in a browser (phone or PC). No install, no Unity. It is a Three.js web game.

## What changed

### Money and tips
- When a customer pays, gold coins fly from the customer to the player.
- Only some customers tip: about 45% of fast-served customers, and about 25% of the others. Nobody tips twice.
- The floating text now shows the tip alone ("Tip +₹xx"), and the pay text shows "Paid +₹xx (₹xx tip)".
- Fixed a bug: customers who found no free chair used to leave without paying. They now pay.

### Walls
- Front, back and side walls are all full height.
- A wall turns see-through only when it is between the camera and the player, so the camera is looking at you through it. Then the whole wall (every piece of it) turns see-through together. Walking near a wall does nothing. It turns solid again once it no longer blocks the view.
- Side walls are in 4 sections each. A section shrinks to 30% height when you are within 4.2 units, then grows back. The bottom stays on the floor.
- Collision never depends on how the wall looks, so a shrunk or see-through wall still blocks you.

### Movement
- You slide along walls, counters, machines and tables instead of stopping or snagging when you push diagonally into them.
- The front wall is solid except at the two doors.

### Camera
- Smooth follow (already in the game).
- Zoom zones: outside / entrance zooms out, kitchen / counter zooms in, theatre zooms out slightly.
- Map clamping: the camera stops near the map edges so it shows little empty space.

## Where to tweak (search these names in the HTML)
| Name | What it controls |
|---|---|
| `CAM_ZONES` | Zoom areas and zoom amount (below 1 = closer, above 1 = farther) |
| `CAM_BOUNDS_IN`, `CAM_BOUNDS_OUT` | Camera min/max X and Z inside and outside the shop |
| `CAM_EDGE_ALLOW` | How much empty space the camera may show (0 = none) |
| `SHRINK_R`, `SHRINK_S` | Distance at which side walls shrink, and shrink size (0.3 = 30%) |
| `WALL_SHRINK_ON` | Set to false to stop side walls from shrinking |
| `WALL_FULL_H` | Wall height |
| `slideMove`, `wallOpen` | Wall sliding and collision rules |

## Note
These changes were only checked for code errors, not play-tested. If something looks wrong, such as a wall at the wrong time or the camera at an edge, tell me what you saw and where you were standing.
