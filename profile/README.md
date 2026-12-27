# fuxedo

An open source implementation of the X/Open XATMI specification with Oracle Tuxedo
extensions. The goal is source compatibility: recompile your application against
fuxedo and it runs. Configuration file formats and conventions (UBBCONFIG, TUXCONFIG,
FML/VIEW tables, TM_MIB) are kept compatible too.

## Compatibility, tested for real

Compatibility with Oracle Tuxedo is pinned by test, not claimed. The same suites
run against fuxedo and against the real 12.2.2 and 22.1 libraries in CI, including
buffer round-trips, error-code matrices, flag validation, build tool command lines
captured by a spy compiler, and administration output on booted domains. Where 12.x
and 22.x disagree, the tests pin both.

The full inventory lives in [docs/compat.md](https://github.com/fuxedo/fuxedo/blob/master/docs/compat.md).

## Platforms

Linux (RHEL 8/9/10, Ubuntu, Debian), AIX, Solaris 10 / SPARC. C and C++ throughout,
no runtime beyond libc, libstdc++, and OpenSSL.

## Quick start

```

git clone https://github.com/fuxedo/fuxedo
cd fuxedo
./autogen.sh && ./configure && make
make check
sudo make install

```

Then build the classic simpapp:

```

export TUXDIR=/usr/local
buildserver -o simpserv -f simpserv.c -s TOUPPER
buildclient -o simpcl -f simpcl.c

```

## Bindings and tools

- [tuxedo-python](https://github.com/aivarsk/tuxedo-python) - Python 3 bindings
- [tuxedo-go](https://github.com/aivarsk/tuxedo-go) - Go bindings
- [tuxtrace](https://github.com/fuxedo/tuxtrace) - ULOG-based request tracing
- [tuxmon](https://github.com/fuxedo/tuxmon) - top-style domain monitor

## License

MIT. Copyright (C) 2017 Aivars Kalvans.
