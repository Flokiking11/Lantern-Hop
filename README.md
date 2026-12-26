# Lantern Hop

A small touch-controlled platformer, packaged as an iPhone app.

- `web/index.html`: the whole game
- `ios/`: a thin Swift shell that shows the game full screen, plus icons
- `.github/workflows/build-ipa.yml`: builds an unsigned IPA on a GitHub Mac

## Get the IPA

Every push to `main` builds the app and posts it as a release. The newest one is always at:

https://github.com/Flokiking11/Lantern-Hop/releases/latest/download/LanternHop.ipa

The IPA is unsigned and won't install until it is signed.
