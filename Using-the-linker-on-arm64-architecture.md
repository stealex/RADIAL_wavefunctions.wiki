## Goal
This guide shows how to fix the **linking issues** when building the project on a system with `arm64` architecture. It should work on UNIX-based operating systems such as Linux and macOS.

## Problem description
When running `make` on the root directory of this project, the following command will be executed alongside the building process:
```bash
ld -r -arch ${ARCH} $^ -o $@
```

If the project is built on macOS with ARM architecture (e.g., M1 macs), the following logs are generated:
```bash
make                                                                                                                    ─╯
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
3. Fotran version: `GNU Fortran 13.2.0`