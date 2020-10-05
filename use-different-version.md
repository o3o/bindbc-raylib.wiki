`raylib` evolves rapidly and Ramon often releases new untagged versions (development versions).

`bindbc-raylib` can use either stable versions (eg 3.0.0) or development versions.
Obviously it is necessary clone and compile the raylib correct version.

## Convention
We use different branches for different versions of raylib.
Branches related to a tagged versions have the same tag name with prefix `v` (eg. `v2.6.0`, `v3.0.0`),
branches related to development versions have name derived form git hash code with prefix `g`.

For example, in order to checkout development version `72443f8f`:

```
$ git checkout -b g72443f8f  72443f8f
```
Now we are on branch `g72443f8f`. The D version derives from `git describe`:

```
$ git describe --tags
3.0.0-70-g72443f8f
```

raylib versions can be configured by adding appropriate `versions` directive in your dub file.
`bindbc-raylib` defines a D version identifier for each raylib version.

The following table lists each identifier and the raylib versions they enable:

| raylib version     | raylib commit | Version ID |
| ---                | ---           | ---        |
| 2.5.0              |               | Default    |
| 2.6.0              | `117696a8`    | RAYLIB_260 |
| 3.0.0              | `7ef114d1`    | RAYLIB_300 |
| 3.0.0-70-g72443f8f | `72443f8f`    | RAYLIB_300_70 |

For examples, in order to use raylib version 2.6.0:

__dub.json__
```
"versions": [ "RAYLIB_260" ],
```

__dub.sdl__
```
versions "RAYLIB_260"
```

## Clone raylib
First of all, clone full raylib repository:
```
$ cd ~/cc
$ git clone https://github.com/raysan5/raylib.git
```

## raylib official version 3.0.0 (April 1)
Create new brach:
```
$ cd ~/cc/raylib
$ git checkout -b v3.0.0 3.0.0
$ git describe --tags
3.0.0

$ git log 3.0.0
commit 7ef114d1da2c34a70bba5442497103441647d8f3 (tag: 3.0.0)
Author: Ray <raysan5@gmail.com>
Date:   Wed Apr 1 11:07:01 2020 +0200

```
then [compile and install](#compile-and-install).

To use raylib version 3.0.0 in your D projects:

__dub.json__
```
"versions": [ "RAYLIB_300" ],
```

__dub.sdl__
```
versions "RAYLIB_300"
```

## raylib commit 3.0.0-70 (May 2)
Is based on commit `72443f8f25b1f8ded3b05da17857b7eeb1556b35` (May 2 11:56:24 2020 +0200).
Create new brach:
```
$ git checkout -b g72443f8f 72443f8f
$ git describe --tags
3.0.0-70-g72443f8f
```

then [compile and install](#compile-and-install).

This commit introduces breaking change:

- Added IsWindowFocused(), GetWindowScaleDPI
- Removed LoadImagePro()
- Reviewed ImageDrawText() params order


```
@@ -873,7 +871,8 @@
 RLAPI bool WindowShouldClose(void);                               // Check if KEY_ESCAPE pressed or Close icon pressed
 RLAPI void CloseWindow(void);                                     // Close window and unload OpenGL context
 RLAPI bool IsWindowReady(void);                                   // Check if window has been initialized successfully
+RLAPI bool IsWindowFocused(void);                                 // Check if window has been focused
@@ -895,6 +894,7 @@
 RLAPI Vector2 GetWindowPosition(void);                            // Get window position XY on monitor
+RLAPI Vector2 GetWindowScaleDPI(void);                            // Get window scale DPI factor
 RLAPI const char *GetMonitorName(int monitor);                    // Get the human-readable, UTF-8 encoded name of the primary monitor
@@ -1106,7 +1106,6 @@
 // NOTE: This functions do not require GPU access
 RLAPI Image LoadImageEx(Color *pixels, int width, int height);                                           // Load image from Color array data (RGBA - 32bit)
-RLAPI Image LoadImagePro(void *data, int width, int height, int format);                                 // Load image from raw data with parameters
 RLAPI Image LoadImageRaw(const char *fileName, int width, int height, int format, int headerSize);       // Load image from RAW file data
@@ -1168,8 +1167,8 @@
-RLAPI void ImageDrawText(Image *dst, Vector2 position, const char *text, int fontSize, Color color);     // Draw text (default font) within an image (destination)
-RLAPI void ImageDrawTextEx(Image *dst, Vector2 position, Font font, const char *text, float fontSize, float spacing, Color color); // Draw text (custom sprite font) within an image (destination)
+RLAPI void ImageDrawText(Image *dst, const char *text, int posX, int posY, int fontSize, Color color);   // Draw text (using default font) within an image (destination)
+RLAPI void ImageDrawTextEx(Image *dst, Font font, const char *text, Vector2 position, float fontSize, float spacing, Color tint); // Draw text (custom sprite font) within an image (destination)
```

To use raylib version 3.0.0-70 in your D projects:

__dub.json__
```
"versions": [ "RAYLIB_300_70" ],
```

__dub.sdl__
```
versions "RAYLIB_300_70"
```

(`RAYLIB_301` is deprecated)


## Compile and install
Compile as shared library (see [raylib wiki](https://github.com/raysan5/raylib/wiki)):

```
$ cd raylib/src
$ make RAYLIB_LIBTYPE=SHARED
$ sudo make install RAYLIB_LIBTYPE=SHARED
```
