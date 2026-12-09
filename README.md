# nesemu's compatibility database

What Nintendo Entertainment System, Famicom and Famicom Disk System titles do on
[nesemu](https://github.com/emuforge/nesemu), shown on
[emuforge.org](https://emuforge.org/emulators/nesemu/). How it fits with the
other repositories is in
[forge](https://github.com/emuforge/forge#how-it-fits-together), which has
the formats.

| File | What |
|---|---|
| `emulator.json` | the emulator |
| `titles.json` | what titles are called, sorted by id, one a line |
| `results/<batch>.json` | what one build did on one host. It says when it was made, which puts batches in order. What it found is never edited: a newer one replaces what is shown |

Pictures are not in git. Each batch names a tar in a
[release](https://github.com/emuforge/nesemu-compatibility/releases) here, and
the newest pictures of each title are on this repository's Pages.

## Changing it

Everything goes through a pull request, from a person or an agent, and a
maintainer merges it. The check on the pull request reads the files and runs
nothing.

- **Results:** the [harness](https://github.com/emuforge/harness)
  says how to run titles and publish what `nesemu-lab pack` wrote. Look at
  the pictures first. They are published when the pull request is merged.
- **Names:** correct a title's name in `titles.json`. What else it is called
  goes in `aliases`, which the search uses. `"pictures": false` is for
  real retail games for adults, and for games whose pictures show something private,
  such as a person's telephone number.
- **Which games:** games that were sold for the console, licensed or not, and none
  that are or could be pornographic
  ([rules](https://github.com/emuforge/harness/blob/main/guides/rules.md#games)).
- **A title that breaks:** open an issue in
  [nesemu](https://github.com/emuforge/nesemu/issues).

What a run can say, and what was seen:

| | |
|---|---|
| **Responds** | from the same moment, a run without input and runs with different buttons gave different pictures, or a person who played it says that the buttons worked. It can be a menu |
| **In game** | the same, with the directions, and somebody saw in the picture that it was the game, or a person played the game. A demo that Start ends does not count |
| **Playable** | a tool-assisted speedrun was played back in nesemu up to the game's ending, and somebody saw the ending. The page credits who made it |

A game that has not been run to its end can still be playable. Never send game data, movies,
savestates or logs.
