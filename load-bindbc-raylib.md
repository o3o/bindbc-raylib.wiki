The dynamic bindings require no special configuration when using DUB to manage your project. There is no link-time dependency.
At runtime, the raylib shared libraries are required to be on the shared library search path of the user's system.
On Windows, this is typically handled by distributing the raylib DLLs with your program.
On other systems, it usually means installing the raylib runtime libraries through a package manager.


To load the shared libraries, you need to call the appropriate load function. The load functions return a binding-specific value indicating either that the library failed to load (it couldn't be found), one or more symbols failed to load, or a version number that matches a global enum value based on the compile-time configuration.

```
import std.stdio;
import bindbc.raylib;

void main(string[] args) {
   /*
      This version attempts to load the raylib shared library using well-known variations
      of the library name for the host system.
   */
   RaylibSupport retVal = loadRaylib();
   if (retVal != raylibSupport) {
     // Handle error. For most use cases, this is enough. The error handling API in
     // bindbc-loader can be used for error messages. If necessary, it's  possible
     // to determine the primary cause programmtically:


    if (retVal == RaylibSupport.noLibrary) {
        // Raylib shared library failed to load
    } else if(RaylibSupport.badLibrary) {
        // One or more symbols failed to load. The likely cause is that the
        // shared library is for a lower version than bindbc-raylib was configured
        // to load (via RAYLIB_260, RAYLIB_300, etc.)
    }
   } else {
      // OK
      ....
   }
}
```
