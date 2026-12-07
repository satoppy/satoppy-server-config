# Apache configuration for satoppy.com

The [Neko no Toorimichi](https://github.com/satoppy/neko-no-toorimichi) browser game lives in the `neko.satoppy.com/` directory on the server. These Apache rules let visitors play at [satoppy.com](https://satoppy.com/) while keeping the game files together in that directory.

## Request routing

| Browser request | What Apache does |
| --- | --- |
| `satoppy.com/` or `satoppy.com/index.html` | Serves `neko.satoppy.com/index.html` and keeps the requested URL in the browser. |
| `satoppy.com/images/street.png` | Serves `neko.satoppy.com/images/street.png`. The same rule serves the other game images and favicons. |
| `neko.satoppy.com/` | Returns HTTP `404` for direct visits to the subdomain. |

The image rule matches `.png` and `.svg` files directly under `images/` whose names contain letters, digits, underscores, or hyphens. The subdomain's 404 rule skips requests under `/.well-known/acme-challenge/` and `/.well-known/pki-validation/` so certificate validation can proceed.

## Deployment

After merging a change into `main`, update the local copy and use WinSCP to upload the changed configuration file to its matching location on the server.

| File in this repository | Destination on the server |
| --- | --- |
| [`.htaccess`](.htaccess) | `public_html/.htaccess` |
| [`neko.satoppy.com/.htaccess`](neko.satoppy.com/.htaccess) | `public_html/neko.satoppy.com/.htaccess` |

After uploading, open the [game](https://satoppy.com/) and the [street image](https://satoppy.com/images/street.png), then check that a direct visit to `neko.satoppy.com` returns `404`.
