## Configure
```
mkdir build
cd build
../tools/configure
```

Configure with the following options:
* Target platform: `200`
* LCD width: `320`
* LCD height: `240`
* Build Type: `N`
  - Alternatively, `A` and then `D` to enabled debugging.

Changes to `Makefile`:
```
export MEMORYSIZE=32

export LDOPTS= -lm -ldl -L/usr/lib -lSDL2 -lpthread

export RBDIR=/tmp/rockbox
export ROCKBOX_SHARE_PATH=/tmp/rockbox
export ROCKBOX_BINARY_PATH=/tmp/rockbox
export ROCKBOX_LIBRARY_PATH=/tmp/rockbox
```

Changes to `autoconf.h`:
```
#define ROCKBOX_DIR "/tmp/rockbox"
#define ROCKBOX_SHARE_PATH "/tmp/rockbox"
#define ROCKBOX_BINARY_PATH "/tmp/rockbox"
#define ROCKBOX_LIBRARY_PATH "/tmp/rockbox"
```

## Build
```
make && make fullzip
```