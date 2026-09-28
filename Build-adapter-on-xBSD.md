**Update (2026):** Starting from adapter version 2.1.0.0, `std::tr1` is no longer required to build the adapter. The adapter uses C++11 and can be built with Clang as well as GCC.

The libecap dependency may still require TR1 support, so GCC may still be required when building the complete eCAP stack on xBSD systems.

**Build adapter on xBSD**

On modern xBSD (FreeBSD/OpenBSD) default compiler is Clang, which not contain TR1.

Due to compatibility reasons, Measurement Factory still not release new version of dependent library libecap (and, of course, still not modify Squid itself).

To workaround [this issue](https://bugs.launchpad.net/bugs/1835452), and build adapter on xBSD anyway, special steps requires.

Install GCC (not included in xBSD by default now):

```
pkg install lang/gcc
```
GCC contains TR1 for backward compatibility in STL and can build all.

Then set compiler environments and build zlib:

```
set CC=`which gcc`
set CXX=`which g++`

./configure && make && make install
```
Then build libecap (currently 1.0.1) as follows:

```
./configure 'CXX=/usr/local/bin/g++' 'CXXFLAGS=-O2 -m64 -pipe -fPIC'

make && make install-strip
```

It is important to explicity specify -fPIC.

Finally, build adapter as follows:

```
./configure 'CXX=/usr/local/bin/g++' 'CXXFLAGS=-m64 -std=c++11 -fPIC' 'CPPFLAGS=-I/usr/local/include' 'LDFLAGS=-L/usr/local/lib'

make && make install-strip
```
Configure additional features if requires.