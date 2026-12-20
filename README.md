 <div align="center">

# Deadlock Green Character Models

A simple Deadlock mod that gives supported character models a green appearance.

![Green character models in Deadlock](screenshots/screenshot1.png)

*In-game preview*

</div>

---

## Installation

### Option 1: Deadlock Mod Manager (recommended)

1. Download **[green_models.vpk](green_models.vpk)** from this repository.
2. Open Deadlock Mod Manager.
3. Select **Add Local Mod**.
4. Choose the downloaded `green_models.vpk`.
5. Enable the mod and launch Deadlock.

No renaming is required when using Deadlock Mod Manager.

### Option 2: Manual installation

1. Download `green_models.vpk`.
2. Open your Deadlock installation directory.
3. Navigate to:

   ```text
   Steam\steamapps\common\Deadlock\game\citadel\addons\
   ```

4. Check which numbered VPK files already exist.
5. Rename `green_models.vpk` to the next available numbered filename.

   Example: If `pak14_dir.vpk` is the last existing file, rename the mod to `pak15_dir.vpk`.

6. Place the renamed VPK inside the `addons` folder.
7. Launch Deadlock.

**Important:** Never overwrite an existing VPK. Always use the next available pak number.

<div align="center">

![Deadlock addon folder structure](screenshots/screenshot2.png)

*Example of the addon folder structure.*

</div>

---

## CompLock installation

You can also use the green models alongside other mods through CompLock.

### 1. Open the preconfigured Pack Builder

Use the following configuration:

[**Open Deadlock Pack Builder**](https://deadlockconfig.com/?pack=soundcap,particles:stock,lowdetailmap,brighterlighting,cloth,ragdolls,hpbars,ticklines,fov:2.60#build)

This configuration includes:

- HUD++
- Stock particle tracers and hit effects
- Sound stack update cap
- Brighter lighting
- HP bars and tick lines
- Low-detail map
- Cloth and ragdolls
- FOV configuration

### 2. Add the green models mod

Download `green_models.vpk` from this repository.

For the example below, rename it to:

```text
abrams_green.vpk
```

### 3. Edit your `mods.txt`

Open your CompLock `mods.txt` file and paste the following configuration:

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

**Important:**

- The filename in parentheses must match the actual VPK filename.
- The example uses `abrams_green.vpk`, not `green_models.vpk`.
- Adjust the pak numbers if they conflict with other installed mods.

### 4. Keep your existing mods

If you already have mods installed and want to preserve them:

1. Remove CompLock from the Deadlock Mod Manager app to keep pre-existing mods.
2. Make sure the existing VPK files remain in your `addons` folder.
3. Check that the pak numbers do not conflict.
4. Keep the green models VPK included in your final mod configuration.

Do not delete existing VPK files that you want to keep.

---

## Repository contents

| File | Description |
|---|---|
| `green_models.vpk` | Green character models mod |
| `screenshots/screenshot1.png` | In-game preview |
| `screenshots/screenshot2.png` | Installation folder example |
| `README.md` | Installation instructions |

---

## Compatibility and notes

- Designed for Deadlock.
- Other mods modifying the same models or materials may cause conflicts.
- If the models do not appear correctly, test the mod without other model-changing modifications.
- Deadlock updates may affect mod compatibility.

---

## Credits

Created by [bamBi4k](https://github.com/bamBi4k).

[GitHub Repository](https://github.com/bamBi4k/green_deadlock_models)
