# Changelog

## 1.0.7

- Removed the SetPlanetTheme workaround for Galactic Scale 2.81.7. Galactic Scale 2.81.8 restores the public hook used by GenesisBook.

## 1.0.6

- Fixed an ambiguous SetPlanetTheme lookup at GenesisBook startup with Galactic Scale 2.81.7. The fix also runs when the Astral bridge is active.

## 1.0.5

- Works with Astral: Astral brings its own GenesisBook 3.2.3 fixes. When it is installed, this mod only adds its main menu fix, so the two no longer patch the same methods twice. This fixed Astral's item filter patch, which failed to load next to this mod (`Failed to patch UILootFilter::_OnUpdate`).

## 1.0.4

- Hardened transpilers in `Upstream`: use long-form `OpCodes.Br` (instead of `OpCodes.Br_S`) while preserving branch labels in `RemoveVeinPositionBias`, move branch labels onto the inserted `ldarg.0` in `UILootFilter` `RowLength` and `SetMaterialProps`, and fail fast with explicit `InvalidOperationException` when expected IL patterns (`IsValid`) are missing.
- `UILootFilter`: use `Math.Max`-style tracking for `tabIndex`, guard null `allTabs` / `Tabs` / destroyed tab buttons, and guard `tableID?.Length >= 2` in `ImportJson` postfix.
- Detach `AppDomain.CurrentDomain.AssemblyLoad` in `OnDestroy()`.
- Updated `README.md` Galactic Scale compatibility note for 2.81.6.

## 1.0.3

- Fixes GenesisBook on game version 0.10.35.29642: its mega assembler patch for belt-path building (BuildTool_Path.DeterminePreviews) no longer matched the game code and failed to load. Every later mod that patched the same method failed with it; Auxilaryfunction, for example, then stopped during start-up and filled the log with NullReferenceExceptions every frame.

## 1.0.2

- Fixes an IndexOutOfRangeException in the item filter (UILootFilter): with the wider pages the mouse could point past the last slot.

## 1.0.1

- Fixes an error in the main menu: after a while the Dark Fog in the menu's background scene could stop the game with a NullReferenceException in StarmapGPUInstancingManager.

## 1.0.0

- First release, for GenesisBook 3.2.3 on game version 0.10.35: the vein, gamma generator, birth star, item filter, settings and grid position changes of ProjectGenesis 3.2.4, and its fix for an error when switching games.
