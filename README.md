# Keep the Shovel

A mod for [Triforge](https://github.com/marklapointe/Triforge). In the original game, the flute takes the shovel's place. With this
mod you keep both: once you have the flute, the shovel is an item of its own.

It also brings two things from the Game Boy Advance version: digging up and down, and finding rupees and hearts now and then.

![Link digging up, down, left and right](docs/four-directions.png)

## Install

Download [`KeepTheShovel-1.1.1.tfmod`](https://github.com/marklapointe/Triforge-KeepTheShovel/raw/main/download/KeepTheShovel-1.1.1.tfmod) and add it in the Triforge launcher and tick it in your profile. It needs Triforge 1.0.0 or later.

## Use

- Get the shovel and the flute as usual. The shovel then moves to the item menu's second page: go right past the last item.
- With the Enhanced inventory mod, the shovel is in the ring with your other items.
- Choose it and dig with the item button, as before.
- A game already started that has the flute gets the shovel back at once.

## Drop rate

Options > Mods > Keep the Shovel > Settings > **Drop rate**: from 1/8 (12.5%, the default) to 8/8 (100%) of the holes, in
steps of 12.5%. A find is a green rupee (50%), a heart (30%), a blue rupee (15%) or a red rupee (5%). The Game Boy Advance
version's own odds are not known, so these numbers are the mod's.

## Good to know

- The digging game keeps its own prizes.
- The spot where the flute was buried stays empty once you have dug it up.
- With shuffled items, you only have the shovel if you really found it.
- Without the mod, your game file is as the game made it: the flute alone.

## Build

The source is in this repository, and in one file: [`KeepTheShovel-source.zip`](download/KeepTheShovel-source.zip).

On Windows with the .NET 9 SDK: `dotnet build` (it asks where Triforge is), then
`dotnet publish -p:PublishProfile=Triforge` makes the `.tfmod`.

## License

MIT, see [LICENSE](LICENSE). The build files come from Triforge's mod template, by Lejiww
([THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)).

Fan-made, and not linked to Nintendo in any way. No ROM and no file of the game is here.
