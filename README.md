# kettlebell-altstore

Public **distribution** repo for the Kettlebell iOS app. It holds only the compiled
`.ipa` builds (as GitHub Releases) and the AltStore source manifest. The app's
**source code is private** and lives in a separate repository.

## Add to AltStore / SideStore

Add this source URL in AltStore → **Sources** → **+** :

```
https://raw.githubusercontent.com/Criden1337/kettlebell-altstore/main/source.json
```

Then install / update **Kettlebell** from that source. AltStore re-signs the build
with your own Apple ID on install.

Builds are published automatically by the CI workflow in the app's private repo on
every push to `main`.
