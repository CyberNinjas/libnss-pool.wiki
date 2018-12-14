**Note: this documentation is for maintainers, and is updated frequently; for official documentation please consult the `libnss-pool` [README](https://github.com/cinek810/libnss-pool#libnss-pool).**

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

- [libnss-extrausers](https://packages.debian.org/en/libnss-extrausers)

- [OpenSSH/Cookbook/Host-based Authentication](https://en.wikibooks.org/wiki/OpenSSH/Cookbook/Host-based_Authentication)

