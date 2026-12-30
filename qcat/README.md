# qcat 0.1.0

Upstream is the local example in recipes/fixtures/qcat. Run recipes/qcat/archive to recreate the exact source tar. This is a porting test with no external upstream submission.

1. 01-sdk.patch adds libquartz to Cargo.toml and Cargo.lock and selects a freestanding release profile.
2. 02-entry.patch replaces host argument and file handling with two scoped document inputs and a terminal output. It declares those interfaces in app.imports.

Run recipes/check with the three sibling checkouts available. Both hosts must produce the concatenated input. Verification repeats the port from embedded sources.
