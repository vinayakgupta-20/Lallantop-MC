# Lallantop MC

**Lallantop MC** is a lightweight Fabric modpack built for smooth PvP and everyday SMP play, with settings, mod configs, HUDs, animations, and visuals already tuned out of the box.

## What's Inside

- **FPS & Network Smoothness:** Packed with performance and network fixes including Sodium, Lithium, FerriteCore, Krypton, C2ME, ImmediatelyFast, Entity/More Culling, ModernFix, Packet Fixer, and much more.
    
- **PvP Clarity:** Includes Combat Hitboxes, Shield Statuses, Crosshair AddOns Public, Effect Timer Plus, Simple Armor Hud, AppleSkin, and Marlow Crystal Optimizer, alongside helpful packs like Cobweb Outline and Lower Block Fire.
    
- **Animations & Visuals:** Brings smoother movement and clean textures with Fresh Animations, Fresh Animations Player Extensions, Not Enough Animations, Fancy World Animations, Continuity, Visual Armor Trims, Default Dark Mode, Fluffy Fancy Clouds, Fast Better Grass, and Emissive Glowing Ores.
    
- **SMP Quality of Life:** Comes with Simple Voice Chat, Flashback, Shulker Box Tooltip, Lamb Dynamic Lights, Zoomify, Better TAB, More Chat History, etc.
    

## Pre-Configured & Ready

`options.txt` and mod configs are already set up so you can launch, hop into a PvP fight or SMP world, and play right away.

## Notes

- **Client-side pack:** Runs on your game client. No extra mods are needed on the server you join.
    
- **Shaders:** Photon Shaders is included via Iris. Toggle or switch shaders anytime in video settings to match your PC.
    

## Installation

1. Download the latest `.mrpack` release from [Modrinth](https://modrinth.com/modpack/YOUR-SLUG "null").
    
2. Open the **Modrinth App** (or another launcher that supports `.mrpack` imports, such as Prism Launcher).
    
3. Import the `.mrpack` file, allocate at least **4 GB** of RAM, and launch.
    

## Building from Source

1. Install Go (1.19 or newer) from [https://golang.org/dl/](https://golang.org/dl/)
	
2. Run `go install github.com/packwiz/packwiz@latest`. Be patient, it has to download and compile dependencies as well!
	
3. Download the zip file of this repository and extract it.
	
4. Open terminal in the extracted directory and run `packwiz modrinth export`.
	
5. A mrpack file will be generated in the same directory.
	
> Ensure your Go bin directory (`$(go env GOPATH)/bin` on Linux/macOS or `%USERPROFILE%\go\bin` on Windows) is in your `PATH`.

## Supported Versions & Branches

This repository uses Git branches to maintain separate Minecraft versions using Semantic Versioning with build metadata (e.g., `1.0.0+1.21.11`):

| **Branch** | **Minecraft Version** | **Loader** | **Status**        |
| ---------- | --------------------- | ---------- | ----------------- |
| `1.21.11`  | `1.21.11`             | Fabric     | Active            |
| `26.1.2`           | `26.1.2`                      | Fabric           | Active                  |
| `26.2`     | `26.2`                | Fabric     | Active            |
| `26.3`     | `26.3`                | Fabric     | Active            |
| `26.4.1`   | `26.4.1`                | Fabric     | Active |

## Repository Structure

```
├── config/
├── mods/
├── mrpack/
├── resourcepacks/
├── shaderpacks/
├── .gitattributes
├── .gitignore
├── CREDITS.md
├── index.toml
├── Lallantop MC.png
├── LICENSE.md
├── options.txt
├── pack.toml
└── README.md
```

## Credits & Licensing

All original repository files (configurations, `options.txt`, scripts, and pack metadata) are licensed under the [**MIT License**](https://gemini.google.com/app/LICENSE.md "null").

All bundled mods, libraries, resource packs, and shaders remain the property of their respective authors under their own upstream licenses. See [**CREDITS.md**](https://gemini.google.com/app/CREDITS.md "null") for the complete attribution list.

## Issues & Contact

- Found a bug, crash, or mod conflict? Open an issue with your Minecraft version, pack version, and latest crash log.
    
- Mod authors wanting their name, link, or license note updated or their project removed can open an issue in this repository or reach out on Modrinth.