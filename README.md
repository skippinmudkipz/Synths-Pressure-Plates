# Synth's Pressure-Plates

A lightweight Paper plugin for Minecraft 1.21 that adds **two new functional pressure plates** with variable redstone output based on the number of entities standing on them.

## Features

- **Two distinct pressure plates** with different behaviors:
  - **Wooden Entity Plate** — Counts only **living entities** (players, mobs, animals, villagers, etc.)
  - **Stone Entity Plate** — Counts **all entities** (living + items, arrows, armor stands, boats, etc.)
- Redstone signal strength = **number of entities** on the plate (1 to 15).
- Feels and behaves like a normal pressure plate but with smart entity counting.
- Lightweight and performant — only checks active plates.
- Easy crafting using familiar materials.
- Fully configurable.

## How It Works

- Craft and place the plates like any normal pressure plate.
- The plugin automatically detects them and starts tracking entities on top.
- Outputs a redstone signal from **0 to 15**, where the strength equals the current entity count.
- Signal updates smoothly in real time as entities step on or off the plate.
- Works with comparators for advanced redstone builds.

**Example:**
- 3 players + 2 cows on a **Wooden Entity Plate** → outputs signal strength **5**
- 8 items + 1 arrow on a **Stone Entity Plate** → outputs signal strength **9**

## Installation

1. Download the latest `.jar` from the {INSERT LINKS HERE} page.
2. Place the jar in your Paper server's `plugins/` folder.
3. Restart or reload the server.
4. Done!

**Requires:** Paper 1.21.4+ (tested on 1.21.11)

## Crafting Recipes

See the `recipes/` folder in this repository for instructional images.

## Commands & Permissions

*(Coming in v1.0)*

- `/spp give <wood|stone> [amount]` — Admin command to get plates
- Permission: `synthspressureplates.give`

## Configuration

A `config.yml` file will be generated on first run, allowing future customization such as:
- Update frequency
- Entity filtering options
- Maximum signal strength
- Visual/sound feedback

## Compatibility

- Minecraft 1.21.11
- Paper / Purpur (recommended)
- Works alongside other redstone and protection plugins

## Building from Source

```bash
git clone https://github.com/YOURUSERNAME/Synths-Pressure-Plates.git
cd Synths-Pressure-Plates
mvn clean package
