Version 5902b986e, built from commit 5902b986e.

## Changes

- The in-game updater now updates the whole title, not only the game. Each start it also checks
  the icon, the system module, and the other files in the `PPSA64010` folder against the latest
  release, and replaces the ones that changed, the home screen's icon included. Every file is
  checked against a list signed with the release key before it is installed. Your settings, saves,
  and disc image are never touched.
- A new icon: the gem tunnel.

### From the last update

- Instant retry. Create restarts a solo or local song at once, and Restart in the pause menu skips
  its confirmation. INSTANT RETRY in the settings page (GAMEPLAY) turns it off.
- Button remapping. The new BUTTONS section of the settings page makes any button act as another
  in a song, and ONE-HANDED picks a left-hand layout (the D-pad catches, L1 and L2 turn) or a
  right-hand one (Square, Triangle, and Circle catch, R1 and R2 turn). The menus use the standard
  buttons.
- Results breakdown. Circle on the results screen shows the share of gems you caught in each
  quarter of the bars you played, your streak breaks, and your longest run. Circle again returns
  to the statistics.
- Auto-calibration. Square on the Game Options screen now times 12 clicks from your TV through the
  controller's microphone and sets the input offset by itself. When the microphone cannot be used,
  or does not hear the clicks, you tap along as before. The clicks also stay in time now, which
  makes the tap calibration more accurate.
- Online battle. Turn on ONLINE BATTLE (GAMEPLAY) on the host, open a room, and start a song in
  Solo. Every machine plays the song at the same moment, the number under your score is your
  rival's score at the same point, and the end screen and a notification give the winner.
  Battles save no score or progress.

## Installing

For a new install, unzip `Frequency-PS5-5902b986e.zip`, put your `.iso` or `.bin` of _FreQuency_
(USA) in the `PPSA64010` folder, and copy the folder to `/data/homebrew/` on the PS5.

To update, copy `eboot.bin` over the one in your `PPSA64010` folder, or let the in-game updater
fetch the build on its next start.

No game data is included. The
[README](https://github.com/thesmokesession-bit/frequency-remaster#installing-on-a-ps5) has the
full steps and the command to verify `eboot.bin.sig`.
