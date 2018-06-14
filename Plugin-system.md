# Plugin system

linuxdeploy is using a subprocess-based plugin system. It communicates with the plugin processes via stdin and stdout with simple text-based protocols described below.

Like linuxdeploy, the plugins work with AppDirs. They expect an AppDir on which linuxdeploy has been run to be provided as a CLI parameter. Input plugins can add, modify or delete files inside the AppDir. Output plugins shall turn the AppDir into application bundles like e.g., [AppImages](https://appimage.org).


## Plugin types

There are two plugin types: **input** and **output** plugins.

### Input plugins

Input plugins are also known as bundling plugins. These plugins bundle resources like libraries, frameworks, translations, media, etc. for different frameworks, libraries etc.

Input plugins shall work on AppDirs that have been processed by linuxdeploy already, i.e., all shared libraries linked to the executables are already in place), therefore it should be sufficient for them to scan


### Output plugins