# ASF Rifle Skins — Naming Task

399 rifle thumbnail images from the ASF PvP item shop that currently use generic names
(mostly "762 ..."). Task: give each image a proper cosmetic name based on what the skin
actually depicts.

- `images/` — one `.webp` per rifle (transparent background, side profile).
- `manifest.csv` — `image,weapon_name,current_display,uiCat`. The `weapon_name` is the
  immutable internal key; DO NOT change it. Only propose a new display name.

## Deliverable
Return `results.csv` with columns: `weapon_name,new_display`
