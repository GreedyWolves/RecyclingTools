# Changelog

All notable changes to the RecyclingTools mod will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned Features
- Recycling of ruined swords from ruins (gladius, arming sword, claymore, sabre) and the forlorn sword
- Configurable metal bit quantities via config file
- Optional stick recovery from dismantling as separate recipes
- Support for modded metals from other mods
- Recipe adaptation based on tool durability (more recovery for less worn tools)

## [1.9.0] - 2026-12-29

### Added
- Optional [Config Lib](https://mods.vintagestory.at/configlib) support: turn off recipe groups you don't want (metal tools, flint tools, containers, extra recipes). Without it, all recipes stay enabled.

### Fixed
- `generate_recycling.py` no longer fails with a `NameError`

### Technical
- All recipes that can be turned off now have an explicit `"enabled": true`, because Config Lib can only change values that already exist

## [1.8.2] - 2026-12-27

### Added
- Shears recycling (all metals): place a chisel above the shears to get 6 metal scrap, or 8 with a steel chisel.

### Fixed
- Chisel tiers work again on Vintage Story 1.22. The game treated every chisel the same in most recycling recipes, so:
  - steel chisels gave no bonus metal and wore out as fast as other chisels,
  - low-tier chisels could cut metals above their tier (e.g. a copper chisel could recycle steel tools).

### Technical
- Chisel ingredients in all metal recipes now have their own `name`. Since VS 1.22 the game clears `allowedVariants` on every ingredient when it expands a named wildcard such as `{metal}`, which removed the chisel tier restriction.

## [1.8.1] - 2026-12-27

### Fixed
- Flint chips handbook page now shows the correct hammer durability cost (10)

## [1.8.0] - 2026-12-26

### Added
- Hammer 20 steel bits or 20 blister steel bits into a blister steel ingot (hammer placed above the stack, costs 20 hammer durability). The ingot still has to be refined into steel on the anvil, as in vanilla.
- xSkills compatibility: metal bits can now be heated in the forge (one at a time), so they can be used for xSkills bit forging. Only active when xSkills Fork (`xskillsfork`) is installed.

## [1.7.1] - 2026-12-15

### Fixed
- Recipe conflict for the blackguard sword: it was listed both as a metal bit source and a scrap source with the same chisel and layout. Finished swords now only dismantle into metal scrap.
- Iron short blade heads can now be recycled with iron, meteoric iron and steel chisels (previously bronze chisels only).

### Changed
- Removed non-existent silver/gold variants from falx blade head recycling.

## [1.7.0] - 2026-12-15

### Added
- Chop debarked logs, log quads, debarked log quads and their corner variants into firewood with an axe (axe placed above the block).
  - Regular wood: 4 firewood; kapok, purpleheart, ebony: 3 firewood; aged wood: 4 aged firewood — same yields as vanilla logs.
  
## [1.6.2] - 2026-12-02

### Fixed
- Tools could be accidentally dismantled (e.g. a hammer) when combined with a chisel in the crafting grid in an unintended layout.

### Changed
- Tool dismantling recipes are no longer shapeless: place the chisel **above** the tool in the crafting grid.

## [1.6.1] - 2026-12-01

### Fixed
- Crash when opening the handbook page of the iron short blade head (VS 1.22): the recycling recipe used an unresolved `{metal}` placeholder in its output.
- Short sword recipes now target `blade-blackguard-iron` — the short blade item was renamed in VS 1.22, so the old recipes never matched.
- Replaced single-variant wildcards with exact item codes in short blade / blackguard recipes.

## [1.6.0] - 2026-11-29

### Added
- Recipe to disassemble unfired bricks back into clay

### Changed
- Tool dismantling now requires the chisel to be placed above the tool (recipes are no longer shapeless)

### Fixed
- Hammer no longer gets dismantled when used with a chisel in other recipes (e.g. stone bricks)
- Blackguard shortsword recycling now uses the correct item code from VS 1.22 (`blade-blackguard-iron`)
- Removed missing texture warning for metal scrap shape

## [1.5.0] - 2026-11-01

### Added
- Crowbar recycling (all metals) – new tool from VS 1.22
- Metal tongs recycling (all metals) – new tool from VS 1.22
- Cleaver head recycling into metal bits – cleavers now have separate heads in VS 1.22

### Changed
- Updated game compatibility to Vintage Story 1.22.0+
- Iron and steel spears (new in VS 1.22) are supported by existing spear recycling recipes

### Technical
- Build project retargeted to .NET 8

## [1.4.4] - 2025-09-11

### Changed
- Updated game compatibility to Vintage Story 1.21.0+
- Fixed mod compatibility issues with newer game versions

### Technical
- Updated dependencies from 1.20.10 to 1.21.0 for broader version support

## [1.4.3] - 2025-07-05

### Fixed
- **Economic exploit fix**: Corrected helve hammer dismantling from yielding 3 hammer heads to 1 hammer head
- **Recipe code fix**: Fixed scythehead recycling recipe using incorrect spearhead code instead of scythehead
- **Recipe positioning**: Improved stonepath crafting with distinct horizontal/vertical patterns

### Added
- **Stonepath to stairs**: New crafting option - shovel placed horizontally next to stonepath creates stairs
- **Enhanced stonepath crafting**: Clear distinction between slab creation (vertical) and stair creation (horizontal)

### Technical
- Fixed tool_dismantling.json quantity exploit (quantity: 3 → 1)
- Corrected item codes in scythehead_recycling.json (spearhead-* → scythehead-*)
- Updated stonepath recipes with proper shapeless settings for position-dependent crafting

## [1.4.2] - 2025-06-23

### Fixed
- Fixed incorrect item codes in tool recycling recipes
- Corrected recipe files to use complete tool names instead of tool parts
- Fixed recipes for axes, saws, scythes, spears, and knives
- Ensured all tool recycling recipes load properly without errors

### Technical
- Renamed recipe files to match actual in-game tool codes
- Updated from tool parts (axehead, sawblade) to complete tools (axe-felling, saw)

## [1.4.1] - 2025-06-23

### Added
- **Stonepath splitting recipes**: Convert full stone paths into slabs using shovels
  - Premium option: shovel + soil + stonepath → 2 slabs (no material loss)
  - Budget option: shovel + stonepath → 1 slab (50% material loss)
- **Recipe grouping system**: All recycling recipes now grouped by tool type for better UI organization

### Improved
- **Enhanced UI experience**: Recipes are now logically grouped in the crafting interface
  - Group 1320: Copper chisel recipes
  - Group 1321: Bronze chisel recipes  
  - Group 1322: Iron chisel recipes
  - Group 1323: Steel chisel recipes
- **Better recipe discoverability**: Players can easily see all available options for each tool type
- **Cleaner crafting interface**: Reduced clutter by grouping related recipes together

### Technical
- Added `recipeGroup` properties to all recycling recipes for consistent UI presentation
- Organized recipes by tool compatibility rather than output type

## [1.4.0] - 2025-06-18

### 🚨 Breaking Changes
- **Removed tool dismantling exploit**: Tools can no longer be dismantled into parts and reassembled at full durability
- **Replaced two-stage recycling system**: Direct tool recycling now bypasses intermediate tool parts

### Added
- **New item: Metal Scrap** - intermediate recycling product for all metal tools
- **Direct tool recycling system**: Tools are now recycled directly into metal scrap using chisels
- **Conversion recipe**: 2 metal scraps → 1 metal bit for final processing
- **Material hierarchy preservation**: Higher-tier chisels provide better efficiency and durability

### Changed
- **Recycling economics rebalanced**: 
  - Complete tools yield 50% less metal than processing individual parts would have
  - Recovery rates now range from 10-25% of original crafting cost (1 ingot = 20 metal bits)
  - Steel chisels provide +1-2 bonus scrap and consume less durability
- **Tool recycling philosophy**: Shifted from "repair alternative" to "salvage system"
- **Recipe organization**: All tool recycling now follows consistent chisel + tool → metal scrap pattern

### Removed
- **Tool dismantling recipes**: No longer possible to dismantle complete tools into reusable parts
- **Exploit prevention**: Eliminates the ability to "repair" tools by dismantling and reassembling

### Technical Details
- Metal scrap uses ingot textures with custom transforms for visual consistency
- Recipes organized by metal tier compatibility (copper/bronze/iron/steel chisels)
- Balanced durability costs: 2-6 points per recycling operation depending on chisel quality
- All recipes support shapeless crafting for user convenience

### Balance Notes
- **Recovery rates by tool type**:
  - Arrows: ~22% (cost: 2.2 metal bits from 9 per ingot)
  - Hammers: ~20% (cost: 20 metal bits, recover 4)
  - Axes/Pickaxes/Shovels: ~15% (cost: 20 metal bits, recover 3)
  - Knives/Small tools: ~10% (cost: 20 metal bits, recover 2)
- Steel chisel efficiency bonus encourages skill progression
- System designed to make recycling valuable but not exploitable

### Why This Change?
This update addresses community feedback about an unintended exploit where players could effectively "repair" tools by dismantling them into parts and reassembling at full durability. The new system maintains the core recycling functionality while ensuring it serves its intended purpose as a salvage mechanism rather than a repair alternative.

### Migration Notes
- Existing tool parts (axeheads, hammerheads, etc.) can still be recycled using the old part-based system
- No existing saves will be broken, but the dismantling recipes are no longer available
- Players are encouraged to process any stockpiled damaged tools through the new direct recycling system

## [1.3.1] - 2025-06-15

### Fixed
- Fixed missing copper variant in hammer dismantling recipe - copper hammers can now be dismantled
- Added missing spear dismantling recipe to recover spearheads  
- **Fixed axe disappearing when dismantling hammers and helve hammers** - axes now properly lose durability instead of being consumed
- All basic metal tools can now be properly dismantled and recycled

### Technical
- Added missing `isTool: true` and `toolDurabilityCost` properties to hammer dismantling recipes
- Ensured consistent tool behavior across all dismantling operations

## [1.3.0] - 2025-05-22

### Added
- **Metal Recovery System**: Comprehensive metal recycling system for tools and tool parts
  - Two-stage recycling process: First dismantle tools to recover parts, then process parts to recover metal bits
  - Support for various tools including knives, axes, swords, pickaxes, and more
  - Material hierarchy respect: Base metal tools can only be processed with equal or higher hardness chisels
  - Balanced recovery rates: 
    - Small items (arrowheads): 1-2 metal bits 
    - Medium items (knife blades, axe heads): 3-5 metal bits
    - Large items (helve hammer heads): 8-10 metal bits
    - Very large items (anvil parts): 15-20 metal bits
  - Steel chisels provide better efficiency with less durability cost and more recovered material

### Features
- Appropriate naming and labels for all recycling recipes
- Consistent recipe format for easy mod maintenance and expansion
- Economic balance to ensure recycling remains valuable but not exploitable
- Integration with xSkills mod forging mechanics 
- Durability transfer from tools to recovered parts

### Technical
- Organized recipe structure in JSON files
- Consistent use of tool durability costs based on metal hardness
- Standardized metal type handling for all supported metals
- Simplified recipe structure for easier maintenance

### Balance
- Recovery rates adjusted based on original crafting costs
- Steel chisel bonus for skilled crafters (+1 to +5 metal bits depending on item size)
- Balanced durability costs for processing tools

### Known Issues
- Tool dismantling with the same tool type (e.g., axe to axe) can cause conflicts and requires using different tools for dismantling

## [1.2.1] - 2025-05-18

### Added
- Flint spearhead recycling: 1 flint spearhead → 3 flint chips
- Flint arrowhead recycling: 2 flint arrowheads → 1 flint chip

## [1.2.0] - 2025-05-14

### Added
- **Container Recycling System**
  - Linen sack recycling: knife → 2 flaxtwine, shears → 3 flaxtwine
  - Hunterbag recycling with material choice: knife → cattailtops, shears → hide pelts
  - Backpack recycling: recover leather with different efficiency (knife vs shears)
  - Normal backpack: knife → 3 leather, shears → 5 leather
  - Sturdy backpack: knife → 4 leather, shears → 6 leather

### Features
- Shears generally more efficient than knives for container recycling
- Shapeless crafting for user convenience
- Approximately 50% material recovery rate with shears

## [1.1.0] - 2025-05-14

### Added
- **Flint Tool Recycling System**
  - New item: Flint Chips - small fragments of flint for recycling
  - Hammer-based salvaging of flint tools and weapons
  - Calcining process: flint chips → calcined flint → powder → silica dust
  
### Recipes Added
- 1 flint axe → 3 flint chips
- 1 flint spade → 3 flint chips  
- 1 flint knife → 3 flint chips
- 1 flint hoe → 3 flint chips
- 1 flint spear → 3 flint chips
- 2 flint arrows → 1 flint chip
- 6 flint chips → 1 calcined flint (via smelting)

### Features
- Support for both regular flint and bone-hafted flint tools
- Hammer durability cost: 20-30 per salvage operation
- Flint chips can be processed same as regular flint (popping → grinding)
- Full handbook documentation for all recipes

### Known Issues
- Flint chips from damaged tools may not stack properly with those from pristine tools
- Workaround: Use separate stacks or combine through crafting

## [1.0.1] - 2025-05-11

### Fixed
- Fixed mod packaging issues causing incorrect directory structure on Linux servers
- Paths in the ZIP archive now use forward slashes for cross-platform compatibility
- Added MSBuild project file (.csproj) for consistent packaging

### Added
- MSBuild-based packaging system for reliable cross-platform deployment
- .editorconfig for consistent file formatting

### Technical Details
- Implemented automated build and packaging using dotnet CLI
- Package structure now compatible with both Windows and Linux servers

## [1.0.0] - 2025-05-11

### Added
- Initial release of RecyclingTools mod
- Helve hammer dismantling recipe (axe + helve hammer → hammer head)
- Metal salvaging from hammer heads (chisel + hammer head → 20 metal bits)
- Metal salvaging from pounder caps (chisel + pounder cap → 10 metal bits)
- Support for all metal types: tin bronze, bismuth bronze, black bronze, iron, meteoric iron, and steel
- Tool durability cost for salvaging operations (50 durability per use)
- Mod icon and basic documentation

### Technical Details
- Uses `allowedVariants` for metal type restrictions
- Implements variable substitution with `{metal}` syntax
- Content-only mod (no C# code required)
- Compatible with Vintage Story 1.20.10+