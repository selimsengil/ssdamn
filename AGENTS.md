# AGENTS.md

SSDamn is [Basalt](https://github.com/jesdga95/basalt), a local inference engine for NVIDIA Blackwell, plus a decode path for PCs whose RAM cannot hold the
experts of a mixture-of-experts model: [docs/low-ram.md](docs/low-ram.md). The C++/CUDA engine is in `src/` and `include/`, each model's code
under `src/models/<model>`, the Python server in `serve/`. Names in the code, the packs and the commands stay Basalt's.

- [CONTRIBUTING.md](CONTRIBUTING.md) applies to agents in full.
- Keep the difference to Basalt small: it is merged from upstream.
- Check the code, docs and existing results before stating a fact, and report odd numbers with their suspected cause.
- Do not push or publish anywhere, and do not open issues or pull requests on Basalt, without the user's approval.
