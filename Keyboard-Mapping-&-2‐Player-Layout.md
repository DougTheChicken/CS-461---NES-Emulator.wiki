## Controls

Default keyboard layout keeps the original single-player controls on player 1 and adds a second keyboard layout for player 2.

Player 1 uses the original controls:
- Movement: arrow keys
- `A` button: `Z`
- `B` button: `X`
- `Select`: `Right Shift`
- `Start`: `Return`

Player 2 uses the alternate controls:
- Movement: `W`, `A`, `S`, `D`
- `A` button: `F`
- `B` button: `G`
- `Select`: `Left Shift`
- `Start`: `Tab`

Emulator hotkeys:
- Pause/resume: `Space`
- Step one frame: `F2`
- Reset: `R`
- Toggle fullscreen: `F11`
- Load ROM: `O`
- Quit: `Escape`

## Changing Key Bindings

On first launch, the emulator creates `keybinds.ini` in the working directory. Edit that file and restart the emulator to apply changes.

The file has three sections:
- `[player1]` for controller 1
- `[player2]` for controller 2
- `[emulator]` for emulator hotkeys

Example:

```ini
[player1]
up     = Up
down   = Down
left   = Left
right  = Right
a      = Z
b      = X
select = RShift
start  = Return
```

Use SFML key names such as `A`, `Space`, `Return`, `LShift`, `Comma`, `Period`, `Up`, or `F11`.

Each action must have a unique key. If the same key is assigned to more than one action, the later conflicting entry is reset to its default binding when the file is loaded.
