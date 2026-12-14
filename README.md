# Playable Cursor Character (FNF Psych Engine / P-Slice)

⚠️ PHOTOSENSITIVITY / FLASHING LIGHTS WARNING:
During fast or note-heavy charts, Cursor spawns rapid, brightly coloured moving afterimages (noteColouredTrails) that may trigger seizures for people with photosensitive epilepsy. Set noteColouredTrails = false (or enableMouseTrails = false) at the top of scripts/cursor.lua to turn them off. (If Flashing Lights are turned off in your engine's Options, coloured trails disable automatically.)

Remasters & Ports Allowed!
Feel free to make remasters, reskins, custom weeks, or ports of Playable Cursor as long as you credit Jenson124 / JensonModder124 (and link back to the original mod page)!

Features

• Full Base-Game Auto-Load: Automatically replaces Boyfriend across Weeks 1–7 and Weekend 1 (including Normal, Erect, Nightmare, and Pico Mix stages!).
• Note-Coloured Mouse Trails: Fading pointer ghosts tint to match Left, Down, Up, and Right notes (toggleable in scripts/cursor.lua).
• Pixel Arrows & Holds: Gives Cursor crisp pixel notes and sustain trails on non-pixel stages.
• Custom Miss & Game Over States: Features error-shake cursor-miss animations and a custom cursor-dead Game Over screen.
• Custom Song Support: Set alwaysReplaceBF = true at the top of scripts/cursor.lua to play as Cursor on custom mod songs too.

Installation

1. Download the latest .zip from Releases or GameBanana.
2. Extract the Playable-Cursor folder into your engine's mods/ directory.
3. Enable it in the Mods menu in-game.
4. Engine Mode (scripts/cursor.lua):
	• P-Slice Engine (Recommended): Works out of the box (engineMode = 'pslice'). Also selectable in P-Slice's Character Select!
	• Psych Engine 1.0.x: Open scripts/cursor.lua and change line 4 to local engineMode = 'psych'.

Credits

• Jenson124 / JensonModder124 – Creator, Pixel Art Sprites, Icons & Mod Packaging
Google Gemini - Main Coder and README formatter
