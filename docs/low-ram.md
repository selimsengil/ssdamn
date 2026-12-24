# Low RAM

`--low-ram` is for a PC that cannot hold a mixture-of-experts model in RAM and VRAM together, so every few tokens need experts
from the SSD. It works with DeepSeek-V4.1-Flash packs on one card. `--drive-map` adds a second step on Linux: those experts go
from the NVMe drives straight into the card's memory.

| | needs | what changes |
|---|---|---|
| `--low-ram` | nothing more than Basalt | the card, the bus, the CPU and the drives work on a layer at the same time |
| `--low-ram --drive-map FILE` | Linux, NVMe, root once per restart | the drives write into the card; the RAM path carries only what RAM holds |

Speeds: [benchmarks](benchmarks/low-ram.md).

## Start

```sh
bin/pumice serve PACK.basalt --low-ram --resident-budget-gib 50
```

`--resident-budget-gib` is the RAM the experts may take. More is faster. Leave about 10 GiB of the machine's RAM for the system
and the engine's own buffers: 50 on a PC with 64 GB. Without the flag the engine picks a safe, smaller size.

With the direct path:

```sh
sudo tools/direct/setup.sh PACK.basalt pack.map
bin/pumice serve PACK.basalt --low-ram --resident-budget-gib 50 --drive-map pack.map
```

The start line says which path is in use: `file experts go from the drives to the card: 196 MiB`. When something is missing,
it says `warning: file experts go through RAM:` with the reason, and the engine runs on.

`tools/low-ram.sh PACK.basalt` does both steps and can be run again after a restart.

## What the direct path needs

- Linux with io_uring reads into a dma-buf, and the headers of the running kernel. Tested on 7.4 only.
- The whole card memory mapped (Resizable BAR on; `nvidia-smi -q | grep -A1 BAR1` shows as much as the card has).
- The pack on ext4, xfs or ntfs3, on NVMe drives: a partition, LVM linear or striped volumes, or a dm-striped pair. **Not** btrfs,
  md RAID or an encrypted volume; the tool says so and stops. Tested on ntfs3 over two striped drives; the map of a plain ext4
  and xfs partition is checked by comparing it with the file.
- The Vulkan loader (`libvulkan.so.1`) and, to build, the Vulkan headers.
- Secure Boot refuses the module unless you sign it.

`setup.sh` builds and loads a small kernel module (`tools/direct/bardma.c`), writes the map, compares 300 random pieces of it with
the file, and gives your user read access to the pack's drives.

> **Read access to a raw drive is read access to every file on it, whatever its permissions.** On a PC you do not share this
> changes little. On a shared machine, do not use the direct path. The access ends with a restart, or with
> `sudo tools/direct/setup.sh off pack.map`.

The engine only ever opens the drives for reading. At every start it compares samples of the map with the pack and
refuses a map that no longer fits. Make the map again after moving, copying or defragmenting the pack, and do not change the
pack while the engine runs.

If the drives or the card sleep between reads, PCIe power saving costs a little: `echo performance | sudo tee
/sys/module/pcie_aspm/parameters/policy` gained about 1% here.

## How it works

A decode window of DeepSeek-V4.1-Flash asks for 6 of 384 experts per token in each of 40 layers. On a 16 GB card with 64 GB of RAM the
card holds 20 per layer, RAM about 155, and the drives the rest. Basalt lets the CPU compute what the card does not hold, and
reads the drives through RAM. `--low-ram` changes this:

- **Late experts run on the card.** An expert the drives still bring gets a place on the card, and its pieces go there as they
  land. The CPU works on experts RAM holds in the meantime.
- **The bus helps.** Experts in RAM are split between the CPU and the bus by measured speed.
- **A forecast goes ahead.** The next layer's router, run on this layer's input, names its likely experts. The best of them
  cross the bus before they are asked for. A wrong guess costs a copy, never a wrong result: the real router decides.
- **Straight to the card.** With a map, a window's file experts skip RAM on the way in. Their RAM copies are filled from the card
  afterwards, in the bus direction that is otherwise idle.
- **The drafter follows the text** (with a map). The drafter keeps 32 of 128 experts per stage. They are replaced one at a time by those the
  text asks for. The main model verifies every draft, so this moves speed only.
- **More RAM for experts.** A prompt's read ring takes two layers instead of five.

## Does it change the answers?

The weights and the routing are untouched, and no expert is skipped or preferred for being close. `--diag-check-experts` compares every expert
that RAM and the card hold with the file when the engine stops.

Which processor computes an expert does change, and the CPU's and the card's kernels round differently. Basalt has
the same effect whenever placement changes, and [measured it](precision/deepseek41.md#experts-and-placement): mean KLD against BF16
0.2797 and 0.2803. Here placement follows timing, so two runs of a greedy prompt can part ways after some tokens. No KLD run
was made for `--low-ram` itself.

## Limits

- DeepSeek-V4.1-Flash, one card, and no other model: they refuse the flag.
- Measured with one pack and one PC ([benchmarks](benchmarks/low-ram.md)). Packs whose experts have mixed sizes (STQ) should work and are untested.
- `--low-ram` without a map also builds on Windows; this version was not measured there.
- When RAM holds every expert, leave it off: it was made for the other case.
