# Plugin system

linuxdeploy is using a subprocess-based plugin system. It communicates with the plugin processes via stdin and stdout with simple text-based protocols described below.

Like linuxdeploy, the plugins work with AppDirs. They expect an AppDir on which linuxdeploy has been run to be provided as a CLI parameter. Input plugins can add, modify or delete files inside the AppDir. Output plugins shall turn the AppDir into application bundles like e.g., [AppImages](https://appimage.org).


## Plugin types

There are two plugin types: **input** and **output** plugins.

Input plugins are also known as bundling plugins. These plugins bundle resources like libraries, frameworks, translations, media, etc. for different frameworks, libraries etc.

Output plugins create actual application bundles. As the AppDir contains all sufficient data to be able to run an application on Linux systems, it is relatively easy for the plugins to create e.g., AppImages from them.


# Input plugin specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).


## Introduction

Plugins MUST be standalone applications. They MUST work with AppDirs. It is RECOMMENDED to write them in C++ for performance reasons, but they can OPTIONALLY also be written in other languages. They MUST ship with all their dependencies. Therefore, authors SHOULD ship them as application bundles (e.g., as AppImages).

Plugins MUST be named as follows:

Regular expression, Python style:

```
^linuxdeploy-plugin-([^\s\.]+)(?:\..+)?$
```

`.` represents only characters that may be used to name files on common Linux filesystems of course.

Example names:

 - `linuxdeploy-plugin-TEST`: valid
 - `linuxdeploy-plugin-TEST-TEST`: valid
 - `linuxdeploy-plugin-TEST.AppImage`: valid


## Common CLI parameters



## Input plugin specification

Input plugins SHOULD expect AppDirs that have been processed by linuxdeploy already (for instance, all shared libraries linked to the executables should be in place already). Therefore it is sufficient for them to scan the libraries directory to get a list of all shared dependencies. They MAY re-deploy shared dependencies again, though.

