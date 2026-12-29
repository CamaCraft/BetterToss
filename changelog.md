# Changelog

## [1.0.5] - 2026-12-19

### Fixed
- New worlds no longer start with a dropped SecurityCraft Sentry and Simple Radio wire.

## [1.0.4] - 2026-12-09

### Added
- Strength makes throws faster and Weakness makes them slower. New server options: `strengthEnabled`, `strengthPerLevel`, `strengthMinMultiplier`, `strengthMaxMultiplier`.

## [1.0.3] - 2026-12-08

### Fixed
- Players resized with Pehkui throw, drop and catch items at the right speed.

## [1.0.2] - 2026-11-21

### Added
- Throwing discs and other items that fly at a fixed speed can be charged to fly further. New server option: `driveFixedSpeedProjectiles`.

### Changed
- A full charge throws slightly less far. `maxPowerMultiplier` is now 1.5 by default.

## [1.0.1] - 2026-11-15

### Added
- More modded items can be charged, such as Cardiac's life bottles, Spelunkery's pebbles and glowsticks, and IceCaves' ice balls.
- New server options for finding throwable items: `scanThrowableProjectiles`, `scanItemUses`, `learnThrowables`.

### Changed
- Tridents use their vanilla throw again. The new server option `tridents` turns charged trident throws back on.

### Fixed
- Letting go of a held Q no longer drops a second item.

## [1.0.0]

### Added
- Charged throws with a power bar. Aim steadies while you hold and gets shaky if you hold too long.
- Flicking the mouse on release bends the throw.
- Holding Q flings the selected item or the whole stack.
- Holding right-click catches a projectile, which you can throw back.
