# Better Toss!

A Forge mod for Minecraft 1.20.1 that overhauls throwing. Charge a throw, curve it with a flick of the mouse, fling items with Q and catch what others throw at you.

## Features

- Right-click for a light toss. Hold it to charge: a power bar replaces the XP bar, and the throw is as strong as the bar when you let go.
- Flick the mouse as you let go to bend the throw. Flick up for a lob, sideways for a curve.
- Your aim steadies over the first two seconds of a charge. Hold it longer and your hand starts to shake.
- Tap Q to drop an item. Hold Q to fling it, or Ctrl+Q to fling the whole stack. Big stacks don't fly as far.
- Hold right-click to catch a projectile coming at you. You have to throw it before you can do anything else.
- Strength makes your throws faster. Weakness makes them slower.
- Giant and tiny players from Pehkui throw at the right speed.

You can charge snowballs, eggs, ender pearls, XP bottles, splash and lingering potions, and most throwable items from other mods. Tridents keep their vanilla throw unless the server turns on `tridents`. Arrows and fireballs can't be caught by default.

## Installation

Better Toss needs Forge 47.4 or later and [Camafy](https://github.com/CamaCraft/Camafy) 0.1.13 or later. Put both jars in the `mods` folder of the server and of every client, in the same versions.

## Configuration

- `config/bettertoss-client.toml` has the power bar, hold times, flicks and animations.
- `<world>/serverconfig/bettertoss-server.toml` has throw power, accuracy, flinging, catching and tridents.

Every option is explained in the file. You can change the catch key under "Better Toss!" in the controls menu.

Modpacks can use tags to choose what is charged or caught:

- Items: `bettertoss:throwable` and `bettertoss:not_throwable`
- Entity types: `bettertoss:catchable` and `bettertoss:uncatchable`

## Building

You need Java 17. Run `./gradlew publishToMavenLocal` in Camafy first, then `./gradlew build` here. The jar is in `build/libs`.

## License

GPL-3.0, see [LICENSE.txt](LICENSE.txt).
