# install dependencies

## RStudio installation


### macos install

https://posit.co/download/rstudio-desktop/

use macports to install R etc.

#### troubleshooting

install.packages("tidyverse") fails on macos M2 chip at the moment

```
ld: warning: argument missing after -rpath
ld: can't map file, errno=22 file '/opt/local/lib/libgcc' for architecture arm64
clang: error: linker command failed with exit code 1 (use -v to see invocation)
make[1]: *** [libuv.la] Error 1
make: *** [libuv-1.38.1/.libs/libuv.a] Error 2
ERROR: compilation failed for package ‘fs’
```