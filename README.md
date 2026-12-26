# wristpartypop

The public support and privacy site for **Wrist Party Pop**, served by GitHub Pages from
`docs/` on `main`.

```
https://ivnsjdev.github.io/wristpartypop/            landing page
https://ivnsjdev.github.io/wristpartypop/privacy/    privacy policy — App Store Connect, App Information
https://ivnsjdev.github.io/wristpartypop/support/    support and FAQ — App Store Connect, version page
```

Every URL ends in a trailing slash. The privacy and support URLs are also compiled into the
app, in `WristPartyPop/Services/SupportContact.swift` of the app repo (`wristpartypop`), so
once a build ships carrying them they must never 404.

This repo holds the site only, and is the only copy of the pages. Every sentence is a claim
about the binary: re-verify with the `ivan-app-store-pages` skill whenever the app gains an
SDK, a permission, a stored key, networking or an in-app purchase.
