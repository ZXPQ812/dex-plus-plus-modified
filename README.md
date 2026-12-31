# made with AI.

# dex-plus-plus-modified

**Modified by Adam**

A modified version of **Dex++** (the Dex explorer used by Infinite Yield), with extra tools for keeping track of things that get removed from a game.

## What's new

### Anti-Remove Assets
When this is on, removed or destroyed instances **stay in the explorer** where they were, including folders, models and everything inside them.

- **Copy Path** gives the path the object had before it was removed.
- Only things removed *after* you turn it on are kept.
- Turning it off clears the removed entries.

### Visualiser
Shows a see-through **red copy** of removed parts where they used to be.

- Turning it on also turns on Anti-Remove Assets.
- Works with single parts and the parts inside removed models and folders.
- The copies are client-side only, so other players don't see them.
- If the real object comes back, its copy disappears.

### Detector
Opens a window that lists every **TouchInterest**, **ClickDetector** and **ProximityPrompt** you set off.

- Each entry shows its name, a description and its path.
- **Fire** sets it off again (your executor needs the matching fire function).
- **Copy Path** copies its path.
- It detects only while the window is open.
- Filter the list with the search box or the **Show** button.
- Player accessories and body parts are ignored.
- Things with the same type and path share one entry.

### Scan
Pick **TouchInterest**, **ClickDetector** and/or **ProximityPrompt**, then press **Scan** to list every one in the workspace. Filter the results by name, path or type. Up to 100 are shown at once.

### Class search
In the Explorer search bar, type `C:` and a class name:

```
C:Accessory
C:Animation walk
C:RemoteEvent || C:RemoteFunction
```

### Settings
Change the **UI size** (zooms window contents), **theme** and **transparency**. Transparency goes from 0% (solid) to 60%, or Default for the normal look. Your choices are saved if your executor supports files.

### One Dex at a time
Running the script again closes the old Dex before loading the new one.

## How to use

1. Run `DexPlusPlus.lua`, or load it from GitHub:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/ZXPQ812/dex-plus-plus-modified/main/DexPlusPlus.lua"))()
```

2. Click the **Dex++** button at the top of the screen.
3. Toggle **Anti-Remove Assets**, **Visualiser**, **Detector**, **Scan** or **Settings** in the app menu.

## Limitations

- Only objects with a 3D shape can be visualised. Scripts, sounds, UI and remotes only show in the explorer.
- Fully invisible parts aren't drawn.
- The Visualiser stops at 3000 copies to limit lag.
- With StreamingEnabled, parts that unload because you're far away also count as removed.

## Credits

- **Infinite Yield** team, for the Dex++ version this is based on
- **Chillz**, developer of Dex++
- **Moon**, creator of the original Dex
- **Toon** (IY Dex and PRs)
- **Cazan** (3D Preview)
