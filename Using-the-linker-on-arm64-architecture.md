## Goal
This guide shows how to fix the **linking issues** when building the project on a system with `arm64` architecture. It should work on UNIX-based operating systems such as Linux and macOS.

## Problem description
When running `make` on the root directory of this project, the following command will be executed alongside the building process:
```bash
ld -r -arch ${ARCH} $^ -o $@
```

If the project is built on macOS with ARM architecture (e.g., M1 macs), the following logs are generated:
```bash
make
mkdir -p build
gfortran -g -fPIC -fno-automatic -fno-backslash -fno-second-underscore -falign-commons -c src/radial.f -o build/libFortran -Jbuild
g++-13 -Iinclude -MMD -MP -Wpacked -std=c++11 -Wall -g -c src/config_utility.cc -o build/config_utility_c.o  -L/usr/local/lib -lstdc++ -lm
g++-13 -Iinclude -MMD -MP -Wpacked -std=c++11 -Wall -g -c src/math_tools.cc -o build/math_tools_c.o  -L/usr/local/lib -lstdc++ -lm
g++-13 -Iinclude -MMD -MP -Wpacked -std=c++11 -Wall -g -c src/radial_interface.cc -o build/radial_interface_c.o  -L/usr/local/lib -lstdc++ -lm
ld -r -arch arm64 build/config_utility_c.o build/math_tools_c.o build/radial_interface_c.o -o build/libCPP
g++-13 -Iinclude -MMD -MP -Wpacked -std=c++11 -Wall -g -c main.cc -o build/main -L/usr/local/lib -lstdc++ -lm
mkdir -p bin
g++-13  -L/usr/local/lib -lstdc++ -lm -Iinclude -MMD -MP -Wpacked -std=c++11 -Wall -g -lgfortran -o bin/main build/libFortran build/libCPP build/main
ld: warning: ignoring duplicate libraries: '-lgcc', '-lstdc++'
0  0x102827648  __assert_rtn + 72
1  0x10275bfac  ld::AtomPlacement::findAtom(unsigned char, unsigned long long, ld::AtomPlacement::AtomLoc const*&, long long&) const + 1204
2  0x102771924  ld::InputFiles::SliceParser::parseObjectFile(mach_o::Header const*) const + 15164
3  0x10277ee30  ld::InputFiles::parseAllFiles(void (ld::AtomFile const*) block_pointer)::$_7::operator()(unsigned long, ld::FileInfo const&) const + 420
4  0x185d29950  _dispatch_client_callout2 + 20
5  0x185d3cba0  _dispatch_apply_invoke + 176
6  0x185d29910  _dispatch_client_callout + 20
7  0x185d3b3cc  _dispatch_root_queue_drain + 864
8  0x185d3ba04  _dispatch_worker_thread2 + 156
9  0x185ed30d8  _pthread_wqthread + 228
ld: Assertion failed: (resultIndex < sectData.atoms.size()), function findAtom, file Relocations.cpp, line 1336.
collect2: error: ld returned 1 exit status
make: *** [bin/main] Error 1
```

### Platform details

1. OS: macOS Sonoma (`14.0-23A344`) with M1.
2. GCC version: `GCC 13.2.0`
3. FORTRAN version: `GNU Fortran 13.2.0`
4. Linker details:
```bash
ld -v
@(#)PROGRAM:ld  PROJECT:dyld-1015.7
BUILD 18:48:48 Aug 22 2023
configured to support archs: armv6 armv7 armv7s arm64 arm64e arm64_32 i386 x86_64 x86_64h armv6m armv7k armv7m armv7em
will use ld-classic for: armv6 armv7 armv7s arm64_32 i386 armv6m armv7k armv7m armv7em
LTO support using: LLVM version 15.0.0 (static support for 29, runtime is 29)
TAPI support using: Apple TAPI version 15.0.0 (tapi-1500.0.12.3)
```

## Underlying issue

The new Xcode `15.0` release introduced several issues with the linker (see [here](https://developer.apple.com/documentation/xcode-release-notes/xcode-15-release-notes#Linking)). Namely: *Binaries using symbols with a weak definition crash at runtime on iOS 14/macOS 12 or older. This impacts primarily C++ projects due to their extensive use of weak symbols. (114813650) (FB13097713)*

## Solution

The workaround is to add the `-ld_classic` extra flag to the `ld` command.

Since this project is using a Makefile, the flags can be defined in the `LDFLAGS` variable. As such, one can simply set `LDFLAGS :=-L/usr/local/lib -lstdc++ -ld_classic` within the Makefile and everything should be good to go.

[This commit](https://github.com/stealex/RADIAL_wavefunctions/commit/5bb35805eeb74f0b284b1df2f4bebd96bc460ccd) handles the linking issue.

📌 Keep in mind that if the project is being built on a system with the same arm64 architecture, but older version of Xcode, GCC, or `ld`, then this issue might not occur.

## Other resources

See: https://developer.apple.com/forums/thread/737707