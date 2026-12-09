# satoppy.com

The homepage for [satoppy.com](https://satoppy.com/) lists the sites run by Satoppy.

| Site | Address |
| --- | --- |
| 文章カード | <https://bunshocard.satoppy.com/> |
| 猫のとおりみち | <https://neko.satoppy.com/> |
| AIR WEB STUDIO | <https://airwebstudio.satoppy.com/> |
| 便利ツール制作工房 | <https://kobo.satoppy.com/> |

## Preview

Open [index.html](index.html) in a browser. Keep the `images/` folder next to it so the favicon loads. Its links point to the live sites.

## Adding a site

In `index.html`, copy one `<li>` inside `<ul class="sites">`. Update the link URL, the site name in `<strong>`, and the short description or domain in `<small>`. Add the new site to the table above.

## Hosting

Both domains serve static files. The web host must select `index.html` for requests to `/` (the Apache default).

- `satoppy.com` serves this repository's [index.html](index.html) from `public_html/`.
- `neko.satoppy.com` serves the [game](https://github.com/satoppy/neko-no-toorimichi) from `public_html/neko.satoppy.com/`. The game's `images/` directory stays beside its `index.html`.

Game images use `https://neko.satoppy.com/images/`. The old `https://satoppy.com/images/` aliases are retired.

## Deployment

After merging into `main`, update your local copy. For the initial switch, use WinSCP in this order:

1. In `public_html/neko.satoppy.com/.htaccess`, remove the old rules that returned HTTP 404 for the game subdomain. If this is the unmodified file from the previous deployment, delete it. Open [the game](https://neko.satoppy.com/) and check that both the street and the cat appear.
2. Upload the favicon PNGs from `images/` to `public_html/images/`, then upload [index.html](index.html) to `public_html/index.html` while the old homepage routing is still active.
3. In `public_html/.htaccess`, remove the two rules that routed the homepage and image requests to the game, along with their host conditions. If the file contains only the old repository configuration, delete it. Keep any unrelated hosting settings.
4. Open [the homepage](https://satoppy.com/) and follow all four links.

For later link edits, upload the updated `index.html`. If a domain serves `/index.html` but not `/`, check its default document setting in the hosting control panel.
