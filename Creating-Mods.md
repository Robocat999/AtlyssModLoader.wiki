### Initial Setup
Modding ATLYSS through the AtlyssModLoader will require some setup for the coding environment.
1. A method of patching code. [Harmony](https://github.com/pardeike/Harmony) is the recommended library for handling this, and the mod loader is built with it in mind. Visual Studio 2022 can import Harmony using NuGet.
2. The ability to compile to a .dll with Net Framework 4.x. Net Framework 4.6 is what AtlyssModLoader is released with. Visual Studio 2022 can be set to 4.6 in the project properties.
3. An IDE which can pull in outside references. This lets you reference types from Unity and ATLYSS. Visual Studio 2022 can do this.

### Baseline Mod Framework
Every mod should have at minimum four things:
1. A `public static class`. Avoid using class names that appear in ATLYSS, as it uses the global namespace.
2. A `public static void Init()` in the above class. This will be called by the loader on game startup.
3. A `namespace`, ideally unique to the mod. Namespaces help prevent conflicts with other mods and with ATLYSS code.
4. A way to patch the ATLYSS's code. Harmony is recommended, as the mod loader is built around supporting it.

All mods rotate around the `Init()`. When ATLYSS starts up, the loader will call the `Init()` of every mod in the Mods folder. Thus, all code you wish to run, typically a suite of patches, will need to be called from `Init()`.