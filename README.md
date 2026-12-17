# Siege Weapons

Weapon and charm models for the weapon viewer of [Siege Explorer](https://r6siege.net/weapons.html):
`catalog.json`, side views (`previews/`), models (`models/*.glb`, `textures/`), weapon skins
(`customization/`, `skin-packs/`) and attachment skins (`skin-materials/`, `skin-textures/`). The browser loads them from here when a weapon is opened.

Unofficial fan project, not affiliated with Ubisoft. All game content belongs to Ubisoft
Entertainment or the respective rights holders, see [LICENSE](LICENSE).

Made by `weapons-export.ts` in the website repo; skin textures at most 256 px.
Do not edit by hand.

## Pushing

GitHub refuses pushes over 2 GB, so the files are committed in parts. Push them one at a time:

```bash
for c in $(git rev-list --reverse main); do git push origin $c:refs/heads/main; done
```
