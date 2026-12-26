# Lantern Hop

A small touch-controlled platformer, packaged as an iPhone app.

- `web/index.html`: the whole game
- `ios/`: a thin Swift shell that shows the game full screen, plus icons
- `.github/workflows/build-ipa.yml`: builds an unsigned IPA on a GitHub Mac

## Get the IPA

1. Push to `main`, or open Actions > Build unsigned IPA > Run workflow.
2. Open the finished run and download `LanternHop-ipa`.
3. Unzip it to get `LanternHop.ipa`, then sign and install that file with your signing service.

The IPA is unsigned and won't install until it is signed.
