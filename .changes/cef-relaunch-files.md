---
"tauri-runtime-cef": patch:enhance
---

`Cef::on_relaunch` now hears the second launch's arguments and working directory, as `tauri-plugin-single-instance` hands over another instance's, so a file opened with the running application, by a double-click or Open With, reaches it. A shipped application relays the arguments that name an existing file besides its deep links.
