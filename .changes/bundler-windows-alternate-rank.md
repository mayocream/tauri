---
"tauri-bundler": patch:enhance
"tauri-utils": patch:enhance
---

On Windows, a file association whose `rank` is `Alternate` now only adds the app to the type's Open With list, in the NSIS and MSI installers alike, instead of making it the type's default app.
