# Contributing to SSDamn

SSDamn is Basalt plus a decode path for PCs that cannot hold a mixture-of-experts model in memory. It stays small on purpose, so
new Basalt versions can be merged.

## Where does it belong?

- **Basalt itself** (another model, the server, the console, multi-GPU, a build problem without `--low-ram`): check that it also happens in
  [Basalt](https://github.com/jesdga95/basalt), then report it there, under its own [rules](https://github.com/jesdga95/basalt/blob/main/CONTRIBUTING.md).
  Do not report `--low-ram` or `--drive-map` problems to Basalt.
- **`--low-ram`, `--drive-map`, `tools/direct`**: here.

## A good report

The command, the start lines of the log (`expert homes ...`, `fetch scratch ...`, any `warning:`), the lines beginning with
`TIER final` from the end, the card, CPU, RAM, drives, driver, file system and the Linux kernel or Windows version. A run with `--diag-check-experts` says whether the experts in memory
still match the file.

## Speed numbers

Runs from other PCs are the most useful contribution: only one has been measured. RTX 40 and 30 cards and single drives have only been estimated or never run. Use `basalt-bench`, as in
[the benchmarks](docs/benchmarks/low-ram.md) (on Windows [these](docs/benchmarks/windows.md)), at least two runs with and two without the change, in alternating order, and attach
the JSON. State the power limit and the pack.

## Code

- The low-RAM code is in `src/core/expert_tier_low_ram.cpp`, `src/core/card_reads*.cpp`, `src/core/card_window.cpp` and `tools/direct`. Everything outside runs as Basalt does while `--low-ram`
  is off; keep it so.
- No change to the weights or to which experts the router picks.
- A change to how experts reach the card comes with a case in `tests/core/expert_tier_refill_test.cpp`: the bytes must be the pack's.
- A speed change comes with numbers; one that does not win is left out.
- Flags are declared in `data/flags.toml`; run `python3 tools/flags/gen.py` after an edit.
- Code taken from elsewhere keeps its authors and licence ([THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES)).
