# gallery-stickers

Sticker packs for plyGround Gallery's photo editor: other people's emoji sets, converted to 256 px WebP stickers
(transparent) in one file per pack. The app lists them from this repository's latest release and downloads one only
when its user asks.

| Pack | Made by | Licence | Source |
|------|---------|---------|--------|
| Fluent Emoji 3D | Microsoft | MIT | https://github.com/microsoft/fluentui-emoji |
| Twemoji | Twitter, Inc and other contributors (jdecked/twemoji) | CC BY 4.0 | https://github.com/jdecked/twemoji |
| OpenMoji | HfG Schwäbisch Gmünd and contributors | CC BY-SA 4.0 | https://openmoji.org |
| Noto Emoji | Google | Apache 2.0 / OFL 1.1 | https://github.com/googlefonts/noto-emoji |

The packs are the works above resized and re-encoded; each keeps its own licence. The OpenMoji pack, a derivative
of OpenMoji, is shared under CC BY-SA 4.0. Names and groups come from OpenMoji's Unicode data.

## Files (in each release)

- `packs.json`: the packs (id, name, author, licence, count, size).
- `<id>.stickers`: a pack: `PLYGSTK1`, a little-endian u32 length, that much JSON (its items: file, name, group,
  offset, length), then the items' data.
- `<id>-cover.webp`: a pack's first sticker.
