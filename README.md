# lfo-loader

LFO script loader - one panel for every published lfo script, fetched straight from GitHub.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/levifto1120/lfo-loader/main/loader.lua"))()
```

## Features

- Scripts tab: Load / Unload buttons for CONVERGENCE, THE BLEAK, CORRODE, ROSEIGE, CATCH SEAFOOD, SNATCH FOR FOOD, DEMONOLOGY, and CASINO PAYBACK - each fetches the obfuscated build from its `lfo-*` repo, unloads the active lfo script first, then runs the new one
- Active tracking: the loaded script's button flips to Unload, the window title shows `LFO LOADER - NAME`, and scripts that clean themselves up on their own are detected automatically
- Custom tab: Raw Script URL input + Load Custom Script + Unload Active Script - unloads the active script, fetches any `http(s)` raw Lua URL, and runs it
- Settings tab: Free Mouse toggle, Unload Active Script, Destroy Loader
- Load guard: wrong-game loads time out after 25 seconds instead of hanging, failed loads clean up and report the error
- Isolated WindUI gui names (`lfo_Loader`) so loaded scripts that destroy the generic `WindUI` gui on unload cannot wipe the loader panel
- Mouse unlocks while the loader panel is open and restores the game's cursor when closed
- Reload-safe: cleanup unloads the active script and removes the loader gui before re-installing

## Controls

- F2 - show / hide the loader panel (loaded scripts keep RightShift for their own menu)
- Top-right X - unloads the active script and closes the loader
- Settings -> Destroy Loader - unloads the active script and closes the loader
