# Blink Pay Button (vendored)

`blink-pay-button.js` is based on Blink's Donate Button widget, version 1.5.3, from the [official Blink repository](https://github.com/blinkbitcoin/donation-button.blink.sv), at upstream commit `[5b4a7919ee6e5d65c23da4645e21415071d7b0de]` (file: `js/blink-pay-button.js`).

The widget is licensed under the GNU AGPL-3.0. See the upstream repository for the source and license.

**Local modification:** The three image asset URLs (light logo, dark logo and success checkmark) have been updated to use `https://donation-button.blink.sv/` directly. This avoids the redirect from the previous `blinkbitcoin.github.io` URLs, which was blocked by the website's Content Security Policy.

The corresponding `img-src` directive in `next.config.js` has also been updated to allow the new image host.

The vendored file is maintained locally so upstream changes cannot automatically alter the Donate page. When updating it, copy from a newer upstream commit, review the diff, preserve necessary local modifications, and update the recorded commit reference here.

Upstream source: [https://github.com/blinkbitcoin/donation-button.blink.sv](https://github.com/blinkbitcoin/donation-button.blink.sv)
