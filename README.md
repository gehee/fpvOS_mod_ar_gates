# AR Gates

An AR game for fpvOS goggles, made with [fpvOS ModKit](https://github.com/gehee/fpvOS_modkit) 2.

![AR Gates](cover.jpg)

**How it is played:** Race a course of gates with lap times: your own, recorded where you fly, or one we make, EASY to HARD with loops. In the air, Down sends you back to gate 1. It cannot see trees, wires or people.

**Options:**

| | |
|---|---|
| Course | RECORDED: yours. EASY: wide turns. MEDIUM: slalom, hairpin, climb, dive. HARD: power loop, split-S, dive gate, ladder. |
| Course number | Another number is another course. Each stays where it is in this field, with its best lap. |
| AR courses | The courses near you to race, and a new one to record with Betaflight's USER1: a press drops a gate, held 2 s it ends. |
| Ghost quad | Your best lap of this course flown beside you as a small quad, with the gap to it. Also there after a restart. |
| Ghost lines | Your last flight's way, or last three, as lines to follow. Gone when you choose another game or turn the goggles off. |
| Pace rabbit | Your best lap of this course flown a little faster, to chase. Also there after a restart. |

**Runs on:** Caddx Ascent VRX Pro (fpvOS with ModKit 2).

**It comes with fpvOS:** there is nothing to put on. A newer version is released here, and the fpvOS Companion offers it
as an update.

**Make your own from it:** give it another `id` and `name` in `mod.json` first. `main.luau` starts the game, the other `.luau` files are its parts; `mod.json` says what it is and its options; `sounds.json` its sounds; `assets/` its own models and pictures (made by kestrel-gnd's `tools/mods2/make_ar-gates.py`).

A mod cannot see trees, wires or people. Fly where it is safe and allowed.

MIT licence (`LICENSE`).
