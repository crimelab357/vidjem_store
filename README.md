# VidJem Store

Free add-ons for the VidJem video editor: templates, thumbnails, effects, transitions, filters, stickers, lower thirds,
backgrounds, music, sounds, fonts, themes and studio skins.
VidJem reads this repository directly: there is nothing to install here.

| Kind | Items |
|---|---|
| Templates | 400 |
| Thumbnails | 400 |
| Effects | 400 |
| Transitions | 200 |
| Filters | 300 |
| Stickers | 424 |
| Lower thirds | 120 |
| Backgrounds | 300 |
| Music | 298 |
| Sounds | 562 |
| Fonts | 281 |
| Themes | 200 |
| Skins | 100 |

## Layout

- `index.json`: the Store's front page (featured banners, shelves) and where each catalogue lives.
- `catalog/<kind>.json`: every item, with what the app needs to preview it before download. `catalog/templates2.json`
  holds the templates that need VidJem 2.9.0 or newer (listed under `more` in the index).
- `items/<kind>/<id>.zip`: what the app downloads. Each holds `item.json`; fonts also hold `font.ttf` and their licence.
- `items/backgrounds/<id>.webp`, `items/music/<id>.mp3`, `items/sounds/<id>.mp3`: media, downloaded as the file itself.
- `previews/fonts/`: each font's name set in the font itself. `previews/backgrounds/`: small pictures of the backgrounds.

Every download is checked against the size and SHA-256 listed in its catalogue.

## Licences

- Fonts: each zip carries its own licence file (SIL Open Font License 1.1 or Apache License 2.0). The fonts come from
  the open-source Google Fonts library and keep their original names and copyright.
- Photos, music and sounds marked with a credit are free works found through [Openverse](https://openverse.org): each is
  CC0 (public domain dedication) or marked public domain at its source, and its catalogue entry names the title, the
  creator and the page it came from. No permission is needed to use them; the credit is a courtesy.
- The Lofi Beats collection (`items/music/smu_lofi_*.mp3`) belongs to CRIMELAB357.
- Everything else (templates, thumbnail layouts, effects, transitions, filters, stickers, lower thirds, generated
  backgrounds, generated music and sounds, themes, skins) is original work made for VidJem. The YouTube, Instagram and
  TikTok marks in the channel stickers are simple drawings of those platforms' icons, for linking to the creator's own
  accounts; the platforms' names and logos belong to their owners.

## Updating

Rebuild with `tools/store/build_store.py` in the VidJem project, then copy the new `vidjem-store` folder over this one
and push. The app picks up the new `index.json` the next time the Store opens.
