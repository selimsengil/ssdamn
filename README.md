<p align="center"><img src="assets/ssdamn-mark.svg" width="112" alt=""></p>
<h1 align="center">SSDamn</h1>
<p align="center"><b>Big models on a gaming PC: one 16 GB card, the RAM you have, and the rest straight from the SSD.</b></p>

SSDamn runs a mixture-of-experts model that is much larger than your memory. The experts that fit neither the card nor RAM stay on the
SSD, and SSDamn keeps the card, the RAM, the CPU and the drives busy at the same time to fetch them.

It is [Basalt](https://github.com/jesdga95/basalt) by Jesús Gulfo and its contributors, with a new decode path for PCs that run out of
RAM. Everything else is Basalt's work: the engine, the kernels, the server, the console and the pack format.

| Your RAM | Model | Writes, tokens per second | Basalt there |
|---|---|---:|---:|
| 64 GB | [DeepSeek-V4.1-Flash](#deepseek-v41-flash-with-64-gb-of-ram) | 57 | 28 |
| 32 GB | [Mistral 5 Nano](#mistral-5-nano-with-32-or-16-gb), 95B parameters | 104 to 117 (simulated) | 37 to 55 |
| 16 GB | Mistral 5 Nano | 47 to 59 (simulated) | 15 to 20 |

All on one RTX 5070 Ti 16 GB with two fast NVMe drives. The weights and the model's own choice of experts are untouched.

## DeepSeek-V4.1-Flash with 64 GB of RAM

<p align="center"><img src="assets/speed.svg" width="720" alt="Tokens per second. Writing: Basalt 28, SSDamn 57. Reading a 16K prompt: Basalt 1,066, SSDamn about 2,700"></p>

| | Basalt | SSDamn |
|---|---:|---:|
| **Writing**, tokens per second, average of three texts | **27.7** | **56.6** |
| &nbsp;&nbsp;Conversation | 22.7 | 48.0 |
| &nbsp;&nbsp;Essay | 24.7 | 52.0 |
| &nbsp;&nbsp;JSON output | 35.9 | 70.0 |
| **Reading** a prompt of 512 tokens, tokens per second | 92 | 235 |
| &nbsp;&nbsp;2K tokens | 269 | 715 |
| &nbsp;&nbsp;16K tokens | 1,066 | about 2,700 |
| Questions with one right answer, of 20 | 19 | 19 |

Without the direct path, which needs root, writing is 53.2. A text of 302,574 tokens is read in 100 seconds. [Several requests at once](docs/low-ram.md#several-requests-at-once)
share the speed, they do not add to it. Not measured: KLD against the full model and power draw.

Same PC, same pack, same RAM for experts, the same prompts. Writing is the mean of three runs in alternating order, reading comes from fewer runs. How it was measured, every run and the raw files:
[benchmarks](docs/benchmarks/low-ram.md).

## Mistral 5 Nano with 32 or 16 GB

<p align="center"><img src="assets/speed-mistral5.svg" width="720" alt="Mistral 5 Nano, tokens per second, on simulated PCs with 32 and 16 GB of RAM"></p>

| tokens per second | Basalt, 28 GiB free | SSDamn, 28 GiB | SSDamn, 24 GiB | Basalt, 12 GiB | SSDamn, 12 GiB |
|---|---:|---:|---:|---:|---:|
| Conversation | 37.1 | 104.4 | 92.7 | 15.2 | 47.5 |
| Essay | 54.5 | 117.3 | 104.3 | 19.8 | 58.9 |
| Reading a 2K prompt | 137.8 | 1,446 | 1,469 | 97.8 | 1,187 |
| Reading a 16K prompt | 1,013 | 6,953 | 6,459 | 734 | 5,313 |

**The small PCs are simulated:** the same PC with most of its 64 GB locked away, so that 28, 24 or 12 GiB were free at the start. That is about a 32 GB PC with little else
open, one with a browser, and a 16 GB PC. About 5.5 GiB stay free for other programs while it runs. Mean of three runs in alternating order (Basalt at 12 GiB ran once), at a 262,144-token context. A text of
202,513 tokens is read in 25 seconds. No real 32 GB PC has run it yet: [benchmarks](docs/benchmarks/low-ram-mistral5.md).

## How it was measured

**The PC:** RTX 5070 Ti 16 GB (300 W, PCIe 5.0 x16), Ryzen 7 7800X3D, 64 GB DDR5, two PCIe 5.0 NVMe drives striped, Linux.
**The packs:** DeepSeek-V4.1-Flash-1214 with ISTA-DASLab's GSQ-RCO IQ2_XXS experts, 351 GB on disk. Mistral 5 Nano in its own MXFP4 format, a community variant, 59 GB.

> [!NOTE]
> This is about small PCs. If RAM and VRAM hold all the experts, Basalt is already faster than these numbers: its
> [community table](https://basaltllm.com/community/) has single RTX 5090 systems with 188 GB of RAM and more at 89 to 179 tok/s.

## What is new

- **`--low-ram`**: experts from the SSD run on the card as they land, the PCIe bus and the CPU share those in RAM, and the next layer's likely experts
  cross the bus before they are asked for. No setup.
- **Prompts read two and a half times as fast** with DeepSeek, seven to ten times with Mistral: the drives fetch the next layer's likely experts while the card
  computes this one. Part of `--low-ram`.
- **Mistral 5 Nano on little RAM** (`--low-ram`): RAM and the card hold different experts, the missing ones are read while the others are computed, and the card's room for long
  prompts holds experts between them.
- **The direct path** (DeepSeek): the NVMe drives write experts **straight into the memory of a GeForce card**, past RAM. On Linux with io_uring, a Vulkan
  window onto the card and a 100-line kernel module; on Windows 11 with an I/O ring, and nothing to set up.
- **Windows 11**: 37 to 39 tok/s with DeepSeek, where Basalt did 13, and 87 to 99 with Mistral 5 Nano on 28 GiB of free RAM, where Basalt did 21 ([every number](docs/benchmarks/windows.md)).
- **It fits itself to your card and RAM**: DeepSeek starts on a 12 GB card too, at about 30 tok/s ([simulated](docs/low-ram.md#your-card)).
- **A drafter that follows the text**: the speculative drafter swaps its experts for the ones the text needs.

How it works, what it needs and its limits: [low RAM](docs/low-ram.md).

## Quick start

You need an RTX 50 series card (NVIDIA Blackwell; [RTX 40 and 30 series](docs/low-ram.md#rtx-40-and-30-series) build too, untested on real cards), the R580 driver or newer, CUDA 13, CMake 3.30+, Ninja, GCC 13+, and a fast NVMe
drive with room for the pack. The direct path also needs the Vulkan headers when you build, the kernel headers and `setfacl`. The packages by name, for Arch, Debian and Ubuntu:
[install it on Linux](docs/low-ram.md#install-it-on-linux).

```sh
git clone https://github.com/selimsengil/ssdamn
cd ssdamn
cmake --preset release -DBASALT_MODELS="deepseek41;mistral5"
cmake --build --preset release
bin/ssdamn doctor          # checks the driver, cuBLAS, RAM and Python
```

**Mistral 5 Nano:** download [Basalt's pack](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt) (59 GB):

```sh
uv tool run --from huggingface-hub hf download jesdga/Mistral-5-Nano-Basalt Mistral-5-Nano-Preview-MXFP4.basalt --local-dir models
```

**DeepSeek-V4.1-Flash:** the pack measured here is not published, but one command converts
[ISTA-DASLab's GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) into a pack with the same experts:
[convert a pack](docs/low-ram.md#convert-a-pack). There is also a [ready pack](docs/low-ram.md#a-ready-pack) of the same kind and size by someone else (259 GB). Basalt's [ready packs](docs/models/deepseek41.md#pack) load too. A pack with smaller experts is faster
here, because more of them fit in RAM.

```sh
tools/low-ram.sh PACK.basalt --max-context 65536
```

**On Windows 11** you need no compiler: download [version 0.1.0](https://github.com/selimsengil/ssdamn/releases/tag/v0.1.0) and follow [these steps](docs/low-ram.md#install-it-on-windows). Then `bin\ssdamn serve PACK.basalt --low-ram
--max-context 65536`. To build it yourself: [two commands](docs/low-ram.md#build-it-on-windows).

For DeepSeek the script first sets up the direct path (it asks for `sudo`, and falls back to `--low-ram` alone when the PC cannot do it), then serves an OpenAI- and Anthropic-compatible
API and a web console on <http://127.0.0.1:8080>. `DIRECT=0 tools/low-ram.sh ...` skips the root step.

> [!WARNING]
> On Linux the direct path loads a kernel module and gives your user read access to the raw drives the pack is on. Read
> [what that means](docs/low-ram.md#what-the-direct-path-needs-on-linux) first, and do not use it on a shared machine.

All of Basalt's commands, configuration and API are unchanged (`bin/ssdamn` and `bin/basalt` are the same program): [documentation](docs/running.md),
[configuration](docs/configuration/index.md), [API](docs/api.md).

<details>
<summary>The other models: everything Basalt runs, SSDamn runs the same way</summary>

Build with their names in `-DBASALT_MODELS` ([building](docs/building.md)). `--low-ram` is for the two models above only so far.

| Model | Context | Drafter | Images | Pack | Precision |
|---|---|---|---|---|---|
| [Qwen3.8-Flash-Next](docs/models/qwen38-flash-next.md) | 262K, longer with YaRN | MTP | yes | [Hugging Face](https://huggingface.co/jesdga/Qwen3.8-Flash-Next-Basalt) | [precision](docs/precision/qwen38-flash-next.md) |
| [DeepSeek-V4.1-Flash](docs/models/deepseek41.md) | 1M | DSpark | yes | [Hugging Face](https://huggingface.co/jesdga/DeepSeek-V4.1-Flash-1017-Basalt) ([STQ](docs/models/deepseek41.md#community-stq-packs)) | [precision](docs/precision/deepseek41.md) |
| [Qwen3.8-27B](docs/models/qwen38-27b.md) | 262K | DFlash 2 | yes | [Hugging Face](https://huggingface.co/jesdga/Qwen3.8-27B-Basalt) | [precision](docs/precision/qwen38-27b.md) |
| [Qwen4-35B-A3B](docs/models/qwen4-35b-a3b.md) | 1M | DFlash 2, MTP | yes | [Hugging Face](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) ([STQ](docs/models/qwen4-35b-a3b.md#community-stq-packs)) | [precision](docs/precision/qwen4-35b-a3b.md) |
| [Qwen3.6-35B-A3B](docs/models/qwen36-35b-a3b.md) | 262K | MTP | yes | [Hugging Face](https://huggingface.co/jesdga/Qwen3.6-35B-A3B-Basalt) | [precision](docs/precision/qwen36-35b-a3b.md) |
| [Hy4-flash](docs/models/hy4-flash.md) | 1M | DFly2 | yes | [Hugging Face](https://huggingface.co/jesdga/Hy4-flash-Basalt) ([hybrids](docs/models/hy4-flash.md#community-hybrid-packs)) | [precision](docs/precision/hy4-flash.md) |
| [Inkling 2 Mini](docs/models/inkling2.md) | 1M | DSpark | yes | [Hugging Face](https://huggingface.co/jesdga/Inkling-2-Mini-Basalt) | [precision](docs/precision/inkling2.md) |
| [ERNIE-5.5-Flash](docs/models/ernie55.md) | 1M | DSpark | no | [Hugging Face](https://huggingface.co/florian862-art/ERNIE-5.5-Flash-Preview-Basalt) | [precision](docs/precision/ernie55.md) |
| [Gemma 4](docs/models/gemma4.md) | 262K | assistant drafter | 26B A4B and 31B | [Hugging Face](https://huggingface.co/jesdga/Gemma-4-Basalt) | [precision](docs/precision/gemma4.md) |
| [Mistral 5 Nano](docs/models/mistral5.md) | 1M | MTP | yes | [Hugging Face](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt) | [precision](docs/precision/mistral5.md) |
| [Muse Glimmer 1.5](docs/models/museglimmer.md) | 1M | DFlash 2 | yes | [Hugging Face](https://huggingface.co/jesdga/Muse-Glimmer-1.5-Basalt) ([STQ](docs/models/museglimmer.md#stq-packs)) | [precision](docs/precision/museglimmer.md) |
| [GLM-5.3-Flash](docs/models/glm-5-3-flash.md) | the pack's own | next-n, off by default | no | [convert from Unsloth's GGUFs](docs/models/glm-5-3-flash.md#pack) | [precision](docs/models/glm-5-3-flash.md#against-the-bf16-reference) |

</details>

## Status

Early. The speeds come from one PC and one pack of each model, and those of Mistral 5 Nano from simulated small PCs. The direct path is tested on Linux 7.4 with ntfs3 and on
Windows 11 with NTFS, on two striped drives; the Windows speeds come from short runs. The builds for RTX 40 and 30 cards have never run on one.
With DeepSeek, one PCIe 5.0 drive instead of two should give about 47 tok/s, a PCIe 4.0 drive about 35: [estimates](docs/low-ram.md#which-drives), not measurements. 
## Contributing

Runs from other PCs help the most: other cards, one drive, 12, 24 or 32 GB of VRAM, a real 32 GB PC. Bug reports and pull requests are welcome too: [how](CONTRIBUTING.md).
Problems with `--low-ram` or the direct path belong here, not in Basalt's issues.

## Credits

- [Basalt](https://github.com/jesdga95/basalt) (MIT), by Jesús Gulfo and [its contributors](https://github.com/jesdga95/basalt/graphs/contributors). SSDamn starts from
  their commit [`bd6cf5ce6`](https://github.com/jesdga95/basalt/commit/bd6cf5ce6) (0.11.0 and later), the first commit here; its history and authors are in their repository. If SSDamn is useful to you, please
  [support Basalt](https://github.com/sponsors/jesdga95).
- What Basalt builds on: [Strata](https://github.com/Niko1221/Strata), [Infernix](https://github.com/Wallawalla47/Infernix),
  [ggml and llama.cpp](https://github.com/ggml-org/llama.cpp), [NInfer](https://github.com/Neroued/ninfer) and others, in [THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES).
- [DeepSeek](https://huggingface.co/deepseek-ai) and [Mistral](https://huggingface.co/mistralai) for the models, and [ISTA-DASLab](https://huggingface.co/ISTA-DASLab) for the GSQ-RCO quantization.
- The low-RAM work was built with the help of [Claude Code](https://claude.com/claude-code).

SSDamn is an independent project. It is not affiliated with or endorsed by Basalt, DeepSeek, Mistral, ISTA-DASLab or NVIDIA.

## License

MIT, as Basalt: [LICENSE](LICENSE). The kernel module `tools/direct/bardma.c` is GPL-2.0 ([text](tools/direct/COPYING)). The models have licences of their own.
