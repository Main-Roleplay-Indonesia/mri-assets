# nexa-assets

Source repo for Nexa static files.

## Inventory icons (ox_inventory)

Mineral refresh: `blue_diamond`, `clear_crystal`, `purple_quartz`, and `quartz_crystal`
have matching canonical and `_v2.png` files in `inv/`. These match the bundled inventory
icons in mri-resources. Inventory prefers its bundled versions for these four items so
legacy per-item image metadata or a stale CDN response cannot show the old artwork.

**Do not hardcode full CDN / GitHub URLs in `items.lua`.**  
Items only store a **filename**; ox resolves it via convar.

```
items.lua          client.image = 'glue_stick.png'     (filename only)
       ↓
ox.cfg             setr inventory:imagepath "https://media.maheskanoko.com/inv"
       ↓
ox_inventory       imagepath + "/" + filename
       ↓
browser            https://media.maheskanoko.com/inv/glue_stick.png
```

| Step | Where | What |
|------|--------|------|
| 1. Source | this repo `inv/*.png` | commit + push icon |
| 2. Live host | VPS `/var/www/nexa-media/inv/` | rsync / deploy PNG |
| 3. Public URL | `https://media.maheskanoko.com/inv/{file}.png` | Cloudflare → VPS |
| 4. Game config | `nexa-resources/ox.cfg` | `inventory:imagepath` = that base |

**Use `/inv` only.** Paths `/ox-inv` and `/item-icons` are legacy; Cloudflare can still 404-cache newer files there.

### Deploy

```bash
cd nexa-assets
rsync -avz inv/*.png root@CDN:/var/www/nexa-media/inv/
```

### Verify (no game client needed)

```bash
# Must match ox.cfg inventory:imagepath
BASE="https://media.maheskanoko.com/inv"
for f in weed_seed.png jerry_can.png rolling_paper.png weedscissors.png \
         weedleaf_1.png glue_stick.png joint.png; do
  code=$(curl -s -o /dev/null -w "%{http_code}" -L "$BASE/$f")
  echo "$code  $BASE/$f"
done
```

Or open https://media.maheskanoko.com/monitor → Inspect / icon name check.

## Banner (GitHub Pages — separate from inv CDN)

| File | URL |
|------|-----|
| `REV_NEXA_BANNER_FM.gif` | `https://nexa-roleplay-official.github.io/nexa-assets/REV_NEXA_BANNER_FM.gif` |
| `Loadscreen_MainRp_2.gif` | `https://main-roleplay-indonesia.github.io/mri-assets/Loadscreen_MainRp_2.gif` |

`Loadscreen_MainRp_2.gif` is the MRI `banner_connecting` asset. It is hosted here because the Discord attachment URL is signed and expires. These banners are separate from the inventory imagepath.

### Rob Run inventory icons

The 26 `inv/rr_*.png` items have actual item artwork, also published as `rr_*_v2.png` to avoid stale browser/CDN caches. Existing project inventory artwork is reused; mask, drone, headphones, perfume, speaker and sculpture are generated illustrations. `mri-resources` uses local versioned copies so icon visibility does not depend on CDN deployment timing.

Mining icons: the full mineral catalog also ships locally in `mri-resources` and is mapped by `ox_inventory/data/mining_icons.json`. The 12 previously absent mineral illustrations (coal, flint, sulfur, beryl, garnet, emerald, corundum, pink sapphire, ruby, amethyst, graphite and diamond) are generated artwork. Existing Hematite, Pyrite and Malachite artwork is reused.
