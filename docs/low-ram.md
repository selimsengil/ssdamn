# Low RAM

`--low-ram` is for a PC that cannot hold a mixture-of-experts model in RAM and VRAM together, so every few tokens need experts
from the SSD. It works with DeepSeek-V4.1-Flash packs on one card, and with [Mistral 5 Nano](#mistral-5-nano).
For DeepSeek there is a second step, the direct path: those experts go from the NVMe drives straight into the card's memory. Linux needs
a map of the drives for it (`--drive-map`), Windows 11 nothing.

| | needs | what changes |
|---|---|---|
| `--low-ram` | nothing more than Basalt | the card, the bus, the CPU and the drives work on a layer at the same time |
| the direct path, Linux: `--low-ram --drive-map FILE` | NVMe, root once per restart | the drives write into the card; the RAM path carries only what RAM holds |
| the direct path, Windows 11: a part of `--low-ram` | NVMe | the same |

Speeds: [DeepSeek](benchmarks/low-ram.md), [Mistral 5 Nano](benchmarks/low-ram-mistral5.md). The sections below are about DeepSeek unless they name Mistral.

## Start

```sh
bin/ssdamn serve PACK.basalt --low-ram --resident-budget-gib 50
```

`--resident-budget-gib` is the RAM the experts may take. More is faster. Leave about 10 GiB of the machine's RAM for the system
and the engine's own buffers: 50 on a PC with 64 GB. Without the flag the engine picks a safe, smaller size.

With the direct path:

```sh
sudo tools/direct/setup.sh PACK.basalt pack.map
bin/ssdamn serve PACK.basalt --low-ram --resident-budget-gib 50 --drive-map pack.map
```

The start line says which path is in use: `file experts go from the drives to the card: 196 MiB`. When something is missing,
it says `warning: file experts go through RAM:` with the reason, and the engine runs on.

`tools/low-ram.sh PACK.basalt` does both steps and can be run again after a restart.

### Install it on Linux

For an RTX 50 series card with the R580 driver or newer. Basalt warns about the 615 drivers before 615.71.09: replies loop endlessly with them.

| | Packages |
|---|---|
| Arch, CachyOS | `sudo pacman -S --needed base-devel git cmake ninja cuda uv vulkan-headers vulkan-icd-loader acl`, and the headers of your kernel (`linux-headers`, `linux-cachyos-headers`, ...) |
| Debian 13 | `sudo apt install g++ make git cmake ninja-build libvulkan-dev acl linux-headers-$(uname -r)`, and [CUDA 13](https://developer.nvidia.com/cuda-downloads) |
| Ubuntu 24.04 | the same as Debian, but its CMake is too old for the presets: install [uv](https://docs.astral.sh/uv/getting-started/installation/), then `uv tool install cmake` |

It was built on CachyOS and on Debian 13; the Ubuntu row was not tried. `libvulkan-dev`, `acl` and the kernel headers are for the direct path only. When `nvcc` is not found,
add CUDA to the path: `export PATH=/usr/local/cuda/bin:$PATH` (`/opt/cuda/bin` on Arch). Then:

```sh
git clone https://github.com/selimsengil/ssdamn
cd ssdamn
cmake --preset release -DBASALT_MODELS="deepseek41;mistral5"
cmake --build --preset release
bin/ssdamn doctor
```

The configure stops with one line when something is missing. A compile takes up to about 1 GB of RAM and one runs per CPU thread: with little RAM add `-j 4` to the build. What
else can go wrong is in [building](building.md) and [platforms](platforms.md).

## Several requests at once

One request runs at a time by default and the others wait. `--max-running 3` runs up to three together. It does not make the PC faster:
other conversations need other experts, so there is more to fetch. It takes the waiting away. A lone chat keeps its speed.

| Started with | One chat | Chats together, total | Each of them | Three answers of 250 tokens, sent at once |
|---|---:|---:|---:|---|
| the default | 55.1 | - | - | 15.2 s; the last one starts after 11.0 s |
| `--max-running 2` | 56.1 | 47.3 (two) | 23.7 | 14.8 s; the last one starts after 8.8 s |
| `--max-running 3` | 54.5 | 43.4 (three) | 14.5 | 16.0 s; all start within 0.3 s |

Tokens per second, a short test of one run each on the [measured PC](benchmarks/low-ram.md); differences of a few tok/s are noise. The middle row
is from just before the engine set the extra card memory aside.

Use the default for one person's chat, and 2 or 3 for agents that should not wait for each other. Each further request sets 192 MiB of the
card aside. Agents that take turns also want `--conversation-cache-mib 1024`: it keeps their conversations in RAM (about 1 MiB per
1,000 tokens), where a dropped one is read again from the start.

Both can live in one [config file](configuration/models.md), as two names of the same pack. The request's `model` picks one, and changing over
reloads the engine:

```json
{
  "version": 2,
  "engine": { "low-ram": true, "resident-budget-gib": 50, "drive-map": "pack.map" },
  "models": [
    { "alias": "deepseek", "model": "PACK.basalt" },
    { "alias": "deepseek-agents", "model": "PACK.basalt", "max-running": 3, "conversation-cache-mib": 1024 }
  ]
}
```

## Your card

Nothing to set. At the start the engine reads how much of the card and of RAM is free, and places as many experts as fit: a bigger card gets more of them, a smaller one fewer, and a desktop
or another program on the card counts as used. On a card too small for DeepSeek's drafter it leaves the drafter out and reads prompts in smaller chunks. Before, and in Basalt, DeepSeek did not start there.

**Linux**, one short run each. The desktop took 0.4 GB of the 15.9.

| Free on the card | DeepSeek, conversation | 16K prompt | Experts on the card, per layer | Drafter |
|---|---:|---:|---:|---|
| 15.1 GB, a 16 GB card with the desktop on it, context 524,288 | 48 tok/s | 2,665 | 17 | yes |
| the same without `--drive-map` and without a budget, context 131,072 | 45 | 2,640 | 18 | yes |
| 11.4 GB, about a 12 GB card (simulated) | 39 | 2,038 | 13 | no |

**Windows**, one short run each, with version 0.1.0. Since then prompts are read in larger chunks where the card has less room; that was not measured on Windows.

| Free on the card | DeepSeek, conversation | 16K prompt | Experts on the card, per layer | Drafter |
|---|---:|---:|---:|---|
| 14.6 GB, a 16 GB card with the desktop on it | 36 tok/s | 1,600 | 17 | yes |
| 13.1 GB | 35 | 950 | 12 | yes |
| 11.4 GB, about a 12 GB card | 30 | not run | 15 | no |
| 10.3 GB, a 12 GB card with a busy desktop | 29 | 990 | 11 | no |
| 9.3 GB | 26 | 380 | 6 | no |

Mistral 5 Nano with 11.4 GB free on the card and 28 GiB of RAM free writes 86 tok/s on Linux and 79 on Windows. An 8 GB card is too small for both models.

**The smaller cards are simulated:** the 16 GB card with part of its memory held by another program (the first Windows row's 16K prompt ran without the desktop). No 12 GB card has run it, and no 24 or 32 GB card either: by the same rule a
24 GB card would hold about 40 experts per layer. `ram-experts` and `expert homes` in the log show what was chosen. `--resident-budget-gib` and `--expert-cache` set a limit by hand.

## Mistral 5 Nano

For a PC with 32 GB of RAM, or even 16. The model's experts take 46 GiB: a PC with 64 GB holds them all and does not need `--low-ram`.

```sh
bin/ssdamn serve Mistral-5-Nano-Preview-MXFP4.basalt --low-ram --max-context 262144
```

No budget is needed. The engine sizes itself by the RAM that is free when it starts and leaves about 5.5 GiB of it to other programs. Close what you do not need
before the start, not after: more free RAM is more speed.

| tokens per second | Basalt, 28 GiB free | SSDamn, 28 GiB | SSDamn, 24 GiB | Basalt, 12 GiB | SSDamn, 12 GiB |
|---|---:|---:|---:|---:|---:|
| Conversation | 37.1 | 104.4 | 92.7 | 15.2 | 47.5 |
| Essay | 54.5 | 117.3 | 104.3 | 19.8 | 58.9 |
| Reading a 2K prompt | 137.8 | 1,446 | 1,469 | 97.8 | 1,187 |
| Reading a 16K prompt | 1,013 | 6,953 | 6,459 | 734 | 5,313 |

**These PCs are simulated** on one with 64 GB, by locking RAM away: 28 GiB free is a 32 GB PC with little else open, 24 GiB one with a browser, 12 GiB a 16 GB
PC with little else open. The drives are two striped PCIe 5.0 SSDs; one drive, or a slower one, gives less. How it was measured, every run and the checks:
[benchmarks](benchmarks/low-ram-mistral5.md).

What it does there:

- **The file's experts are read beside RAM's.** The CPU computes what the card does not hold. It reads the experts only the file has itself, around the file cache, while it
  computes the others, and each one as it lands. An expert that was read stays in RAM where it lies, without another copy.
- **RAM and the card hold different experts.** An expert the card has gives up its RAM place first. When the card lets one go, it returns to RAM.
- **The card's memory does not idle.** The room a long prompt needs holds experts between prompts. A prompt takes it, and the experts come back after it.
- **Prompts read what they route to.** A layer's experts are read once its routing names them. Until then the drives go on with the next layer's likeliest.
- **A draft never waits for the file.** The drafter leaves out the experts only the file holds. The model verifies every draft, so this moves speed only.

One card. The direct path is for DeepSeek only. Another way to run this model from an SSD, on llama.cpp:
[fast-local-nemochunk](https://github.com/mtanski/fast-local-nemochunk).

## Convert a pack

[ISTA-DASLab's GSQ-RCO IQ2_XXS](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) has the experts of the
[measured](benchmarks/low-ram.md#the-pack) pack. Download its five `IQ2_XXS` shards, the Engram file and the BF16 projector, and
[Unsloth's Q8_0 drafter](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) (the MXFP4 drafter beside the shards is
refused), about 258 GB together. Then, in one folder:

```sh
N=DeepSeek-V4.1-Flash-1214; S=$N-GSQ-RCO-IQ2_XXS
python3 PATH_TO_SSDAMN/tools/convert/convert.py \
    --gguf $S-00001-of-00005.gguf --gguf $S-00002-of-00005.gguf --gguf $S-00003-of-00005.gguf \
    --gguf $S-00004-of-00005.gguf --gguf $S-00005-of-00005.gguf --gguf $N-Engram-IQ4_NL.gguf \
    --dspark dspark-$N-Q8_0.gguf --mmproj mmproj-$N-BF16.gguf --out $S.basalt
```

The pack is about 259 GB, written beside the downloads; those can go afterwards. It needs the Python packages of `pyproject.toml`
(`uv sync`). The command was checked with `--dry-run`, which lays the whole pack out; a pack made this way has not been run here.
It differs from the measured one in the Engram table: IQ4_NL instead of MXFP8.

### A ready pack

[dbirks/DeepSeek-V4.1-Flash-1214-GSQ-RCO-IQ2_XXS-Basalt](https://huggingface.co/dbirks/DeepSeek-V4.1-Flash-1214-GSQ-RCO-IQ2_XXS-Basalt) (259 GB) is made in the same way from
AtomicChat's GSQ-RCO IQ2_XXS GGUF: the same formats and sizes, other weights than ISTA-DASLab's. Its author ran it with Basalt. **It has not been run here**, so expect
about the same speed and judge the answers yourself.

```sh
uv tool run --from huggingface-hub hf download dbirks/DeepSeek-V4.1-Flash-1214-GSQ-RCO-IQ2_XXS-Basalt DeepSeek-V4.1-Flash-1214-GSQ-RCO-IQ2_XXS.basalt --local-dir models
```

## Windows

```bat
bin\ssdamn serve PACK.basalt --low-ram
```

Nothing to set up. On Windows 11 the direct path is a part of `--low-ram` for DeepSeek: no map, no driver, no administrator. `--drive-map none` turns it off.
No RAM budget is needed: the engine takes what is free but about 9 GB, up to the limit below.

What is different there:

- **The budget.** Windows lets a card hold about 41 of 64 GB of RAM. Experts above that stay out of the card's reach, so a larger budget does not help.
- **The direct path** reads the pack file itself, through an I/O ring that holds a window of the card's memory (resizable BAR has to be on). The window's
  pages are locked once: locking them for each read costs a core about 0.25 ms per MiB and caps `ReadFile` at 4 GB/s. The card then copies each piece from the
  window to its place, because Windows puts memory that is both mapped and shared with CUDA into RAM. If Windows moves the window, the engine
  notices, reads the piece again and goes on through RAM.
- **No cached reads.** NTFS completes a file's unbuffered reads one at a time while anything maps the file or reads it through the cache. With `--low-ram`
  nothing in the engine does.
- **Clang for the CPU's experts.** From MSVC the MXFP4 experts run at 23 GB/s instead of 60 on a Ryzen 7 7800X3D, so `clang-cl` compiles the kernel files.

The speeds, every run and what held Windows back: [Windows benchmarks](benchmarks/windows.md).

### Install it on Windows

No compiler needed. For an RTX 50 series card on Windows 11:

1. Install a current [NVIDIA driver](https://www.nvidia.com/drivers) (R580 or newer) and [uv](https://docs.astral.sh/uv/getting-started/installation/).
2. Download `ssdamn-v0.1.0-windows-x64.zip` from [version 0.1.0](https://github.com/selimsengil/ssdamn/releases/tag/v0.1.0) and extract it. It is the newest archive for Windows; what is newer has to be built.
3. The engine needs NVIDIA's cuBLAS 13. With the CUDA 13 toolkit installed you have it. Otherwise download
   [libcublas](https://developer.download.nvidia.com/compute/cuda/redist/libcublas/windows-x86_64/libcublas-windows-x86_64-13.11.0.59-archive.zip) and copy `cublas64_13.dll` and
   `cublasLt64_13.dll` from its `bin\x64` folder into SSDamn's `bin` folder.
4. In the extracted folder, let uv make the server's Python environment, and check everything:

```bat
uv sync
bin\ssdamn doctor
```

Then start it with a [pack](../README.md#quick-start), as above. The archive holds the two models `--low-ram` is for, DeepSeek-V4.1-Flash and Mistral 5 Nano; for the others, build it.
`--version` prints the version of the Basalt inside.

### Build it on Windows

Install, in this order:

1. [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/) or its Build Tools, 17.14 or newer, with "Desktop development with C++" (it brings CMake and Ninja).
2. [CUDA 13](https://developer.nvidia.com/cuda-downloads).
3. [LLVM](https://github.com/llvm/llvm-project/releases), for `clang-cl`. Without it the build says so and uses MSVC. In another place than `Program Files\LLVM` or `PATH`:
   `-DBASALT_CLANG_CL=...`.
4. The [Vulkan SDK](https://vulkan.lunarg.com/sdk/home#windows). Without it the build leaves the direct path out. Only the headers are needed: `-DBASALT_VULKAN_INCLUDE=...` names
   a folder with them.

Then, in the "x64 Native Tools Command Prompt for VS 2022":

```bat
cmake --preset ninja -DBASALT_MODELS="deepseek41;mistral5"
cmake --build --preset ninja
```

The configure prints `CPU kernels:` with the path of `clang-cl` when it found it. From any other shell the `release` preset does the same through Visual Studio, slower:
[platforms](platforms.md#building-on-windows).

## What the direct path needs on Linux

- Linux with io_uring reads into a dma-buf, and the headers of the running kernel. Tested on 7.4 only.
- The whole card memory mapped (Resizable BAR on; `nvidia-smi -q | grep -A1 BAR1` shows as much as the card has).
- The pack on ext4, xfs or ntfs3, on NVMe drives: a partition, LVM linear or striped volumes, or a dm-striped pair. **Not** btrfs,
  md RAID or an encrypted volume; the tool says so and stops. The engine was run on ntfs3 over two striped
  drives; on ext4 and xfs partitions only the map was tested.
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

## Which drives

Only a pair of PCIe 5.0 drives in a stripe was measured. The other rows are **estimates**: the engine ran on that pair with every read slowed to
what one such drive would do. The same method put the pair itself at 55 where it really does 56. Real drives differ, above all in small random
reads.

| Drives | tok/s |
|---|---:|
| two PCIe 5.0 drives, striped | 56 (measured) |
| one PCIe 5.0 drive | about 47 |
| one PCIe 4.0 drive, 7 GB/s | about 35 |
| one PCIe 3.0 drive, 3.5 GB/s | about 22 |

With one drive the direct path gained nothing in this estimate. Start with `--low-ram` alone (`DIRECT=0 tools/low-ram.sh PACK.basalt`), which needs no root.

## RTX 40 and 30 series

DeepSeek-V4.1-Flash can be built for these cards as the main card. **This is untested on real hardware: it was written and checked on an RTX 50 card,
and no RTX 40 or 30 card has run it.** Its speed is unknown.

```sh
cmake --preset release -DBASALT_MODELS=deepseek41 -DCMAKE_CUDA_ARCHITECTURES=89    # RTX 40 series
cmake --preset release -DBASALT_MODELS=deepseek41 -DCMAKE_CUDA_ARCHITECTURES=86    # RTX 30 series
cmake --build --preset release
```

What was checked, with these builds' portable code (PTX) translated for an RTX 5070 Ti:

- The 20 short questions of the [benchmarks](benchmarks/low-ram.md#checks): 19 right with each build, the same score and the same miss as the RTX 50 build.
- A 24,545-token text with three hidden codes, in the RTX 30 build, and one of 29,000 tokens in the RTX 40 build: all codes right.
- The parity tests of DeepSeek's kernels (`ds41_ops`, `ds41_dspark`, `ds41_prefill_ffn`, `bf16_gemv`, `router_geometry`) pass.

What to expect:

- These cards lack the small number formats of the RTX 50 series, so those steps run in ordinary arithmetic and take longer. Their bus is PCIe 4.0, half
  as fast, and `--low-ram` leans on the bus. Expect less than the numbers above.
- **Packs with an MXFP8 trunk or MXFP8 experts are refused** at the start, with a message. That includes the 1214 STQ packs. Packs with GGUF-type weights load, and an
  MXFP8 Engram table is fine.
- One card only, and no other model. The tests are written for the RTX 50 build.
- The direct path also needs the whole card memory mapped (above). Some RTX 30 cards need a newer VBIOS for that.

If you have such a card, a report is very welcome, working or not: [contributing](../CONTRIBUTING.md).

For other models on an RTX 40 card, or with enough RAM for every expert, look at [Basalt-RTX40](https://github.com/FahadAlAlawi/Basalt-RTX40), another project that ports Basalt to
those cards.

## How it works

A decode window of DeepSeek-V4.1-Flash asks for 6 of 384 experts per token in each of 40 layers. On a 16 GB card with 64 GB of RAM the
card holds about 20 per layer, RAM about 155, and the drives the rest. Basalt lets the CPU compute what the card does not hold, and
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
- **Prompts read faster.** A layer of a prompt needs most of its experts, and Basalt fetches those the file holds group by group while
  the rest waits. Here the drives never stop: they read the layer's experts first, then those the next layer will probably want, named by the same
  forecast. They cross the bus while the card computes attention, and wrong guesses are dropped.
- **More RAM for experts.** A prompt's read ring takes two layers instead of five.

## Does it change the answers?

The weights and the routing are untouched, and no expert is skipped or preferred for being close. `--diag-check-experts` compares every expert
that RAM and the card hold with the file when the engine stops.

Which processor computes an expert does change, and the CPU's and the card's kernels round differently. Basalt has
the same effect whenever placement changes, and [measured it](precision/deepseek41.md#experts-and-placement): mean KLD against BF16
0.2797 and 0.2803. Here placement follows timing, so two runs of a greedy prompt can part ways after some tokens. No KLD run
was made for `--low-ram` itself.

## Limits

- DeepSeek-V4.1-Flash and Mistral 5 Nano, one card: other models refuse the flag.
- Measured with one pack of each model and one PC ([benchmarks](benchmarks/low-ram.md)). Packs whose experts have mixed sizes (STQ) should work and are untested.
- The direct path was run on one Linux PC and kernel. When it cannot start, the engine says so and goes through RAM.
- Windows was measured on the same PC, in short runs ([benchmarks](benchmarks/windows.md)). Windows 10 has no I/O rings: file experts go through RAM there. Untested.
- When RAM holds every expert, leave it off: it was made for the other case.
