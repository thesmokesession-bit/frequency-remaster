Version 0d8325547, built from commit 0d8325547.

## Changes

- The game no longer closes when your disc image is missing or wrong. A guide screen shows what is
  wrong (no image yet, still copying, not a disc image, or another game's disc), the folder the
  image goes in, and the steps. It checks the folder each second and starts the game by itself once
  the file is there.
- Raw CD dumps work as they are. Put the `.bin` of a `.bin` and `.cue` dump in the folder, with no
  conversion.
- The guide shows the real folder wherever your installer put the game (`/data/homebrew`, an
  extended drive, or USB).

## Installing

For a new install, unzip `Frequency-PS5-0d8325547.zip`, put your `.iso` or `.bin` of _FreQuency_
(USA) in the `PPSA64010` folder, and copy the folder to `/data/homebrew/` on the PS5.

To update, copy `eboot.bin` over the one in your `PPSA64010` folder, or let the in-game updater
fetch the build on its next start.

No game data is included. The
[README](https://github.com/thesmokesession-bit/frequency-remaster#installing-on-a-ps5) has the
full steps and the command to verify `eboot.bin.sig`.
