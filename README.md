# Studio

A dark portfolio theme for [Magna CMS](https://github.com/Magna-CMS/Magna) and Magna Pages, for studios, agencies and personal sites.

![Studio home page](art/01-home.png)

## What it is

- Dark-first: stone surfaces and an amber accent, in both colour schemes.
- Serif display headings (Georgia) over a system sans body. No web fonts, no JavaScript.
- Square, uppercase buttons; a short accent rule above each hero; numbered feature lists; generous spacing.
- Theme views for the core blocks: hero (split or centred), features, FAQ, call to action, text, image and button.
- A minimal header built from your primary menu. Publish a `header` or `footer` template part in Magna Pages to replace the built-in ones.

## Design tokens

| Token | Default |
|---|---|
| Accent | `#f59e0b` |
| Text | `#e7e5e4` |
| Muted text | `#a8a29e` |
| Surface | `#0c0a09` |
| Alternate surface | `#1c1917` |
| Content width | `1200px` |
| Corner roundness | `0.125rem` |
| Base font size | `17px` |

## Demo content

A starter site for a fictional design studio: Home, three project pages, About and Contact, plus a primary menu. The home page's **Selected work** section is a Magna Pages Loop block listing the latest pages. Import it with **Import demo content** on the theme's card under **Themes → Installed**; it only adds what your site lacks.

Pair it with [Studio Pages Kit](https://github.com/Magna-CMS/Magna-Theme-Studio-Pages-Kit) to show that Loop as a card grid.

| | |
|---|---|
| ![Project page](art/02-project.png) | ![Mobile](art/04-mobile.png) |

## How to install

1. In your Magna admin panel, open **System > Themes** and switch to the Browse marketplace tab. A connected Magna Account (**System > Magna Account**) is required, because free themes are added to it.
2. Find Studio. Tick **Include demo content** to get the Fieldwork starter site (Home, three project pages, About, Contact), then choose **Get & install**.
3. Studio appears on the Installed tab. Choose **Activate**. The home page's "Selected work" Loop lists your latest pages as a plain list until you also install Studio Pages Kit.
4. Change the accent and other tokens in the page builder's Design panel; replace the project pages with your own case studies in Magna Pages.

Magna Pages 0.9 or later must be installed first (**System > Plugins > Add New Plugin**). Documentation: this README.

## Requirements

- Magna CMS 1.7 or later
- [Magna Pages](https://github.com/Magna-CMS/Magna-Pages) 0.9 or later (the theme renders pages built with it)

## License

MIT. See [LICENSE](LICENSE).
