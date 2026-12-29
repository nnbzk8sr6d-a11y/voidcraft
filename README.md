# VOIDCRAFT — THE LAST WORLD (Browser Game Prototype)

A playable browser-based 3D voxel survival sandbox prototype built with HTML, CSS, JavaScript and Three.js.

## Run it
Because this project uses JavaScript modules loaded from a CDN, run it through a local web server rather than opening the HTML with `file://`.

### Easiest
1. Extract the ZIP.
2. Open the folder in VS Code.
3. Install the **Live Server** extension.
4. Right-click `index.html` → **Open with Live Server**.
5. The game opens in your browser. Internet is required for the Three.js CDN and Google Fonts.

You can also deploy the folder to GitHub Pages, Netlify or another static host.

## Controls
- WASD: move
- Mouse: look around (click game view to lock pointer)
- Space: jump; in Creative, fly upward
- Ctrl: fly downward in Creative
- Shift: sprint
- Left click: mine targeted block
- Right click: place selected block
- 1–9: select hotbar slot
- V: switch first/third-person camera
- E: inventory
- K: save world

On mobile, use the on-screen movement and mine/place controls. Touch movement is intentionally simplified in this prototype.

## Implemented
- 3D block terrain with procedural height variation and tree clusters
- First- and third-person camera modes
- Survival and Creative modes
- Block mining, resource collection and block placement
- Nine-slot hotbar and inventory panel
- Basic XP/level progression, health and hunger
- Day/night lighting cycle
- Basic nighttime shadow-creature encounters
- Local save/load for seed, inventory, player position, progress and player-placed blocks

## Current prototype limitations
This is a playable first prototype, not the full design brief yet. It uses a compact generated world and simple block collision/terrain approximation. LocalStorage saves only in the same browser/device. It does not yet have accounts, cloud saves, real multiplayer, crafting, full tool stats, chunk streaming, advanced biomes, bosses, portals, kingdoms, or server-side anti-cheat. Those require later development stages and a backend.

## Next development milestones
1. Improve voxel collision, terrain caves and chunk streaming.
2. Add crafting recipes, tools, equipment and full inventory management.
3. Add combat weapons, enemy AI, drops and boss phases.
4. Add multiple biomes, structures, dimensions and portal progression.
5. Add Node.js multiplayer server, accounts and cloud world persistence.
6. Add mobile touch joystick, controller support, audio and optimization.
