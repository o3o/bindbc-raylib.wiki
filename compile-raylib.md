raylib evolves rapidly and Ramon often releases new untagged versions (development versions).

bindbc-raylib can use either stable versions (eg 3.0.0) or development versions.
Obviously it is necessary clone and compile the raylib correct version.

In the following examples we use `~/cc/raylib` for raylib source code and `~/d/bindbc-raylib` for bindbc-raylib source code.

## Clone
First of all, clone full raylib repository:
```
$ cd ~/cc
$ git clone https://github.com/raysan5/raylib.git
```
at this point we use different branches for different versions of raylib.

Ramon calls tags "2.6.0", "3.0.0"....
```
$ git tag
1.0.4
1.0.6
1.1.1
1.2.2
1.3.0

```
by convention branches have the same name with prefix `v`, so `v2.6.0`, `v3.0.0`,

### raylib official version 3.0.0 (April 1)

```
$ git clone -b v3.0.0 3.0.0
$ git describe --tags
3.0.0

$ git log 3.0.0
commit 7ef114d1da2c34a70bba5442497103441647d8f3 (tag: 3.0.0)
Author: Ray <raysan5@gmail.com>
Date:   Wed Apr 1 11:07:01 2020 +0200

```

### raylib version 3.0.0-70 (May 2)
This binding is based on commit `72443f8f25b1f8ded3b05da17857b7eeb1556b35` (May 2 11:56:24 2020 +0200)

```
$ git checkout -b v3.0.1 72443f8f
$ git describe --tags
3.0.0-70-g72443f8f
```

## Compile and install
Compile as shared library (see [raylib wiki](https://github.com/raysan5/raylib/wiki)):

```
$ cd raylib/src
$ make RAYLIB_LIBTYPE=SHARED
$ sudo make install RAYLIB_LIBTYPE=SHARED
```


