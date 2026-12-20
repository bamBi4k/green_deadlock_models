# Deadlock Green Character Models

A Deadlock mod that gives supported character models a green appearance.

\<p align="center">
&#x20; \<img src="screenshots/screenshot1.png" alt="Green character models in Deadlock" width="900">
\</p>

\<p align="center">
&#x20; \<strong>In-game preview\</strong>
\</p>

---

## Installation

There are two ways to install the mod. Use the Deadlock Mod Manager method if you want the easiest installation.

### Method 1: Deadlock Mod Manager (recommended)

1. Download [`green_models.vpk`](green_models.vpk) from this repository.
2. Open **Deadlock Mod Manager**.
3. Select **Add Local Mod**.
4. Drag and drop `green_models.vpk` into the application, or select the file through the file picker.
5. Make sure the green models mod is enabled.
6. If you use other mods, check their load order and resolve any conflicts.
7. Launch Deadlock and check the in-game models.

### Method 2: Manual installation

1. Download `green_models.vpk`.

2. Open your Deadlock installation directory.

3. Navigate to:

   ```text
   Steam\steamapps\common\Deadlock\game\citadel\addons\
   ```

4. Check the existing VPK filenames in that folder.

5. Rename `green_models.vpk` to the **next unused pak number**.

   For example, if `pak14_dir.vpk` is the highest existing numbered VPK, use:

   ```text
   pak15_dir.vpk
   ```

6. Copy the renamed VPK into the `addons` folder.

7. Launch Deadlock.

**Important:** Do not overwrite an existing VPK. Always use the next available number to avoid replacing another mod or game file.

---

## CompLock configuration

If you use CompLock, you can combine the green models with the configuration below.

### 1. Open the Pack Builder

Use this preconfigured Pack Builder link:

[Open the Deadlock Pack Builder configuration](https://deadlockconfig.com/?pack=soundcap,particles\:stock,lowdetailmap,brighterlighting,cloth,ragdolls,hpbars,ticklines,fov:2.60#build)

The configuration includes:

- Sound stack update cap
- Stock particle tracers and hit effects
- Low detail map
- Brighter lighting
- Cloth
- Ragdolls
- HP bars
- Tick lines
- FOV: 2.60

### 2. Add the green models to your mods list

The green models VPK is a separate mod. Add it to the CompLock pack using the next available VPK number.

Example `mods.txt` entries:

```text
CompLock pack, made with the Pack Builder.

pak08_dir.vpk  HUD++  (hud.vpk)
pak09_dir.vpk  Particle Pruning (stock tracers and hit effects)  (particlepruning_stocktracers.vpk)
pak10_dir.vpk  Sound stack update cap  (soundcap.vpk)
pak11_dir.vpk  Brighter lighting  (brighterlighting.vpk)
pak12_dir.vpk  jcStani's HP Bars  (hpbars.vpk)
pak13_dir.vpk  Low detail map  (lowdetailmap.vpk)
pak14_dir.vpk  No Cloth  (nocloth_dir.vpk)
pak15_dir.vpk  Green Character mods  (abrams_green.vpk)
```

Make sure the green models entry uses the actual VPK filename you are installing. If your downloaded file is `green_models.vpk`, rename it to `abrams_green.vpk` only if that is the filename expected by your generated pack. Otherwise, update the entry to match the filename you use.

### 3. Preserve your existing mods

**Remove CompLock from the Deadlock Mod Manager app if you want to keep your pre-existing mods.**

Removing CompLock from the app does not mean you need to delete your existing VPK files. Keep the individual mods you want, and make sure their filenames and load order do not conflict with the new pack.

---

## Installation reference

The following screenshot shows the expected folder structure and where the mod files belong.

\<p align="center">   \<img src="screenshots/screenshot2.png" alt="Deadlock addon folder structure and installation path" width="900"> \</p>

\<p align="center">   \<strong>Folder structure reference\</strong> \</p>

---

## Repository contents

| File                          | Description                                           |
| ----------------------------- | ----------------------------------------------------- |
| `green_models.vpk`            | Compiled Deadlock green models mod                    |
| `README.md`                   | Installation instructions and configuration reference |
| `screenshots/screenshot1.png` | In-game preview                                       |
| `screenshots/screenshot2.png` | Installation path and folder structure                |

## Compatibility and notes

- Intended for Deadlock.
- Install the VPK in the game's `citadel\addons` directory or through Deadlock Mod Manager.
- Other mods may affect the same models or materials. If something does not look right, test the green models mod by itself first.
- Game updates may change model or material compatibility.

## Credits

Created by [bamBi4k](https://github.com/bamBi4k).

