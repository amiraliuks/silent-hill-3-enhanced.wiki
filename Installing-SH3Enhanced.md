# Installing SH3 Enhanced

## Requirements

- The Windows PC version of *Silent Hill 3*, installed and able to launch.
- A supported 32-bit `sh3.exe`.
- The [latest SH3 Enhanced release](https://github.com/amiraliuks/silent-hill-3-enhanced/releases/latest).

The supported executable has CRC32 `372AE792`. Other versions may not match the patch locations used by SH3 Enhanced. The game is not included in the release.

## Install

1. Close the game if it’s running.
2. Download the latest release ZIP.
3. Extract the ZIP’s contents directly into the folder containing `sh3.exe`. Don’t extract them into a new subfolder.
4. Launch the game normally.

The game folder should contain `sh3.exe`, `dinput8.dll`, `SH3Enhanced.asi`, and `SH3Enhanced.ini`. `dinput8.dll` is Ultimate ASI Loader; it loads `SH3Enhanced.asi` automatically. No separate launcher or mod manager is required.

You can run `SH3Enhanced.ConfigTool.exe` to change settings, or edit `SH3Enhanced.ini` yourself.

## Updating

1. Close the game.
2. Extract the new release files into the game folder, replacing the old SH3 Enhanced files.
3. Keep your existing `SH3Enhanced.ini` if you want to preserve your settings.

## Troubleshooting

### SH3 Enhanced doesn’t load

- Confirm `dinput8.dll` and `SH3Enhanced.asi` are beside `sh3.exe`.
- Confirm that `sh3.exe` has CRC32 `372AE792`.
- Check whether your antivirus blocked or quarantined either file.
- Check for another mod or wrapper that uses `dinput8.dll`.

### The game crashes on startup

- Check `SH3Enhanced.log` beside `sh3.exe`.
- If there are files in the `crash_dumps` folder, include them when reporting the problem.
- For troubleshooting, temporarily remove other ASI plugins or wrappers and disable overlays, then try again.