## Enable support for raylib version 3.0 (April 1)

Create new branch:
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

then [compile and install](#compile-and-install):
```
$ cd raylib/src
$ make RAYLIB_LIBTYPE=SHARED
$ sudo make install RAYLIB_LIBTYPE=SHARED
```

To use raylib version 3.0.0 in your D projects:

__dub.json__
```
"versions": [ "RAYLIB_300" ],
```

__dub.sdl__
```
versions "RAYLIB_300"
```


