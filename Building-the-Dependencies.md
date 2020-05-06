This is a work in progress, right now it's really just notes.

`SFBAudioEngine` relies on third-party libraries for most audio decoders.

Currently the C++ portions of `SFBAudioEngine` are built with `-std=libgnu++14 -stdlib=libc++`. The C++ dependencies (`TagLib` and `libtta-cpp`) must be built using the same flags or *bad things* will happen at runtime.

## iOS Dependencies
I highly recommend using `iconfigure` from [ios-autotools](https://github.com/szanni/ios-autotools).

For example, to build `libogg`:
1. `cd libogg`
2. `CFLAGS="-std=gnu11" PREFIX=/tmp/sfb/ios ./iconfigure arm64`
3. `make && make install && make clean`
4. `CFLAGS="-std=gnu11" PREFIX=/tmp/sfb/ios-simulator ./iconfigure x86_64`
5. `make && make install && make clean`
6. `lipo /tmp/sfb/ios/lib/libogg.a /tmp/sfb/ios-simulator/lib/libogg.a -create -output /path/to/SFBAudioEngine/Libraries/iphoneos/lib/libogg.a`
7. `mv /tmp/sfb/ios/include/ogg /path/to/SFBAudioEngine/Libraries/iphoneos/include`
