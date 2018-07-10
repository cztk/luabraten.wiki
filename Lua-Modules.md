Upstream modules are located in script/*/modules-available
* can be zuckerbraten for the fps/client or zuckerserv for the server scriptings.

You can symlink them or copy a modified version of your module to script/*/modules-enabled, these are the modules to be loaded.

The module loader will scan each folder in modules-enabled for init.lua to load it.
If your module uses/creates global variables, you can put them in globals.lua which is searched and executed prior init.lua.

Modules are beeing loaded on "started"-event with no dependency-checking available yet.

On "shutdown"-event all modules are unloaded. This should also take care of any registered event functions. However if you want to store something, define the unload function within your module which then will be executed before unloading.