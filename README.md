# Final Shift Update Channel

Private update-channel repository for the Final Shift Android TV APK.

This repo is intentionally separate from the app source code. It is meant to host:

- `manifest.json`: the app-readable update metadata.
- `releases/final-shift-latest.apk`: the latest installable APK.

Security notes:

- Do not commit service tokens, GitHub tokens, or Stickstreams credentials here.
- A private GitHub repo cannot be read by the Android TV app without credentials. If this repo is kept private, update checks will require a separate authenticated delivery layer or a public/unlisted downloadable URL.
- Before enabling in-app updates for real users, add SHA-256 verification and preferably signed manifest verification in the app.
