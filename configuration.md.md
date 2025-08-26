# Configuration

All options are available through a **Cloth Config** screen in the Mods menu.

## What you can configure

### 1) Targets to connect with roads
RoadArchitect can connect more than just villages. You choose the list of **structures** and/or **structure tags** that should be linked by roads.

- **Structure IDs**: same identifiers used by `/locate structure`, e.g.:
  - `minecraft:village_plains`
  - `minecraft:pillager_outpost`
  - `minecraft:shipwreck`
- **Structure tags**: like `#<namespace>:<tag>`, e.g. `#yourpack:ra_targets`. Tags are defined in datapacks under `data/<namespace>/tags/worldgen/structure/`.

After changing the target list, **restart the world/server** to trigger a rescan and rebuild the network.

### 2) Localization
Multiple languages are bundled (ENG/RU/ES/FR/DE/ZH). Select your language in the game settings.

### 3) Keybinds
Keybinds (e.g., the debug screen default **H**) are configured in the standard **Controls** menu.

### 4) Multiplayer sync
Settings that affect scanning/generation should be consistent between the server and clients. Prefer treating the **server config** as the source of truth and inform players about required versions and settings.

## Example: add extra structures
1. Open **RoadArchitect** settings in-game.
2. Find the section containing the **list of structures/tags to connect**.
3. Add entries, for example:
   - `minecraft:pillager_outpost`
   - `minecraft:shipwreck`
   - `#yourpack:ra_targets`
4. Save and **restart the world/server** so the mod rescans targets and rebuilds the road network.

## Tips
- Use **tags** in a datapack to centrally manage targets (easier to share in modpacks).
- If you add many rare/far targets, consider adjusting scan radius/frequency (if available in your version) and keep an eye on performance.