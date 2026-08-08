# Drive Catalog — update channel

This repository exists only so Sparkle can fetch `appcast.xml` without
credentials. The app's source lives in a separate private repository; nothing
here but the feed and the built archives.

- `appcast.xml` — the update feed the app polls
- Release assets — the universal `.zip` for each version

Archives are signed with an EdDSA key held in the Keychain of the machine that
cuts releases. The matching public key is baked into the app, so an archive that
was not signed with that key is refused.
