# GSoC 2026: Application libraries on Unikraft

Work log for my Google Summer of Code 2026 project with [Unikraft](https://unikraft.org),
a 350 hour project focused on bringing the platform's application library ports up to
current upstream releases.

In total: 12 pull requests, 6 library ports updated, 2 core fixes, 1 module that had never
linked completed, 3 write-ups.

## Context

Unikraft builds unikernels: the application and only the kernel parts it actually needs get
compiled into a single bootable image, with no separate OS underneath. That is good for boot
time and image size, but it means an application cannot assume a normal Linux userspace is
there. Anything the app calls has to exist in the libc and syscall layer that Unikraft
provides, and a lot of it either is not implemented or behaves slightly differently.

So porting is rarely about the application logic. Most of the time goes into three things:
making the upstream build system produce something Unikraft can link, finding which syscalls
the app depends on that are missing or stubbed, and dealing with upstream code that assumes
behaviour Unikraft does not have yet.

There is a fourth thing that turned out to matter just as much, and which I did not expect
going in: the ports carry files that a normal upstream build generates, and those files
quietly go stale. A port keeps building fine for years after its bundled version has moved
on, right up until something references a symbol that only a newer generator would have
emitted.

## Upstream contributions

All of these are complete and validated end to end; they are waiting on maintainer
review rather than on further work from my side.

Status as of 24 August 2026.

### Library ports

| PR | Repo | What it does | Status |
|----|------|--------------|--------|
| [#12](https://github.com/unikraft/lib-sqlite/pull/12) | unikraft/lib-sqlite | SQLite `3.40.1` -> `3.53.1` | awaiting review |
| [#12](https://github.com/unikraft/lib-lua/pull/12) | unikraft/lib-lua | Lua `5.4.4` -> `5.4.8` | awaiting review |
| [#22](https://github.com/unikraft/lib-nginx/pull/22) | unikraft/lib-nginx | Nginx `1.15.6` -> `1.30.0` | awaiting review |
| [#23](https://github.com/unikraft/lib-nginx/pull/23) | unikraft/lib-nginx | Complete the STREAM module, which had never linked | awaiting review |
| [#17](https://github.com/unikraft/lib-redis/pull/17) | unikraft/lib-redis | Redis `7.0.11` -> `8.0.2` | awaiting review |
| [#25](https://github.com/unikraft/lib-python3/pull/25) | unikraft/lib-python3 | CPython `3.10.11` -> `3.13.14` | awaiting review |
| [#10](https://github.com/unikraft/lib-libgo/pull/10) | unikraft/lib-libgo | libgo, GCC `12.1.0` -> `14.4.0` | awaiting review |

### Core and infrastructure

| PR | Repo | What it does | Status |
|----|------|--------------|--------|
| [#1832](https://github.com/unikraft/unikraft/pull/1832) | unikraft/unikraft | `extern "C"` guard in `ectx.h` for C++ compatibility | awaiting review |
| [#1877](https://github.com/unikraft/unikraft/pull/1877) | unikraft/unikraft | Handle `_SC_CLK_TCK` in `sysconf()` | awaiting review |
| [#106](https://github.com/unikraft/catalog-core/pull/106) | unikraft/catalog-core | Enable `LIBPOSIX_TTY_STDOUT_SERIAL` in the SQLite defconfig | awaiting review |

### Write-ups

| PR | Repo | What it does | Status |
|----|------|--------------|--------|
| [#564](https://github.com/unikraft/docs/pull/564) | unikraft/docs | Blog post 1: SQLite, Lua, Redis | merged |
| [#570](https://github.com/unikraft/docs/pull/570) | unikraft/docs | Blog post 2: Nginx, STREAM, Python3 | awaiting review |
| [#576](https://github.com/unikraft/docs/pull/576) | unikraft/docs | Blog post 3: Python3, Redis rework, libgo | awaiting review |

## Ports

### SQLite `3.40.1` -> `3.53.1`

Status: working, validated on `qemu/x86_64`.

The most straightforward of the six. The upgrade also surfaced a defconfig problem in
catalog-core: without `LIBPOSIX_TTY_STDOUT_SERIAL` the application produces no output at
all, which is addressed in a separate PR against catalog-core.

### Lua `5.4.4` -> `5.4.8`

Status: working, validated on `qemu/x86_64`.

A clean version bump. Tested with `app-helloworld` running `-e print(_VERSION)`; running a
script from the initrd fails on core `0.21` for reasons unrelated to the library.

### Nginx `1.15.6` -> `1.30.0`

Status: working, validated on `qemu/x86_64` with `curl` against the running unikernel.

Eight years of upstream changes. Sources moved (the HTTP/2 Huffman coding files were renamed
and moved up a directory), HTTP/2 proxy support was split into a new module that the existing
proxy module calls into, and two sources no longer exist upstream. A pre-existing bug also
turned up: `ngx_http_limit_req_module.c` was listed twice, once under the wrong config option.

The STREAM module is covered separately below.

### Redis `7.0.11` -> `8.0.2`

Status: working, validated with `redis-cli` (`PING`, `SET`, `GET`, `INFO`).

Worth flagging separately from the technical work: this is also a licence change. Redis
`7.0.11` is BSD-3-Clause. Redis moved to a dual SSPL/RSALv2 licence in `7.4`, and `8.0`
returned to open source under AGPLv3. The port fetches sources from upstream rather than
vendoring them, so this does not change what the repository itself distributes, but it is
a decision the maintainers should be aware of rather than something to discover after a
merge.

On the technical side, Redis 8 introduces `fast_float`, a C++ implementation of `strtod`.
See the notes below for why the port provides its own C implementation instead of pulling in
a C++ toolchain.

### CPython `3.10.11` -> `3.13.14`

Status: working, runs `hello.py` on the unikernel.

The largest of the upgrades. Four of the five existing patches no longer applied and had to
be rewritten or dropped, a fair amount of the source tree was reorganised, and the build
needed a new rule to generate CPython's frozen module headers. It also depends on a core fix
without which no Python application can start at all.

### libgo, GCC `12.1.0` -> `14.4.0`

Status: working, runs a Go program that prints `runtime.Version()`.

Before this upgrade the port could not be built on any current distribution. See the notes
below.

## Notes on specific problems

### `sysconf(_SC_CLK_TCK)` returned 0, so no Python application could start

CPython `3.13` reads `_SC_CLK_TCK` while initialising the `posix` module and treats a
non-positive result as fatal:

```text
RuntimeError: cannot read ticks_per_second
Fatal Python error: _PyImport_InitExternal: external importer setup failed
```

Unikraft's `sysconf()` in `lib/posix-sysinfo` handles a small set of names and falls through
to `return 0` for everything else, and `_SC_CLK_TCK` was not among them. In `3.10` this value
was read lazily, only when `os.times()` was called, so the gap went unnoticed. Fixed in
[unikraft/unikraft#1877](https://github.com/unikraft/unikraft/pull/1877) by returning `100`,
matching what musl reports on Linux.

### The Nginx STREAM module had never linked

While removing a source that no longer exists upstream I noticed the STREAM section of
`Makefile.uk` listed plenty of feature modules but none of the core sources they depend on:
`ngx_stream_handler.c`, `ngx_stream_variables.c`, `ngx_stream_script.c`,
`ngx_stream_upstream.c` and `ngx_stream_upstream_round_robin.c`. These are not new files, so
STREAM had almost certainly never linked successfully in this port.

Adding them was not enough: `ngx_stream_upstream_zone_module.c` needs struct members guarded
by `NGX_STREAM_UPSTREAM_ZONE`, which upstream's `configure` defines. Unikraft ships a static
`ngx_auto_config.h` instead, and while the HTTP equivalent was defined there, the STREAM one
was missing entirely.

Validated with a real TCP proxy: a `stream` block listening on port 9000 forwarding to a
backend on the host, exercised with `curl` through the proxy.

### Redis 8 pulls in a C++ dependency the unikernel does not need

`fast_float` is a C++ implementation of `strtod` used by `util.c`. My first approach was to
wire the C++ toolchain into the build to satisfy it, which meant bringing in libcxx,
libcxxabi, libunwind and compiler-rt for an application that otherwise needs none of them.
That combination turned out to be fragile with a GCC host toolchain.

The port now provides a small `strtod`-based implementation of `fast_float_strtod()` instead.
Redis already falls back to `strtod` for inputs `fast_float` does not handle, such as
hexadecimal literals, so behaviour is unchanged and the C++ dependency disappears.

### `__builtin_cpu_supports()` needs `__cpu_model` from libgcc

`bitops.c` and `hyperloglog.c` call it to choose between optimised and generic code paths,
which pulls in `__cpu_model` from libgcc. libgcc is not linked into the unikernel, so the
build fails at link time. Both call sites are guarded by macros Redis defines in its own
`config.h` and both have generic fallbacks, so a patch leaving `HAVE_POPCNT` and `HAVE_AVX2`
undefined resolves it.

### `-U __linux__` makes a static function disappear

`socketmodule.c` failed to link with an undefined reference to `sock_decode_hostname`, which
is `static` and used in the same file. Unikraft compiles with `-U __linux__`, which sends
`socketmodule.c` down a chain of platform hacks ending in `#undef HAVE_GETHOSTBYNAME_R`. The
function's definition is guarded by that macro, but one of its call sites is guarded by a
different one, so the call survived and the definition did not. Defining `HAVE_GETHOSTBYNAME`
in the port's `pyconfig.h` keeps the definition.

### CPython's frozen module headers are never generated

`Python/frozen.c` includes 23 headers containing frozen bytecode for `importlib`, `zipimport`,
`os`, `site` and others. CPython produces them during its own build; the Unikraft build
compiles the sources directly and never triggers that step. The port now has a `UK_PREPARE`
rule that generates them beforehand, which is the same pattern the Redis port uses for
`release.h`.

### Generated files go stale and fail silently

This came up twice, and is the thing I would most want to know before starting a port upgrade.

In the Python port, `_sysconfigdata.py` holds the build configuration that `sysconfig` reads
at runtime. The one in the tree had been generated by a `3.7` build, six releases behind the
`3.10` the port actually built, and still referenced `libpython3.7m.a` with an ABI suffix
removed in `3.8`.

In libgo it is worse, because there is a whole set of them: `sysinfo.go`, `libcalls.go`,
`goroot.go` and several `linknames` files, all produced by `mksysinfo.sh`, `mkrsysinfo.sh`
and `mklinknames.awk` during a normal GCC build. The ones in the port were generated by a
`12.1.0` build and were missing symbols the `14.x` runtime references, such as `prlimit`,
`_libgo_loff_t_type` and `buildVersion`. Regenerating them means configuring and building the
new GCC on the host.

Neither failure points at the stale file. The build keeps going until something references a
symbol that is not there, and the error names the source that wanted it.

### libgo could not be built on any current distribution

Before touching anything I tried building the port as it was, to have a baseline:

```text
error: implicit declaration of function '__builtin_ia32_cvtne2ps2bf16_v16hi';
did you mean '__builtin_ia32_cvtne2ps2bf16_v16bf'?
```

GCC `12.1.0`'s own i386 intrinsics headers reference built-ins that were renamed in later
releases, so they no longer compile against a GCC 13 or newer host compiler. Since current
distributions ship GCC 13, 14 or 15, the port was unbuildable. Installing `gcc-12` alongside
confirmed the baseline worked. The same rule applies after the upgrade: building the port now
needs a host GCC of at least the same major version as the bundled sources.

### Debugging without output

The Python port booted and then went quiet: no output, no crash, no error. I spent a long
time inside the interpreter's startup path, attaching GDB and walking the scheduler's thread
list by hand, before checking whether anything could print at all.

The Unikraft banner is written with `fprintf` to stdout, and it was missing too, which meant
the problem had nothing to do with Python. My build had stale objects from before I updated
the core, and the core had since gained a fix in `lib/posix-tty`. A clean rebuild brought the
banner back, and with it the actual error message the interpreter had been producing all
along.

When a program produces no output, the first question is not what the program is doing wrong,
but whether output works at all.

## Building

Each port is tested against an application from
[catalog-core](https://github.com/unikraft/catalog-core), except libgo, which uses
[app-helloworld-go](https://github.com/unikraft/app-helloworld-go).

The general shape is the same for all of them: clone catalog-core, replace the library with
the branch under test, configure from the app's defconfig, build, and run under QEMU. Taking
Nginx as the example:

```console
git clone https://github.com/unikraft/catalog-core.git
cd catalog-core && ./setup.sh
rm -rf repos/libs/nginx
git clone -b update-nginx-1.30.0 \
    https://github.com/RaduAndreiTudorica/lib-nginx.git repos/libs/nginx
cd nginx && ./setup.sh && make distclean
wget -O /tmp/defconfig https://raw.githubusercontent.com/unikraft/catalog-core/refs/heads/main/nginx/.scripts/defconfig/qemu.x86_64
UK_DEFCONFIG=/tmp/defconfig make defconfig
make -j $(nproc)
./workdir/unikraft/support/scripts/mkcpio initrd.cpio ./rootfs/
qemu-system-x86_64 -nographic -m 64 -cpu max \
    -netdev user,id=en0,hostfwd=tcp::8080-:80 -device virtio-net-pci,netdev=en0 \
    -kernel workdir/build/nginx_qemu-x86_64 \
    -append "nginx netdev.ip=10.0.2.15/24:10.0.2.2::: vfs.fstab=[ \"initrd0:/:extract::ramfs=1:\" ] -- -c /nginx/conf/nginx.conf" \
    -initrd ./initrd.cpio
```

Then, from another terminal:

```console
curl -I http://localhost:8080
```

which should report `Server: nginx/1.30.0`.

A few things that are not in any README and cost time to rediscover:

- `-cpu max` is needed for anything using lwip. lwip wants a randomness source at
  initialisation and the default emulated CPU has no `RDRAND`, so the unikernel crashes
  during boot without it.
- `unzip` is required for the SQLite port, and is not in catalog-core's documented
  requirements.
- `gccgo` must be installed on the host for libgo. The makefile generator shells out to
  `go list`, which fails silently without it, and the build then dies on a missing generated
  Makefile with no obvious cause.
- The Python port needs Docker to build its rootfs, and `PYTHONHOME` has to be overridden on
  the command line: the defconfig sets `/lib/python3.13` while the Docker rootfs installs the
  standard library under `/usr/local/lib/python3.13`.
- Building the Nginx and Redis ports over the bridge setup in their READMEs needs `sudo`.
  User-mode networking with `hostfwd`, as above, does not.

Per-PR commands, including the ones for Redis, Python3 and libgo, are in the testing document
shared with my mentors.

## Future work

Things I ran into but did not fix, either because they were outside the scope of the project
or because I found them too late:

- **Lua scripts from the initrd fail on core `0.21`.** The library itself works; loading a
  script from the initrd does not. The cause is in the core rather than in the port, and I
  did not track it down.
- **The Python defconfig and the Docker rootfs disagree on `PYTHONHOME`.** The defconfig sets
  `/lib/python3.13`, the rootfs installs the standard library under
  `/usr/local/lib/python3.13`. Right now you have to override it on the command line. One of
  the two should change so that the documented invocation works as written.
- **Generated files should be generated, not committed.** Both the Python and libgo ports
  carry files that a normal upstream build produces, and both had gone stale by several
  releases. The Nginx and Redis ports already use `UK_PREPARE` rules to generate what they
  need at build time. Doing the same for `_sysconfigdata.py` and for the libgo `mksysinfo`
  output would stop this class of bug from coming back on the next upgrade. For libgo this is
  awkward, since it means building GCC on the host, so it may need a different approach.
- **The libgo port needs a documented host GCC requirement.** Building it now requires a host
  compiler at least as new as the bundled sources. That constraint is not written down
  anywhere, and hitting it produces an error that does not suggest the cause.
- **Nothing tests these ports automatically.** Every port here was validated by hand. A
  minimal smoke test per port, of the kind the build commands above already describe, would
  catch a stale port long before someone tries to upgrade it.

## Acknowledgements

Thanks to my mentors, Sriprad Potukuchi, Stefan Jumarea and Razvan Deaconescu, for the reviews and for pointing
me in the right direction when I was stuck, and to the Unikraft community on Discord, where
questions actually get answered. A lot of what is written above I only understood because
someone took the time to explain it.
