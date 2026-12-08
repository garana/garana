# Gonzalo Arana

Backend and systems engineer in Buenos Aires, Argentina. 25 years
building and running services: Node.js and TypeScript on AWS, C/C++ on
Linux.

## Open source

- [Squid][squid]: made the epoll event loop production ready and fixed
  FD limits (patches merged upstream, 2003-2006):
  - [Bug #796, epoll fixes for 100% CPU usage][bug796]
  - [Bug #1041, comm_epoll assert][bug1041]
  - [Bug #1475, no FD_SETSIZE limit with kqueue/epoll][bug1475] (based
    on my patch)
- [mod_reslog][mod_reslog]: Apache httpd module that finds the top
  resource users.
- [o1.rate-limiter][rate-limiter]: rate limiter on Redis and Lua, Redis
  Cluster compatible.

## Built with AI coding agents

- [agent-comm][agent-comm]: a file-based message bus that lets AI coding
  agents talk to each other.
- [codicis][codicis]: a C++ central limit order book (work in progress).
- [satlib][satlib]: a C++20 library for sparse SAT-style equation
  systems.
- [locus][locus]: a C/C++ LLM inference server (work in progress).

[LinkedIn](https://www.linkedin.com/in/garana)

[squid]: https://github.com/squid-cache/squid
[bug796]: https://github.com/squid-cache/squid/commit/751406feb7e2ee4ce159cd100e4df0a9c24f3deb
[bug1041]: https://github.com/squid-cache/squid/commit/a1727eb71dfe88233813bc287f46de9467cbbb5c
[bug1475]: https://github.com/squid-cache/squid/commit/b926988239757c35c09103ca5796e1967daebbbb
[mod_reslog]: https://github.com/garana/mod_reslog
[rate-limiter]: https://github.com/garana/o1.rate-limiter
[agent-comm]: https://github.com/garana/agent-comm
[codicis]: https://github.com/garana/codicis
[satlib]: https://github.com/garana/satlib
[locus]: https://github.com/garana/locus
