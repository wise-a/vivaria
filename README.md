# **Envivetum V8.0** *(formerly Vivaria)*

**Envivetum** is a lightweight, single-file browser 2D sandbox survival game inspired by *Terraria* and *Minecraft*. Built entirely in HTML5 Canvas and Vanilla JavaScript (with procedural Web Audio SFX and zero external image/audio assets), it features seeded procedural worlds with caves, dynamic lighting, fluid and thermal automata, tool progression, crafting stations, wildlife, mobs, and survival mechanics.

## **How to Run**

Download or open `index.html` in any modern web browser (Chrome, Firefox, Edge, Safari). No build step, server, or internet connection is required.

## **Controls**

| Action | Key / Input | Description |
| :--- | :--- | :--- |
| **Move** | `A`/`D` or `Left`/`Right` | Walk left/right (auto-steps 1-tile ledges). |
| **Jump / Swim / Climb** | `Space`, `W`, or `Up` | Jump on land, swim up in water, or climb ladders. |
| **Drop / Climb Down** | `S` or `Down` | Drop through wooden platforms or climb down ladders. |
| **Mine / Attack / Fish** | `Left Click` (Hold) | Hold to mine blocks (with progress cracks), attack mobs, or catch swimming fish. |
| **Place / Use / Eat** | `Right Click` (Hold) | Place blocks, open doors/chests, interact with stations, scoop/pour water, or eat food. |
| **Toggle Mode** | `E` (or click HUD pill) | Switch Left Click between **Mine** and **Build** modes (handy for trackpads). |
| **Select Hotbar Slot** | `1`–`9` or `Mouse Wheel` | Switch active hotbar item. |
| **Crafting & Smelting** | `C` | Open/Close the Crafting modal (pauses game). |
| **Backpack** | `I` | Open/Close full Backpack to assign items to the active hotbar slot. |
| **Minimap** | `M` | Toggle the fog-of-war minimap. |
| **Pause / Save Menu** | `Esc` or `P` | Open/Close Pause menu (Save, Load, Export/Import JSON, New World + Seed). |

## **Features**

* **Seeded Procedural Worlds:** Shareable world seeds across three sizes (**Standard** `160×72`, **Large** `280×96`, **Massive** `480×128`), generating Forest, Desert, and Snow biomes, surface lakes, procedural underground caves, deep lava pools, bedrock floor, and abandoned mineshafts with loot chests.
* **Tool Progression & Block Hardness:**
  * Blocks have hardness values and require tool tiers (**Wood → Stone → Gold → Diamond** Pickaxes for Stone/Coal, Gold, Diamond, and Obsidian).
  * **Axes** fell entire connected tree trunks and drop **Tree Saplings** that regrow over time.
  * **Swords** deal increased damage to nighttime **Slimes** and underground **Cave Bats**.
* **Crafting Stations & Storage:**
  * Craft basics by hand; stand near a **Workbench**, **Campfire**, or **Furnace** to unlock advanced tools, building blocks, smelting, and cooking.
  * **Storage Chests** (both world-gen loot chests and player-crafted chests) support taking/storing single items (`Click`), full stacks (`Shift+Click`), or `Take All`, and refund contents if mined.
* **Survival & Environment:**
  * **HP, Fall Damage & Oxygen:** Watch your breath meter underwater and avoid high falls or lava.
  * **Campfire Warmth & Healing:** Snow biomes chill you at night on the surface; standing near a Campfire warms you up and slowly restores HP.
  * **Wildlife & Food:** Catch swimming fish in lakes or forage Snow Berries; cook Raw Fish at a Campfire or Furnace for higher healing.
* **Dynamic Lighting, Time & Weather:**
  * Synced 24-hour clock with persistent day counter, sun/moon sky arc, twinkling stars, surface-level fog, and viewport-culled underground lighting from Torches, Campfires, Furnaces, and Lava.
  * Biome-aware weather (**Rain**, **Snow**, **Sandstorm**) that dampens dirt into mud or dusts terrain with snow.
* **Cellular Automata:** Falling sand, water cascading over ledges and extinguishing campfires, Water + Lava forming **Obsidian**, Ice melting near heat sources, water freezing in Snow biomes at night, grass spreading back onto exposed dirt, leaf decay, and automatic refunding of unsupported torches/plants.
* **Save System:** Save/Load to browser `localStorage` (`envivetum_save_v2`, with automatic fallback loading for legacy `vivaria_v18` saves) plus `.json` Export and Import.

## **Crafting & Smelting Recipes**

| Category | Item | Yield | Station | Ingredients |
| :--- | :--- | :---: | :--- | :--- |
| **Basic** | Wood Planks | 4 | Hand | 1 Raw Wood |
| **Basic** | Sticks | 4 | Hand | 2 Wood Planks |
| **Basic** | Torches | 6 | Hand | 1 Stick + 1 Coal Ore |
| **Basic** | Campfire | 1 | Hand | 2 Raw Wood + 2 Sticks + 1 Coal Ore |
| **Basic** | Workbench | 1 | Hand | 4 Wood Planks |
| **Basic** | Furnace | 1 | Workbench | 8 Stone + 2 Coal Ore |
| **Build** | Wood Platform | 4 | Hand | 2 Wood Planks |
| **Build** | Ladder | 4 | Hand | 4 Sticks |
| **Build** | Wood Door | 1 | Workbench | 4 Wood Planks |
| **Build** | Storage Chest | 1 | Workbench | 6 Wood Planks |
| **Build** | Empty Bucket | 1 | Workbench | 4 Stone + 2 Wood Planks |
| **Tools** | Wood Pickaxe / Axe | 1 | Hand | 3 Wood Planks + 2 Sticks |
| **Tools** | Wood Sword | 1 | Hand | 2 Wood Planks + 1 Stick |
| **Tools** | Stone / Gold / Diamond Pickaxe & Axe | 1 | Workbench | 3 Material (Stone / Gold Ingot / Cut Diamond) + 2 Sticks |
| **Tools** | Stone / Gold / Diamond Sword | 1 | Workbench | 2 Material (Stone / Gold Ingot / Cut Diamond) + 1 Stick |
| **Smelt** | Gold Ingot | 1 | Furnace | 1 Gold Ore + 1 Coal Ore |
| **Smelt** | Cut Diamond | 1 | Furnace | 1 Diamond Ore + 1 Coal Ore |
| **Smelt** | Glass | 2 | Furnace | 2 Sand + 1 Coal Ore |
| **Smelt** | Cooked Fish | 1 | Campfire / Furnace | 1 Raw Fish |
