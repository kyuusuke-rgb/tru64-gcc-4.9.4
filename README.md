# GCC 4.9.4 for Tru64 UNIX V5.1B / DEC Alpha

Native GCC 4.9.4 port and runtime for Tru64 UNIX V5.1B on DEC Alpha.

This repository currently documents and distributes the verified EV56 build. An EV67 build is in progress and will be added after validation.

<img width="1897" height="515" alt="EV56 native bootstrap: Stage 2 / Stage 3 comparison successful" src="https://github.com/user-attachments/assets/70d69457-9d46-4fa2-b250-3be46cbbf02b" />


## Verified platform

- OS: Tru64 UNIX V5.1B
- Architecture: DEC Alpha
- Target: alphaev68-dec-osf5.1b
- GCC: 4.9.4
- Languages: C and C++
- CPU configuration: --with-cpu=ev56
- Bootstrap compiler: GCC 4.8.5
- Assembler: /usr/bin/as
- Linker: /usr/ccs/bin/ld
- Thread model: POSIX

## Build configuration

The installed compiler reports the following configuration:

/work2/gcc-4.9.4/configure
--prefix=/usr/local/gcc494
--enable-languages=c,c++
--disable-nls
--disable-libssp
--without-gnu-ld
--with-ld=/usr/ccs/bin/ld
--without-gnu-as
--with-as=/usr/bin/as
--with-cpu=ev56

The resulting compiler identifies itself as:

Target: alphaev68-dec-osf5.1b
Thread model: posix
gcc version 4.9.4 (GCC)

## EV56 runtime

Runtime archive:

gcc-4.9.4-tru64-alpha-ev56-runtime-PASS.tar.gz

The runtime archive contains 861 entries under the top-level gcc494/ directory.

Notable components include:

- gcc
- g++
- cpp
- gcov
- cc1
- cc1plus
- collect2
- lto-wrapper
- mips-tfile
- libgcc.a
- libgcc_eh.a
- libgcc_s.so
- libstdc++.a
- libstdc++.so
- GCC internal headers
- C++ standard library headers
- man pages and documentation

The complete archive file list is available at:

notes/gcc-4.9.4-ev56-runtime-filelist.txt

## Installation

The runtime archive has a top-level gcc494/ directory. Extracting the archive under /usr/local installs the runtime as /usr/local/gcc494.

cd /usr/local
gzip -dc gcc-4.9.4-tru64-alpha-ev56-runtime-PASS.tar.gz | tar xf -

Then add GCC 4.9.4 to PATH:

PATH=/usr/local/gcc494/bin:$PATH
export PATH

Verify the installation:

gcc -v
g++ -v

## Physical hardware verification

The EV56 runtime was verified on physical DEC Alpha hardware running Tru64 UNIX V5.1B.

Native C compilation and execution: PASS

Verified output:

GCC 4.9.4 C OK on Tru64 Alpha

Native C++ compilation and execution: PASS with -pthread.

For the tested C++ standard-library program, the Tru64 UNIX system pthread.h requires compilation with -pthread.

/usr/local/gcc494/bin/g++ -pthread test.cpp -o test-cxx
./test-cxx

Verified output:

GCC 4.9.4 C++ OK on Tru64 Alpha

## Runtime checksum

SHA-256:
4811fc57be49906b5d4ba991c3152a7243510be777948dde3ae76a1339fa01bf

Checksum files for the runtime and preserved research/build artifacts are available under checksums/.

## Repository scope

Large bootstrap build trees and research-preservation source archives are intentionally not committed directly to this Git repository.

The prebuilt EV56 runtime is intended to be distributed separately as a GitHub Release asset.

## Status

- EV56 runtime: verified on physical Tru64 UNIX V5.1B / Alpha hardware
- C: compile and execution verified
- C++: compile and execution verified with -pthread
- EV67: bootstrap and validation in progress

## Project scope

The goal of this repository is preservation and practical usability of newer GCC toolchains on Tru64 UNIX / DEC Alpha systems.

The repository emphasizes reproducible build information, preserved checksums, runtime packaging, and validation on actual Tru64 systems.

