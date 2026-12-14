# VidJem Store

Free add-ons for the VidJem video editor: templates, thumbnails, effects, filters, fonts, themes and studio skins.
VidJem reads this repository directly: there is nothing to install here.

| Kind | Items |
|---|---|
| Effects | 200 |
| Filters | 300 |
| Themes | 100 |
| Skins | 100 |
| Templates | 200 |
| Thumbnails | 300 |
| Fonts | 281 |

## Layout

- `index.json`: the Store's front page (featured banners, shelves) and where each catalogue lives.
- `catalog/<kind>.json`: every item, with what the app needs to preview it before download.
- `items/<kind>/<id>.zip`: what the app downloads. Each holds `item.json`; fonts also hold `font.ttf` and their licence.
- `previews/fonts/`: each font's name set in the font itself.

Every download is checked against the size and SHA-256 listed in its catalogue.

## Licences

- Fonts: each zip carries its own licence file (SIL Open Font License 1.1 or Apache License 2.0). The fonts come from
  the open-source Google Fonts library and keep their original names and copyright.
- Everything else (templates, thumbnail layouts, effects, filters, themes, skins) is original work made for VidJem.

## Updating

Rebuild with `tools/store/build_store.py` in the VidJem project, then copy the new `vidjem-store` folder over this one
and push. The app picks up the new `index.json` the next time the Store opens.
