<p align="center"><img src="assets/ssdamn-mark.svg" width="112" alt=""></p>
<h1 align="center">SSDamn</h1>
<p align="center"><b>DeepSeek-V4.1-Flash on a gaming PC: one 16 GB card, 64 GB of RAM, and the rest straight from the SSD.</b></p>

SSDamn runs a mixture-of-experts model that is much larger than your memory. The experts that fit neither the card nor RAM stay on the
SSD, and SSDamn keeps the card, the RAM, the CPU and the drives busy at the same time to fetch them.

It is [Basalt](https://github.com/jesdga95/basalt) by Jesús Gulfo and its contributors, with a new decode path for PCs that run out of
RAM. Everything else is Basalt's work: the engine, the kernels, the server, the console and the pack format.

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

**The PC:** RTX 5070 Ti 16 GB (300 W, PCIe 5.0 x16), Ryzen 7 7800X3D, 64 GB DDR5, two PCIe 5.0 NVMe drives striped, Linux.
**The pack:** DeepSeek-V4.1-Flash-1214, ISTA-DASLab's GSQ-RCO IQ2_XXS experts, 351 GB on disk.

> [!NOTE]
> This is about small PCs. If RAM and VRAM hold all the experts, Basalt is already faster than these numbers: its
> [community table](https://basaltllm.com/community/) has single RTX 5090 systems with 188 GB of RAM and more at 89 to 179 tok/s.

## What is new

- **`--low-ram`**: experts from the SSD run on the card as they land, the PCIe bus and the CPU share those in RAM, and the next layer's likely experts
  cross the bus before they are asked for. No setup.
- **Prompts read two and a half times as fast**: the drives and the bus fetch the next layer's likely experts while the card computes this one. Part of
  `--low-ram`.
- **`--drive-map`** (Linux): the NVMe drives write experts **straight into the memory of a GeForce card**, past RAM, with io_uring, a Vulkan
  window onto the card and a 100-line kernel module.
- **A drafter that follows the text**: the speculative drafter swaps its experts for the ones the text needs.

The weights and the model's own choice of experts are untouched. How it works, what it needs and its limits: [low RAM](docs/low-ram.md).

## Quick start

You need an RTX 50 series card (NVIDIA Blackwell; [RTX 40 and 30 series](docs/low-ram.md#rtx-40-and-30-series) build too, untested on real cards), the R580 driver or newer, CUDA 13, CMake 3.30+, Ninja, GCC 13+, and a fast NVMe
drive with room for the pack. The direct path also needs the Vulkan headers when you build, the kernel headers and `setfacl`.

```sh
git clone @@REPO@@
cd ssdamn
cmake --preset release -DBASALT_MODELS=deepseek41
cmake --build --preset release
```

Get a DeepSeek-V4.1-Flash pack. The one measured here is not published, but one command converts
[ISTA-DASLab's GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) into a pack with the same experts:
[convert a pack](docs/low-ram.md#convert-a-pack). Basalt's [ready packs](docs/models/deepseek41.md#pack) load too. A pack with smaller experts is faster
here, because more of them fit in RAM.

```sh
tools/low-ram.sh PACK.basalt --max-context 65536
```

This sets up the direct path (it asks for `sudo`, and falls back to `--low-ram` alone when the PC cannot do it), then serves an OpenAI- and Anthropic-compatible
API and a web console on <http://127.0.0.1:8080>. `DIRECT=0 tools/low-ram.sh ...` skips the root step.

> [!WARNING]
> The direct path loads a kernel module and gives your user read access to the raw drives the pack is on. Read
> [what that means](docs/low-ram.md#what-the-direct-path-needs) first, and do not use it on a shared machine.

All of Basalt's commands, configuration and API are unchanged (`bin/ssdamn` and `bin/basalt` are the same program): [documentation](docs/running.md),
[configuration](docs/configuration/index.md), [API](docs/api.md).

<details>
<summary>The other models: everything Basalt runs, SSDamn runs the same way</summary>

Build with their names in `-DBASALT_MODELS` ([building](docs/building.md)). `--low-ram` is for DeepSeek-V4.1-Flash only so far.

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

Early. The speeds come from one PC and one pack. The direct path is tested on Linux 7.4 with ntfs3 on two striped drives. `--low-ram` is written for
Windows too but was not measured there in this version. The builds for RTX 40 and 30 cards have never run on one.
One PCIe 5.0 drive instead of two should give about 47 tok/s, a PCIe 4.0 drive about 35: [estimates](docs/low-ram.md#which-drives), not measurements. Runs from other PCs are very welcome: [contributing](CONTRIBUTING.md).

Problems with `--low-ram` or the direct path belong here, not in Basalt's issues.

## Credits

- [Basalt](https://github.com/jesdga95/basalt) (MIT), by Jesús Gulfo and [its contributors](https://github.com/jesdga95/basalt/graphs/contributors). The git history here is theirs up to
  commit [`bd6cf5ce6`](https://github.com/jesdga95/basalt/commit/bd6cf5ce6) (0.11.0 and later). If SSDamn is useful to you, please
  [support Basalt](https://github.com/sponsors/jesdga95).
- What Basalt builds on: [Strata](https://github.com/Niko1221/Strata), [Infernix](https://github.com/Wallawalla47/Infernix),
  [ggml and llama.cpp](https://github.com/ggml-org/llama.cpp), [NInfer](https://github.com/Neroued/ninfer) and others, in [THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES).
- [DeepSeek](https://huggingface.co/deepseek-ai) for the model and [ISTA-DASLab](https://huggingface.co/ISTA-DASLab) for the GSQ-RCO quantization.
- The low-RAM work was designed, written and measured with [Claude Code](https://claude.com/claude-code).

SSDamn is an independent project. It is not affiliated with or endorsed by Basalt, DeepSeek, ISTA-DASLab or NVIDIA.

## License

MIT, as Basalt: [LICENSE](LICENSE). The kernel module `tools/direct/bardma.c` is GPL-2.0.
