# Better Toss!

A Forge 1.20.1 mod that overhauls throwing: charge your throws, flick to curve them, steady your aim, fling items with Q, and catch what others throw at you. Every hand-thrown projectile gets it: snowballs, eggs, ender pearls, XP bottles, splash and lingering potions, nearly every modded throwable, and tridents if you ask. Both sides.

Needs [Camafy](https://github.com/Camawama/Camafy) 0.1.13 or later (below 0.2): its hold-to-charge mechanic and the XP-bar slot the power bar is drawn in. GPL-3.0.

## Install

The jar and Camafy's into `mods` on the server and every client. Config: `config/bettertoss-client.toml` and `<world>/serverconfig/bettertoss-server.toml`.

## Features

### Charged throws
Click right-click and the item is thrown at once as a weak toss (eggs and snowballs can still be spammed); hold it a quarter of a second (`controls.useHoldTicks`) and a power bar sweeps in the XP bar's slot, and the throw's speed follows where the bar is when you let go (`throwing.minPowerMultiplier` to `maxPowerMultiplier`, 1.5). Tridents are vanilla's (their own draw, Loyalty and Riptide) unless the server's `tridents` takes them over. Switch `throwing.chargedThrowsEnabled`.

### Flicks
Flick the mouse as you release and the throw picks up that motion: up to lob it high, sideways to curve it (`flick`: `flickThresholdDegrees`, `flickStrength`, `maxFlickDegrees`, `flickWindowMs`).

### Focus and strain
A quick click or an early release has a wide spread that narrows over the first two seconds of a hold, with a slight FOV narrowing (`focus`: `focusTicks`, `minInaccuracyDegrees`, `maxInaccuracyDegrees`, `focusFovMultiplier`). Hold on too long and the hand gets shaky, like a spear held out too long: steady at first, trembling after about two seconds, shaking clearly by five, and the throw scatters more the shakier it gets (`strain`: `steadyTicks` 40, `shakyTicks` 100, `maxInaccuracyDegrees`; the client's `strain.handTremble`). The tremble is Camafy's shared hold mechanic, the same as Nice Catch's casts.

### Throw animations
A wind-up pose while charging and a whip on release, in first person and for everyone watching (`animation.firstPersonAnimations`, `thirdPersonPoses`).

### Fling with Q
Tap the drop key to drop an item as in vanilla; hold it (`controls.dropHoldTicks`) to charge a fling. Stacks are heavy: a whole stack (Ctrl+Q) flies much less far than one item, and the bar shows how much reach the weight leaves (`dropThrow`: `fullStackSpeedMultiplier`, `stackWeight`, `stackWeightCurve`).

Strength and Weakness: each level of Strength adds 15% to every throw's speed (charged, tapped, re-thrown catches, flung items and stacks), each level of Weakness takes 15% off, between 0.5x and 1.6x (`dropThrow`: `strengthEnabled`, `strengthPerLevel`, `strengthMinMultiplier`, `strengthMaxMultiplier`).

### Catching
Hold the catch key (right-click by default; key `Catch Projectile (hold)`) as a projectile comes at you and you catch it: a caught egg doesn't crack, a caught pearl never teleports its thrower. The projectile stays a projectile in your hand and must be thrown before you can do anything else; logging out drops it. Arrows, fireballs and the like are blacklisted (`catch`: `catchRadius`, `catchConeDegrees`, `catchCooldownTicks`, `blockArrows`, `blockHurtingProjectiles`, `allowSelfCatch`, `requireEmptyHand`, `dropOnDeath`; the entity tags `#bettertoss:catchable` and `#bettertoss:uncatchable`).

### Resized players (Pehkui)
A player Pehkui made larger or smaller throws, drops, flings and catches at real speeds: the throw's speed, the shooter's inherited motion and a caught projectile's place in the hand are converted through Camafy's `EntityScale`, so a giant's throw is not slowed twice nor a tiny player's sped up twice. Nothing to set.

### Which items throw
Nothing is replaced: a charged throw runs the item's own `use()` on the server and rescales the projectile it spawns, so items that extend the vanilla throwable classes work as they are. The rest are found at every world start before anyone throws: every misc entity type is created once (never spawned) and a thrown-item projectile names the item it shows (`scanThrowableProjectiles`), then the right-click code of every modded item's class is read as data, nothing loaded or run, and an item whose code makes a projectile when it is a thing thrown, not a thing that shoots, is taken (`scanItemUses`; a disc or knife that comes back is taken, a tool that casts on a line is not). One the scan misses is learned from its first throw and saved with the world (`learnThrowables`). A projectile that holds its own speed is carried further along its heading each tick while a charge asks for more (`driveFixedSpeedProjectiles`). The item tags `#bettertoss:throwable` and `#bettertoss:not_throwable`, and the lists `throwableItems` and `throwableBlacklist`, add or keep out anything.

## Configuration

`config/bettertoss-client.toml`: `bar` (`showBar`, `chargeMode`, `chargeSweepTicks`, `barShake`, `showHints`: the one-line tips, off), `flick`, `focus`, `strain.handTremble`, `animation`, `controls` (`useHoldTicks`, `dropHoldTicks`, `lockInputWhileHolding`), `meta.configVersion`. `<world>/serverconfig/bettertoss-server.toml`: `general` (`enabled`), `throwing` (the power range, `maxSpeed`, `speedBonus`, `inheritShooterMotion`, `throwCooldownTicks`, `throwKick`, `tridents`, the scans and the learner), `flick`, `focus`, `strain`, `dropThrow`, `catch`, `meta.configVersion`. Values nobody changed follow the mod when a default is retuned (the file's `configVersion`); values you changed are kept.

## Building

Java 17, Forge 1.20.1: `./gradlew build` after Camafy's `./gradlew publishToMavenLocal`; the jar lands in `build/libs`. Server and client need the same version (network protocol 4).

## Licence

GPL-3.0 (`LICENSE.txt`).
