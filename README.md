# Open Stad Ultimate

Browser-based 3D open-world prototype using Three.js from CDN.

## Run locally
For module loading, use a local server, e.g. `python -m http.server 8000`, then visit http://localhost:8000.

## Docker
```
docker build -t open-stad-ultimate .
docker run --rm -p 8080:80 open-stad-ultimate
```
Open http://localhost:8080.

Controls: WASD/arrows, Shift sprint, E interact, F enter/exit vehicle, I inventory, M missions, H leave interior, R reset position, click mouse lock.

Prototype features: generated city blocks, roads, trees, beach/water, pedestrian NPCs, multiple cars, driveable vehicle, mission marker reward, shop menu, house entry/exit, garage vehicle selection, inventory panel, minimap, simple police pressure mechanic and HUD.

Note: Prototype rather than a finished commercial AAA game. Assets and systems are intentionally simple; collision handling, traffic, NPC schedules, persistence, full interior geometry and advanced mission logic are not implemented.
\nMobile touch controls: joystick left side for movement, buttons for interact, vehicle, sprint and inventory.\n\nSpawn fix: adjusted player spawn position and avatar/camera height to start on ground beside the central plaza.\n