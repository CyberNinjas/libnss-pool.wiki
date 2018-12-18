**Note: this documentation is for maintainers, and is updated frequently; for official documentation please consult the upstream `libnss-pool` [README](https://github.com/cinek810/libnss-pool#libnss-pool).**

## Dependencies

- [`#include <nss.h>`](https://sourceware.org/git/?p=glibc.git;a=blob;f=include/nss.h;h=c5b7c04c824a24751857bcb7c5893e4d80c6a147;hb=HEAD)
- [`#include <pwd.h>`](https://sourceware.org/git/?p=glibc.git;a=blob;f=include/pwd.h;h=fc995065d9b1c8bf0f51f537ac893e9e47dd2f17;hb=HEAD)
- [`#include <shadow.h>`](https://sourceware.org/git/?p=glibc.git;a=blob;f=include/shadow.h;h=366ea834829e7686e83d806f97c554b0b494a569;hb=HEAD)

## Compiling

1) Fetch source code:

```terminal
git clone https://github.com/CyberNinjas/libnss-pool

cd libnss-pool
```

2) Compile:

```terminal
gcc -fPIC -Wall -shared -o libnss_pool.so.2 -Wl,-soname,libnss_pool.so.2 libnss_pool.c
```

## Tools

- [getent](https://linux.die.net/man/1/getent)

Example:

```terminal

    gentent passwd $(whoami)

```

- [strace](https://strace.io)

Example:

```terminal

    strace -ttt getent passwd $(whoami)

```

## Resources

- [Name Service Switch (The GNU C Library)](https://www.gnu.org/software/libc/manual/html_node/Name-Service-Switch.html)

- [libnss-ato](https://github.com/donapieppo/libnss-ato)

- [libnss-extrausers](https://packages.debian.org/en/libnss-extrausers)

- [OpenSSH/Cookbook/Host-based Authentication](https://en.wikibooks.org/wiki/OpenSSH/Cookbook/Host-based_Authentication)

