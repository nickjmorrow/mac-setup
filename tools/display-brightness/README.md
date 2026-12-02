# display-brightness

Day/night brightness for the four external monitors. They run through the UGREEN DisplayLink dock, which
blocks DDC, so this uses BetterDisplay's software dimming (BetterDisplay must be running; it is a login item).

- `brightness.py day|night|toggle|up|down|auto|status`. Night levels per monitor are in
  (in `~/.config/mac-setup/display-brightness.json`, not in this public repo: latitude, longitude, and each monitor's
  BetterDisplay UUID, name and night level; the format is in the comment at the top of `brightness.py`); day is 100%.
  To change night levels, set them in BetterDisplay and copy `brightness.py status` into that file.
- Automatic: launchd `com.nicholai.display-brightness` (symlinked plist here) runs `auto` every minute and at
  login. It applies the preset once per sunrise/sunset at the configured location, and again when the monitors are plugged in
  (so plugging in after sunset dims them), so a manual change holds until the next one. It starts
  BetterDisplay if it isn't running. State `~/Library/Application Support/display-brightness/state.json`, log
  `~/Library/Logs/display-brightness.log`.
- On another Mac: `setup.sh` doesn't install this. Put the config file above there first (store it in Bitwarden as a
  `file:~/.config/mac-setup/display-brightness.json` secret and `secrets.py pull` brings it), symlink the
  plist into `~/Library/LaunchAgents`, load it, and start skhd (which then needs Accessibility in System Settings):
  `ln -s "$PWD/com.nicholai.display-brightness.plist" ~/Library/LaunchAgents/`,
  `launchctl bootstrap gui/$UID ~/Library/LaunchAgents/com.nicholai.display-brightness.plist`, `skhd --start-service`.
  Not yet tried on a second Mac: if BetterDisplay gives the monitors different IDs there, `brightness.py status`
  shows them and `MONITORS` needs those too.
- Hotkeys (skhd, config in dotfiles `skhd/skhdrc`): ⌃⌥⌘B toggle day/night, ⌃⌥⌘↑ / ⌃⌥⌘↓ all monitors ±10%.
