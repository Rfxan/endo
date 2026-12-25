---
'@endo/compartment-mapper': patch
---

A module specifier with a query or fragment, such as `./config.mjs?v=1.0`, no longer fails with "no parser configured for the language". The compartment mapper now takes the file extension from the URL's path only. Fixes #3385.
