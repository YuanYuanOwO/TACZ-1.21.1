# Sync with upstream MCModderAnchor/TACZ 1.21.1

Merged upstream `1.21.1` through `3d994ee` (`1.2.0-hotfix2`). This adopts the official NeoForge 1.21.1 implementation, including the new guns/content, rendering refactor, universal gun-pack converter and upstream bug fixes.

Port-specific changes retained:

- Modrinth / CurseForge / GitHub publishing configuration
- Port README and changelog
- CME mitigation for synced entity data (#85)
- Guard for `KeyConfig` access in `AimKey` during startup/teardown

## Previous port release

- Slightly optimized code for better performance
- Backported a vulnerability fix from upstream
- Fixed a crash related to the bullet entity
- Fixed an issue where some blocks had incorrect rendering bounding boxes
- Maybe fixed some CME crashes
