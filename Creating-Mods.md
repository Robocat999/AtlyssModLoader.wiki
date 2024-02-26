### Intial Setup
Modding ATLYSS through the AtlyssModLoader will require some setup for the coding environment.
1. A method of patching code. [Harmony](https://github.com/pardeike/Harmony) is the recommended library for handling this, and the mod loader is built with it in mind. Visual Studio 2022 can import Harmony using NuGet.
2. The ability to compile to a .dll with Net Framework 4.x. Net Framework 4.6 is what AtlyssModLoader is released with. Visual Studio 2022 can be set to 4.6 in the project properties.
3. An IDE which can pull in outside references. This lets you refrence types from Unity and ATLYSS. Visual Studio 2022 can do this.