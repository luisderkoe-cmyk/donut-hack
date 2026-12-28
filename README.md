# DONUT CLIENT — Minecraft Java 1.21.11

A small Fabric client-side starter project with a purple/black PvP-style ClickGUI.

## Included in this starter
- Press **F** to open the menu.
- Click the buttons to toggle the cosmetic module states.
- Press **ESC** or click **Close** to close the menu.
- Fabric client-only mod metadata.

The buttons are currently UI toggles only. This starter does **not** implement ESP, Auto Sell, Auto Totem automation, Fly, Freecam, anti-cheat evasion, or hidden gameplay advantages.

## Build
Requirements:
- Java 21 JDK
- Gradle 8.14 or compatible Gradle installation
- Internet connection for Gradle to download Minecraft/Fabric dependencies

From this folder run:

```bash
gradle build
```

The remapped mod JAR will be in `build/libs/` (the file without `-dev`).

Install the resulting JAR in the `mods` folder of a Fabric 1.21.11 installation, together with Fabric API.

## Version notes
The project targets Minecraft 1.21.11, Fabric Loader 0.18.1, and Fabric API 0.141.1+1.21.11. Fabric's 1.21.11 release notes recommend Loom 1.14 and the current stable Loader. See:
- https://www.fabricmc.net/2025/12/05/12111.html
- https://fabricmc.net/develop/
