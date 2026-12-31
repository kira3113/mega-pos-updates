# Mega POS — Update channel (public)

This repository only carries the **update metadata** (update.json) and the
**signed update package** (page.jkupd) for the Mega POS desktop app.
It contains NO source code and NO license keys.

- update.json — consumed by the app update check:
  { "upd": { "v": "1.9.1", "url": "<https url to page.jkupd>", "force": false, "note": "...", "full": "" } }
  (upd: null means no update available)
- page.jkupd — ECDSA P-256 signed HTML update package (JKUPD1 format),
  verified offline by the app before applying. Unsigned/tampered packages are
  rejected by clients.
