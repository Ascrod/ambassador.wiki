## Building Ambassador

Ambassador runs on top of the Unified XUL Platform. Please refer to the [Pale Moon Developer Site](http://developer.palemoon.org/Main_Page) for build requirements and detailed instructions on how to get started with building Pale Moon and other applications on UXP. If you can build Pale Moon or Basilisk, you can build Ambassador.

Begin by downloading the source code and placing it in a directory named `ambassador` under the `application` directory of the UXP source tree. Then create a mozconfig file using one of the examples below. Finally, use `mach` to build and run the application.

### Example Windows Mozconfig

```
ac_add_options --enable-application=ambassador
ac_add_options --with-pthreads
ac_add_options --enable-devtools
ac_add_options --enable-optimize="-O2 -GS-"
ac_add_options --enable-jemalloc
ac_add_options --disable-debug-symbols
ac_add_options --disable-strip
ac_add_options --disable-install-strip
ac_add_options --disable-tests
ac_add_options --disable-av1
ac_add_options --disable-parental-controls
ac_add_options --disable-accessibility
ac_add_options --disable-crashreporter
ac_add_options --disable-updater
ac_add_options --disable-eme
ac_add_options --disable-webrtc
ac_add_options --disable-gamepad

#Uncomment the lines below if building 32-bit
#WIN32_REDIST_DIR=$VCINSTALLDIR/redist/x86/Microsoft.VC140.CRT
#WIN_UCRT_REDIST_DIR="C:/Program Files (x86)/Windows Kits/10/Redist/ucrt/DLLs/x86"

#Uncomment the lines below if building 64-bit
#WIN32_REDIST_DIR=$VCINSTALLDIR/redist/x64/Microsoft.VC140.CRT
#WIN_UCRT_REDIST_DIR="C:/Program Files (x86)/Windows Kits/10/Redist/ucrt/DLLs/x64"
#ac_add_options --target=x86_64-pc-mingw32
#ac_add_options --host=x86_64-pc-mingw32
```

### Example Linux Mozconfig

```
ac_add_options --enable-application=ambassador
ac_add_options --x-libraries=/usr/lib64
ac_add_options --with-pthreads
ac_add_options --enable-devtools
ac_add_options --enable-optimize="-O2 -w"
ac_add_options --enable-jemalloc
ac_add_options --enable-default-toolkit=cairo-gtk3
export MOZ_PKG_SPECIAL=gtk3
ac_add_options --disable-debug-symbols
ac_add_options --enable-strip
ac_add_options --enable-install-strip
ac_add_options --disable-tests
ac_add_options --disable-av1
ac_add_options --disable-parental-controls
ac_add_options --disable-accessibility
ac_add_options --disable-crashreporter
ac_add_options --disable-updater
ac_add_options --disable-eme
ac_add_options --disable-webrtc
ac_add_options --disable-gamepad
ac_add_options --disable-necko-wifi
```

### Example SunOS Mozconfig

```
ac_add_options --enable-application=ambassador
ac_add_options --x-libraries=/usr/lib64
ac_add_options --libdir=/usr/lib/amd64
ac_add_options --with-pthreads
ac_add_options --enable-devtools
ac_add_options --enable-optimize="-O2 -w"
ac_add_options --enable-jemalloc
ac_add_options --enable-default-toolkit=cairo-gtk3
export MOZ_PKG_SPECIAL=gtk3
ac_add_options --disable-debug-symbols
ac_add_options --enable-strip
ac_add_options --enable-install-strip
ac_add_options --disable-tests
ac_add_options --disable-av1
ac_add_options --disable-parental-controls
ac_add_options --disable-accessibility
ac_add_options --disable-crashreporter
ac_add_options --disable-updater
ac_add_options --disable-eme
ac_add_options --disable-webrtc
ac_add_options --disable-gamepad
ac_add_options --disable-necko-wifi

ac_add_options --target=x86_64-pc-solaris2.11
ac_add_optoins --host=x86_64-pc-solaris2.11
ac_add_options --with-toolchain-prefix=g

export PKG_CONFIG_PATH=/usr/lib/amd64/pkgconfig

#Uncomment the line below if building for Illumos-based systems
#export MOZ_PKG_SPECIAL=illumos
```
