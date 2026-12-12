# SFM64

Credits to Valve Credits to Valve Valve Valve Valve goat king ablablalblblabl

sfm but 64 bit and on a newer engine, so it doesnt die the second you load a big map or 10 models lol

## whats in it (stuff sfm doesnt have)

- 64 bit, uses all your ram, no more "out of memory" crashes every 5 min
- no 32 light limit on props anymore, put as many lights as you want
- autosave!! if it crashes or your power goes out you get a "recover session" thing next time you open it
- sun & sky panel with weather: rain, snow, fog, wind. you can key all of it so rain starts slow and gets heavier etc
- physics wind on models, goes with the wind from the weather
- multi sfm, work on the same session with your friends online (servers are off rn so my dad is my father)
- other custom renderer if you want it to look less sourcey
- viewport effects: reflections, dof, fog, color stuff, plus reshade
- material editor with pbr, you can paint right on the model (pbr will be improved)
- sculpt/vertex editor and full model builder
- hammer++ built in, edit the map and it rebuilds right in the viewport, you can animate map objects too (we are workin on a new hammer so okayboy)
- import gltf-glb models (soon will support others too)
- video textures and render straight to video
- workshop downloader, paste gmod or sfm workshop links and it installs them
- content browser that mounts gmod / other games folders
- python scripting
- discord status
- plugins! drop a dll in and it adds its own menus, panels, right click stuff and console commands. header + examples are in the `sdk` folder
- new plugins get tested in the background first so a broken one cant take sfm64 down with it, and you can remove them with right click
- if something does crash you get a crash report window, it also saves to `sfm64/crash-reports`
- directx 12 is the default now (faster), dx9 still there if you need it
- volumetric lights, real light beams with shadows (god rays), half res in the viewport so its not laggy
- tons of lights wont kill your fps anymore (deferred lighting on dx12)
- bake light: edit the map in map mode and it recomputes the map's lighting with your changes
- map mode: move, rotate, scale props of the map itself or give them a pbr look, no animation set needed
- color grading layers: levels, filmic curve, tint, color balance, curves, lut, bloom
- saving doesnt freeze the window anymore, even on huge sessions
- most sfm python scripts and rigs just work (pyside too)
- half res ambient occlusion option if ao is too heavy

## install

1. Install **Source SDK Base 2013 Multiplayer** on Steam (its free, Library > Tools). you dont need to own hl2
2. Download `SFM64.zip` from the latest release and extract it anywhere
3. Run `SFM64/SFM64.exe`. the first start copies the hl2 files from the sdk into the SFM64 folder, takes a minute or two (only once)

Your projects and autosaves live in `SFM64/sfm64/user`. Keep that folder when you update

## bugs

stuff still breaks sometimes, its not done. if something crashes send the report from `sfm64/crash-reports` (or `sfm64/engine-errors.log`) and what you were doing

## credits

- Valve for the Source engine and SFM
- ficool2 for Hammer++ (downloaded from the official site, not bundled) and sfm_pbr
- BSPSource by ata4 and contributors (GPL-3.0, source at github.com/ata4/bspsrc)
- Qt and Qt Advanced Docking System by Uwe Kindler
- ReShade by crosire, and everyone who made the shader packs in `sfm64/reshade`
- Python
- everyone who tested and sent crash logs






















one more thing............................

my dad is my father btw
