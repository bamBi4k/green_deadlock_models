# Deadlock Green Models

Makes every Deadlock hero flat, glowing green.

## Install

### Option A - Deadlock Mod Manager (easiest)
1. Open Deadlock Mod Manager.
2. Choose **Add Local Mod**.
3. Drag `green_models.vpk` into the window.
4. Make sure it is enabled and placed at the **top** of the load order.

### Option B - Manual VPK placement (works alongside other VPK mods)
1. Copy `green_models.vpk` into:
   `Steam\steamapps\common\Deadlock\game\citadel\addons\`
2. Rename it to the next free `pakXX_dir.vpk` number.
   In the example pack below it becomes `pak15_dir.vpk`.
3. Launch Deadlock.

## Example load order / pak numbering

If you use the Pack Builder pack, the addon folder looks like this:

```text
pak08_dir.vpk  HUD++                         (hud.vpk)
pak09_dir.vpk  Particle Pruning              (particlepruning_stocktracers.vpk)
pak10_dir.vpk  Sound stack update cap        (soundcap.vpk)
pak11_dir.vpk  Brighter lighting             (brighterlighting.vpk)
pak12_dir.vpk  jcStani's HP Bars             (hpbars.vpk)
pak13_dir.vpk  Low detail map                (lowdetailmap.vpk)
pak14_dir.vpk  No Cloth                      (nocloth_dir.vpk)
pak15_dir.vpk  Green Character mods          (green_models.vpk)