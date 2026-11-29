# MIND Lab and Zhongyunshen Zhu

English-language academic website for the Micro-nanoelectronics & INtegrated Devices (MIND) Lab at Fudan University. The lab develops BEOL devices and circuits for monolithic integration.

## Update the site

Edit the text and links in `index.html` and the design in `styles.css`. To add a paper, duplicate an entry in the publications list and update the year, title, venue, and publisher link. Open `index.html` in a browser to preview.

For GitHub Pages, use the `starzzys/starzzys.github.io` repository and publish from `main` and `/ (root)` in Settings → Pages. The site is static and needs no build command. The site URL is [starzzys.github.io](https://starzzys.github.io/).

## Homepage image library

| Image | Description |
| --- | --- |
| [integration-sketch-light.webp](integration-sketch-light.webp) | Current homepage concept sketch on pale drafting paper, used in Light mode. |
| [integration-sketch.webp](integration-sketch.webp) | Matching concept sketch on dark drawing paper, used in Dark mode. |
| [chip.webp](chip.webp) | Original homepage illustration of a silicon die and copper interconnects. |

To change the homepage artwork, edit the `hero-figure` in `index.html`. Update the `img` element’s `src` for Light mode and the `source` element’s `srcset` for Dark mode. The `platform-figure` class crops the lettering in the supplied sketches so both themes can use the same editable `platform-labels` list. To restore the original, point both image paths to `chip.webp` and remove the `platform-figure` class. Update the `alt` text and caption to match. The `og:image` and `og:image:alt` metadata control the image shown when sharing the homepage. All three images are 1440 × 960 pixels.

## Credits

- The biography, affiliation, and contact details are based on [the public Fudan faculty profile](https://fics.fudan.edu.cn/ff/51/c22620a786257/page.htm). The lab name and current research focus were supplied by Zhongyunshen Zhu.
- The portrait comes from [the Palacios Group’s public members page](https://www.tpalacios.mit.edu/groupmembers).
- The homepage illustrations were generated with OpenAI’s image generation tool. They show a thin-film circuit layer in graphite, gouache, and teal and copper ink above abstract photonic, flexible, and electronic platforms. The light artwork adapts the dark composition to ivory drafting paper.
- Publication entries link to the corresponding publisher records.
