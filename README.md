# Typo Dungeon

A browser typing game where monsters crawl toward you carrying words. Type a word to kill it. Every wrong letter drops a **Typo Imp** that charges you, so mistakes compound.

One file, no build step, no network calls, no account. Open `index.html` and play, or use the live link below.

**Play:** https://iamcoolfred.github.io/typo-dungeon/

## How to play

- Type the first letter of a monster to lock on. If two share it, the nearest wins.
- Each correct letter pushes the monster back. Finish the word and it bursts.
- A wrong letter shakes the screen, resets the combo and spawns a Typo Imp. Backspace is free.
- Three hearts. A monster that reaches you takes one.
- Five waves, then the run ends and the summary shows score, waves cleared, best combo, accuracy and real words per minute.
- Combo climbs at 10, 25, 50 and 100 clean letters (1x, 1.5x, 2x, 3x, 5x).

## Keys

- Letters: type.
- `Backspace`: take back a letter, costs nothing.
- `Escape` during a run: pause or resume.
- `Enter` or `Space` on the title or end screen: start or retry.
- Sound: the On/Off button in the top right corner.

## What it saves

Your best score, in this browser only, through `localStorage`. Nothing leaves the page. "Copy result" on the end screen copies your stats as text.

## Built with

Plain HTML, CSS and canvas. No frameworks, no fonts or images from the network, no analytics. The monsters and the figure are drawn in code, and the sound is generated with Web Audio.

Palette: Harbor Blue, shared with [Blue List](https://github.com/iamcoolfred/blue-list).

## Status

Version 1: five waves, no bosses, no upgrades, no endless mode. Desktop is the target; it is playable at phone width but cramped and there is no tap-the-letters mode.

Spec by Smart, an idea-partner agent, built and tested by Fred.

## License

MIT, see [LICENSE](LICENSE).
