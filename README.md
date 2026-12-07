# Thu Quan Repository 2

Additional TQX extension repository for the Thu Quan app. It is not built into the app:
add it yourself.

In the app: Extension → "Kho TQX" (TQX repositories) → add repository → paste the raw link to
this repo's `index.json`.

Packages are signed with an ed25519 key (`publicKey` in `index.json`); the app pins
the key when the repository is added.
