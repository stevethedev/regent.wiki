## Global Functions
[Global Functions]: #global-functions

In general, Regent avoids polluting the global namespace. However, there are a
few exceptions to this rule.

1. [Resolve]
1. [Require]
1. [Reload]

### Resolve
[Resolve]: #resolve

Regent creates a handful of ```resolve()``` functions to determine the path to
other files in the system without loading those files as modules.

1. ```resolve()```, which reads from the / folder (Project root)
2. ```resolveLib()```, which reads from the /lib folder (Regent files)
3. ```resolveEtc()```, which reads from the /etc folder (Config)
4. ```resolvePub()```, which reads from the /storage/pub folder (Public)
5. ```resolveView()```, which reads from the /storage/view folder (Templates)

### Require
[Require]: #require

Regent creates three variants of the ```require()``` function and binds them to
the global namespace:

1. ```requireApp()```, which reads from the /app folder (Application files).
2. ```requireLib()```, which reads from the /lib folder (Regent files).
3. ```requireEtc()```, which reads from the /etc folder (Config files).

These three functions provide a concise technique for accessing these folders
from any file without needing to be aware of where the current file exists
within the system.

### Reload
[Reload]: #reload

Regent provides a set of convenience functions to remove a file from the module
cache and reload it into memory. Although this will not update any existing
references, any new references will be reloaded.

1. ```reload()``` corresponds to the ```require()``` function.
2. ```reloadApp()``` corresponds to the ```requireApp()``` function.
3. ```reloadLib()``` corresponds to the ```requireLib()``` function.
4. ```reloadEtc()``` corresponds to the ```requireEtc()``` function.
