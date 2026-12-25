# Security

Report a security problem privately: on GitHub, **Security > Report a vulnerability** of this repository. Please do not open a public issue for it. This is one person's spare-time
project, so an answer can take some days. Only the newest release and `main` get fixes.

What to know before you use it:

- **The direct path on Linux** (`--drive-map`, `tools/direct`) loads a kernel module and gives your user read access to the raw drives the pack is on, which is read access to every file
  on them. [What that means](docs/low-ram.md#what-the-direct-path-needs-on-linux). Do not use it on a shared machine. `--low-ram` alone needs neither.
- **The server** listens on 127.0.0.1 by default. Set an API key before you let other machines reach it: [server configuration](docs/configuration/index.md).

A problem that Basalt has too belongs to [Basalt](https://github.com/jesdga95/basalt/security).
