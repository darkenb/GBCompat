# Changelog

## 1.0.3

- Fixes GenesisBook on game version 0.10.35.29642: its mega assembler patch for belt-path building (BuildTool_Path.DeterminePreviews) no longer matched the game code and failed to load. Every later mod that patched the same method failed with it; Auxilaryfunction, for example, then stopped during start-up and filled the log with NullReferenceExceptions every frame.

## 1.0.2

- Fixes an IndexOutOfRangeException in the item filter (UILootFilter): with the wider pages the mouse could point past the last slot.

## 1.0.1

- Fixes an error in the main menu: after a while the Dark Fog in the menu's background scene could stop the game with a NullReferenceException in StarmapGPUInstancingManager.

## 1.0.0

- First release, for GenesisBook 3.2.3 on game version 0.10.35: the vein, gamma generator, birth star, item filter, settings and grid position changes of ProjectGenesis 3.2.4, and its fix for an error when switching games.
