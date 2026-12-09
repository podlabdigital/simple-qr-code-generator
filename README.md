# Simple QR Code Generator

A simple, no-BS QR code generator. Just one standalone HTML file.

A single-file, offline QR code generator. Style it, colour it, and drop your logo in the middle. Everything runs in your browser; nothing is uploaded.

**Live demo:** https://podlabdigital.github.io/simple-qr-code-generator/

## Features

- **Content types:** URL / text, Wi-Fi login, email, phone number, WhatsApp chat link (with optional pre-filled message)
- **Logo in the centre:** drag in PNG, JPG, SVG or WebP; adjustable size; square, rounded, circle or no backing. Error correction switches to High automatically.
- **Styles:** six dot shapes (square, rounded, dots, connected, classy, small squares), plus independent corner-eye frame and centre shapes
- **Colour:** colour pickers, 8 presets, transparent background, gradients (diagonal, horizontal, vertical, radial), separate eye colour, low-contrast warning
- **Export:** PNG (512 to 4096 px) and SVG
- No build step, no dependencies, no network requests. Works from `file://`.

## Use it

Open `index.html` in any modern browser. That's it.

## Publish on GitHub Pages

1. Create a new GitHub repository and push these files to the `main` branch.
2. Go to **Settings → Pages**, and under **Build and deployment → Source** choose **GitHub Actions**.
3. The included workflow (`.github/workflows/pages.yml`) deploys on every push to `main`. Your site will appear at `https://podlabdigital.github.io/simple-qr-code-generator/`.

(Alternative with no workflow: set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.)

## Tip on scanning

Always test the final design with a phone before printing, especially with a large logo, a gradient, or low contrast. Light-on-dark (inverted) codes are not read by every scanner.

## Credits and licence

- This project is dedicated to the public domain under [CC0 1.0](LICENSE). Use it for anything, no attribution needed.
- QR encoding by [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) © Kazuhiko Arase (MIT), embedded in `index.html`. If you redistribute `index.html`, keep that library's licence notice (it is in the file's header). See [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
- "QR Code" is a registered trademark of DENSO WAVE INCORPORATED.
