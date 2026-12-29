# RecyclingTools

A Vintage Story content mod that lets you recycle worn-out or outdated equipment instead of throwing it away. Recover metal from tools and tool heads, salvage flint, leather and fibers, and turn leftover building blocks back into useful resources.

## Features

- **Metal tool heads → metal bits** – smash unused heads with a chisel
- **Finished metal tools → metal scrap → metal bits** – dismantle complete tools
- **Helve hammer → helve hammer head** – take a helve hammer apart with an axe
- **Flint tools → flint chips** – break flint tools and arrows with a hammer
- **Backpacks, hunter's bag, linen sack → leather, pelt, twine, cattail tops**
- **Unfired bricks → clay**
- **Stone paths → slabs and stairs**
- **Debarked logs, log quads and corners → firewood** – for charcoal production
- **Steel bits → blister steel ingot** – hammer 20 steel or blister steel bits into an ingot
- **xSkills: metal bits in the forge** – heat metal bits for xSkills bit forging

All metal recipes work with copper, tin bronze, bismuth bronze, black bronze, gold, silver, iron, meteoric iron and steel – where the vanilla item exists in that metal.

## How to use

Most recipes are a 1×2 vertical pattern in the crafting grid: **the tool goes above the item**.
The order matters – this prevents accidentally dismantling a tool you only wanted to use.

```
[ tool ]     chisel / axe / hammer / shovel
[ item ]     what you want to recycle
```

The tool loses durability with each use.

## Recipes

### Metal tool heads → metal bits

Chisel above a tool head. The chisel tier limits which metals you can work, and a steel chisel recovers more metal and wears less.

| Chisel | Can recycle | Durability cost |
|---|---|---|
| Copper | copper, bronzes, gold, silver | 5 |
| Bronze (tin, bismuth, black) | + iron | 5 |
| Iron / meteoric iron | + meteoric iron, steel | 5 |
| Steel | all | 2 |

| Head | Metal bits | With steel chisel |
|---|---|---|
| Axe, pickaxe, shovel, hoe, hammer, saw blade, scythe, knife blade, cleaver, prospecting pick, spear, falx blade | 4 (axe: 6) | 5 (axe: 8) |
| Arrowhead | 1 | 2 |
| Pounder cap | 8–10 | 11 |
| Helve hammer head | 19 | 21 |
| Short blade head (iron) | 4 | 5 |

### Finished metal tools → metal scrap

Chisel above a complete tool: axe, pickaxe, shovel, hoe, hammer, saw, scythe, knife, cleaver, prospecting pick, spear, shears, wrench, crowbar, metal tongs, falx and blackguard sword.

The same chisel tiers and durability costs apply as for tool heads (see the table above).

- Produces **6 metal scrap** (8 with a steel chisel), arrows give 1 (2)
- **2 metal scrap → 1 metal bit** (crafting grid)

Dismantling a finished tool returns a bit less metal than recycling a loose head – the handle and fittings are lost.

### Helve hammer → helve hammer head

Axe above a helve hammer → 1 helve hammer head (axe durability cost: 5).

### Flint tools → flint chips

Hammer above a flint item (hammer durability cost: 10):

| Item | Flint chips |
|---|---|
| Axe, shovel, knife, hoe, spear, spear head | 3 |
| 2 arrows / 2 crude arrows / 2 arrowheads | 1 |

Flint chips can be processed further: pop them in a firepit, then grind in a quern to get silica dust.

### Containers → materials

Shears or knife together with the item (any order). Shears recover more.

| Item | With shears | With knife |
|---|---|---|
| Backpack | 5 leather | 3 leather |
| Sturdy backpack | 6 sturdy leather | 4 sturdy leather |
| Hunter's bag | 1 small pelt | 8 cattail tops |
| Linen sack | 3 flax twine | 2 flax twine |

### Unfired bricks → clay

1 unfired brick (blue, fire or red clay) → 4 clay of the same type.

### Stone paths → slabs and stairs

- Shovel **above** a stone path → 1 stone path slab
- Shovel **left of** a stone path → 1 stone path stairs
- Shovel + soil + stone path (any order, 2×2) → 2 stone path slabs

### Wood → firewood

Axe above a debarked log, log quad, debarked log quad, or any of their corner variants:

| Wood | Result |
|---|---|
| Regular wood | 4 firewood |
| Kapok, purpleheart, ebony | 3 firewood |
| Aged wood | 4 aged firewood |

Same yields as chopping regular logs in vanilla.

## Installation

1. Download the latest release from the [Mod DB](https://mods.vintagestory.at/) or the [GitHub releases](https://github.com/GreedyWolves/RecyclingTools/releases)
2. Place the ZIP file in your Vintage Story `Mods` folder
3. Start the game

## Configuration (optional)

All recipes are enabled by default. To turn some of them off, install [Config Lib](https://mods.vintagestory.at/configlib) and change these settings in its in-game window:

| Setting | Recipes |
|---|---|
| Metal tool recycling | metal tools, tool heads, helve hammers |
| Flint tool recycling | flint tools and arrows |
| Container recycling | linen sack, hunter's bag, backpacks |
| Extra recipes | stone paths, unfired bricks, firewood, steel bits |

Reload the world (or restart the server) to apply changes. On a server, only admins can change them. Turning metal scrap into metal bits always stays enabled.

## Compatibility

- Vintage Story **1.22**
- Content-only mod (JSON recipes and items) – safe to add to existing worlds
- Required on both server and client

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full version history.

## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

## Author

Created by Potusek · [GreedyWolves](https://github.com/GreedyWolves)
