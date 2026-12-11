Version 1.0.0.

## Changes

- The game now starts in 16:9 widescreen with the HUD at the screen edges. Before, a new install
  started in the original 4:3 until you turned on WIDESCREEN in the settings page. To get 4:3
  back, open Options > Game Options, press Circle, and turn off WIDESCREEN (and HUD AT EDGES) in
  the DISPLAY section, then start the game again.
- Releases now have version numbers, starting with 1.0.0. The in-game updater moves earlier builds
  to 1.0.0 on their next start.

### From earlier updates

- The in-game updater keeps the whole title current (the icon, the system module, and the other
  files in the `PPSA64010` folder), and it checks every file against a list signed with the release
  key. Your settings, saves, and disc image are never touched.
- Instant retry, button remapping with one-handed layouts, a results breakdown, calibration through
  the controller's microphone, and online battles.

## Installing

For a new install, unzip `Frequency-PS5-1.0.0.zip`, put your `.iso` or `.bin` of _FreQuency_ (USA)
in the `PPSA64010` folder, and copy the folder to `/data/homebrew/` on the PS5.

To update, copy `eboot.bin` over the one in your `PPSA64010` folder, or let the in-game updater
fetch the build on its next start.

No game data is included. The
[README](https://github.com/thesmokesession-bit/frequency-remaster#installing-on-a-ps5) has the
full steps and the command to verify `eboot.bin.sig`.
