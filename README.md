# MIND Lab and Zhongyunshen Zhu

English-language academic website for the Micro-nanoelectronics & INtegrated Devices (MIND) Lab at Fudan University. The lab develops BEOL devices and circuits for monolithic integration.

## Update the site

Edit the text and links in `index.html` and the design in `styles.css`. To add a paper, duplicate an entry in the publications list and update the year, title, venue, and publisher link. Open `index.html` in a browser to preview.

For GitHub Pages, use the `fudan-mindlab/fudan-mindlab.github.io` repository and publish from `main` and `/ (root)` in Settings → Pages. The site is static and needs no build command. The site URL is [fudan-mindlab.github.io](https://fudan-mindlab.github.io/).

## Lab member profile template

Add a profile inside the `lab-members` section of `index.html`. Copy the block below, give the heading a unique ID, and use the same ID in `aria-labelledby`. Replace the portrait, its dimensions and alt text, and the email address in the link target. Keep the visible link text as **Email me**. Keep the research topic in bold and use years for the education dates.

```html
<article class="profile member-profile" aria-labelledby="given-family">
  <figure class="portrait">
    <img src="portrait-given-family.jpg" width="640" height="640" alt="Portrait of Family, Given" loading="lazy">
  </figure>
  <div class="profile-copy">
    <h3 id="given-family">Family, Given (<span lang="zh-Hans">中文姓名</span>) <span aria-hidden="true">|</span> Role</h3>
    <p>Research topic: <strong>Research topic</strong></p>
    <p>Degree University · <time datetime="2021">2021</time>–<time datetime="2025">2025</time></p>
    <div class="profile-links">
      <a class="text-link" href="mailto:member@example.com">Email me</a>
    </div>
  </div>
</article>
```

## Homepage image library

| Image | Description |
| --- | --- |
| [integration-sketch-light.webp](integration-sketch-light.webp) | Current homepage concept sketch on pale drafting paper, used in Light mode. |
| [integration-sketch.webp](integration-sketch.webp) | Matching concept sketch on dark drawing paper, used in Dark mode. |
| [chip.webp](chip.webp) | Original homepage illustration of a silicon die and copper interconnects. |

To change the homepage artwork, edit the `hero-figure` in `index.html`. Update the `img` element’s `src` for Light mode and the `source` element’s `srcset` for Dark mode. The `platform-figure` class crops the lettering in the supplied sketches so both themes can use the same editable `platform-labels` list. To restore the original, point both image paths to `chip.webp` and remove the `platform-figure` class. Update the `alt` text and caption to match. The `og:image` and `og:image:alt` metadata control the image shown when sharing the homepage. All three images are 1440 × 960 pixels.

## Credits

- The biography, affiliation, and contact details are based on [the public Fudan faculty profile](https://fics.fudan.edu.cn/ff/51/c22620a786257/page.htm). The lab name and current research focus were supplied by Zhongyunshen Zhu.
- The homepage illustrations were generated with OpenAI’s image generation tool. They show a thin-film circuit layer in graphite, gouache, and teal and copper ink above abstract photonic, flexible, and electronic platforms. The light artwork adapts the dark composition to ivory drafting paper.
- Publication entries link to the corresponding publisher records.
