# eva

An unofficial Evangelion fan theme for Obsidian. The dark theme pairs eight illustrated banners with character portraits, neon highlights and an instrument-style local graph. The light theme uses warm paper tones and a sunset skyline. Images are embedded in the CSS for offline use.

![Dark mode with Unit 01 and Shinji](./screenshots/dark.png)

![Light mode with a sunset skyline](./screenshots/light.png)

## Installation

Extract the `eva` folder into your vault’s `.obsidian/themes/` directory. Select **eva** in **Settings → Appearance → Themes** and enable **Show inline title**. Choose the light or dark base color scheme in Appearance.

Tested in both modes on Obsidian desktop 1.15.1. The portrait strip and menu artwork are desktop features.

## Scene selection

In dark mode the note title and tab position select the scene. To set a specific scene, add one of the following values to the note’s `cssclasses` list.

| Class | Banner | Portrait |
| --- | --- | --- |
| `eva-unit01` | Unit 01 | Shinji Ikari |
| `eva-unit02` | Unit 02 | Asuka Langley |
| `eva-unit00` | Unit 00 | Rei Ayanami |
| `eva-mark06` | Mark.06 | Kaworu Nagisa |
| `eva-ramiel` | Ramiel | Misato Katsuragi |
| `eva-tokyo` | Tokyo-3 | Mari Makinami |
| `eva-nerv` | Geofront | Gendo Ikari |
| `eva-dusk` | Dusk | Ritsuko Akagi |

For example, use this frontmatter for Asuka and Unit 02.

```yaml
---
cssclasses:
  - eva-unit02
---
```

Use `plain-title` to hide the banner on a single note in either mode.

## Artwork and rights

Version 2.2.0 retains the Cyberpunk 2.2 fan illustrations and removes the standalone NERV logo. The fan illustrations were created with AI assistance. This independent fan project has no official affiliation with or endorsement from khara or Obsidian.

The [personal use license](./LICENSE) covers only the rights contributors can grant. The underlying Evangelion characters, designs and marks belong to their respective rights holders. See [khara’s guidelines for fan creations](https://www.khara.co.jp/guideline-en/).
