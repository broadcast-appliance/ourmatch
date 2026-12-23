**English** · [Español](README.es.md)

<h1 align="center">OurMatch</h1>

<p align="center">
  <strong>Broadcast the match with a scoreboard, commentary and replays.</strong><br>
  Made for the neighborhood club: one person can run the score, the clock and the cameras.
</p>

<p align="center">
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
  <img alt="Windows and macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="The start screen: templates, saved work and the assistant" src="docs/screenshots/en/start.jpg" width="860">
</p>

People who could not make it to the ground want to know three things: who is playing, what the score is and what
that goal looked like. OurMatch puts all three on screen, with one person at the controls.

## What you can do

- **Change the score with one click.** Press "Goal" for the team that scored and the scoreboard on screen
  changes with it. First half, half-time, second half and full time are there too.
- **Show the play again.** The replay button is always at hand.
- **Switch cameras by clicking what you see.** Every scene is a thumbnail.
- **Add commentators who are not at the ground.** They join from their browser with a link, and you balance their
  voices with the crowd.
- **Fill half-time.** Music, videos and the sponsors' signs, ready to go.
- **Stream it and keep it.** Go out to YouTube or Facebook and save the recording on your computer.
- **Ask for what you need in plain words.** "Load the teams and the shirt numbers", "Make the league table". The
  built-in assistant does it.

<p align="center">
  <img alt="At work: what the audience sees, the scenes below and the tools for the job on the sides" src="docs/screenshots/en/work.jpg" width="860">
</p>

## Start from a match, not from a blank screen

| Template | When to use it |
|---|---|
| **Match** | Score, clock, commentary and replays |
| **Tournament** | Several matches and a league table |

Six steps take you from the cameras to the recording: prepare, commentary, match, scoreboard, half-time, finish.

Four themes change the whole look with one click: Pitch, Clay court, Blue court and Stadium at night.

<p align="center">
  <img alt="The same start screen in another theme" src="docs/screenshots/en/themes.jpg" width="860">
</p>

## Try it

> [!NOTE]
> There is no installer to download yet. The first one will appear under **Releases** in this repository.
> Until then, you can build it from source.

You need Windows 10 (1809) or later, 64-bit, or a Mac with Apple Silicon and macOS 13.3 or later.
With both repositories side by side:

```bash
git clone https://github.com/broadcast-appliance/ourmatch.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourmatch/BASE)"
make deps
make app VERSION_ARCHIVO=../ourmatch/version.json BUILD_DIR=build/ourmatch
```

These commands are for a Mac. The
[build guide](https://github.com/blairq/broadcast-appliance/blob/master/docs/en/building.md) lists the tools you
need first and the steps for Windows.

## Good to know

- **The interface comes in English and Spanish.** You can write to the assistant in your own language.
- **The assistant uses an account of yours:** Claude or Google Antigravity, or, under "Advanced", OpenCode or
  an API key. Everything else works without it.
- **This is a beta.** Rehearse with your own equipment and connection before anything important.

## How it is made

OurMatch is an edition of [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), a free live
production studio. It runs on the same engine and shows only what this job needs. This repository holds the
settings of the edition; the program's code, and the place to report problems or contribute, is the main
repository. The files here are generated from it, so changes belong there.

## License

Free software under the [GPL-3.0](LICENSE).
