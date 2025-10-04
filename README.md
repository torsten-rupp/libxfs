# libxfs
XFS file system utility functions as a library

Original code from: https://github.com/Thomas-Tsai/partclone/tree/master

# Build

```
mkdir build
cd build
cmake ..
make
```

# Install

```
cd build
make install
```

# Usage

Add the library and the include search path to your project, e. g.

```
CC_FLAGS=-I/usr/local/include
LD_FLAGS=-L/usr/local/lib -lxfs
```

and in the code

```
#include <libxfs/libxfs.h>
```
