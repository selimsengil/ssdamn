# Low-RAM benchmarks: Mistral 5 Nano

What [`--low-ram`](../low-ram.md#mistral-5-nano) brings Mistral 5 Nano on a PC whose memory cannot hold its experts (46 GiB).

| tokens per second | Basalt, 28 GiB free | SSDamn, 28 GiB | SSDamn, 24 GiB | Basalt, 12 GiB | SSDamn, 12 GiB |
|---|---:|---:|---:|---:|---:|
| Conversation | 37.1 | 104.4 | 92.7 | 15.2 | 47.5 |
| Essay | 54.5 | 117.3 | 104.3 | 19.8 | 58.9 |
| Reading a 2K prompt | 137.8 | 1,446 | 1,469 | 97.8 | 1,187 |
| Reading a 16K prompt | 1,013 | 6,953 | 6,459 | 734 | 5,313 |

Mean of 3 runs each, in alternating order; Basalt at 12 GiB ran once. "Basalt" is the unmodified commit `bd6cf5ce6` (0.11.0 and later), the one SSDamn is built on. "Free" is the RAM free
before the start. For a scale, with all of the PC's 64 GB Basalt writes 182.2 and 194.9 tok/s and reads 2,262 and 11,323: a PC that holds every expert does not need `--low-ram`.

## The small PCs are simulated

The PC has 64 GB. Before each run another program allocated and locked 31, 35 or 47 GiB of it, so the engine saw 28, 24 or 12 GiB free, about what a 32 GB PC
has with little else open, a 32 GB PC with a browser, and a 16 GB PC with little else open. The lock is held for the whole run. What this does not imitate: a smaller
total (the engine reads it to choose a placement), fewer memory channels, a slower CPU. **No real 32 GB or 16 GB PC has run it.** While SSDamn runs, about
5.5 GiB of RAM stay free for other programs in all three cases.

## Every run

In the order they ran. The files are `basalt-bench`'s own JSON, with folder names removed.

| Run | Engine | Free RAM | Conversation | Essay | 2K prompt | 16K prompt | Drafts accepted, % (conv, essay) |
|---:|---|---|---:|---:|---:|---:|---|
| [1](runs/mistral5/1-basalt-28.json) | Basalt | 28 GiB | 42.1 | 56.0 | 142.4 | 991 | 63, 68 |
| [2](runs/mistral5/2-lowram-28.json) | SSDamn `--low-ram` | 28 GiB | 103.5 | 115.1 | 1,448 | 6,929 | 66, 64 |
| [3](runs/mistral5/3-lowram-24.json) | SSDamn `--low-ram` | 24 GiB | 90.3 | 103.7 | 1,467 | 6,428 | 57, 69 |
| [4](runs/mistral5/4-lowram-12.json) | SSDamn `--low-ram` | 12 GiB | 49.6 | 58.3 | 1,178 | 5,304 | 61, 69 |
| [5](runs/mistral5/5-basalt-28.json) | Basalt | 28 GiB | 33.1 | 52.8 | 138.7 | 996 | 50, 58 |
| [6](runs/mistral5/6-lowram-28.json) | SSDamn `--low-ram` | 28 GiB | 98.1 | 115.8 | 1,410 | 6,949 | 54, 56 |
| [7](runs/mistral5/7-lowram-24.json) | SSDamn `--low-ram` | 24 GiB | 94.1 | 104.9 | 1,475 | 6,484 | 57, 63 |
| [8](runs/mistral5/8-lowram-12.json) | SSDamn `--low-ram` | 12 GiB | 45.6 | 57.5 | 1,196 | 5,330 | 48, 66 |
| [9](runs/mistral5/9-basalt-28.json) | Basalt | 28 GiB | 36.0 | 54.8 | 132.4 | 1,053 | 59, 55 |
| [10](runs/mistral5/10-lowram-28.json) | SSDamn `--low-ram` | 28 GiB | 111.5 | 120.9 | 1,480 | 6,981 | 56, 56 |
| [11](runs/mistral5/11-lowram-24.json) | SSDamn `--low-ram` | 24 GiB | 93.5 | 104.1 | 1,465 | 6,465 | 51, 63 |
| [12](runs/mistral5/12-lowram-12.json) | SSDamn `--low-ram` | 12 GiB | 47.2 | 60.8 | 1,189 | 5,304 | 50, 69 |
| [13](runs/mistral5/13-basalt-64.json) | Basalt | all, 59 GiB | 182.2 | 194.9 | 2,262 | 11,323 | 59, 56 |
| [14](runs/mistral5/14-basalt-12.json) | Basalt | 12 GiB | 15.2 | 19.8 | 97.8 | 734 | 58, 56 |

Experts left on the SSD at the start: 59% with Basalt and 56% with SSDamn at 28 GiB free, 64% at 24, 90% at 12. SSDamn's count falls further as it runs: the card's copies
and RAM start out holding some of the same experts and stop doing so.

Settings: `--max-context 262144`, FP8 K/V, the pack's MTP drafter, sampling seed 1, the prompts of `basalt-bench` (`-t conv,prose -p 2048,16384`).
Reading speed includes making room on the card before the prompt and filling it again after.

**The machine** is that of the [DeepSeek benchmarks](low-ram.md#the-machine): RTX 5070 Ti 16 GB, Ryzen 7 7800X3D, DDR5-5200 and **two** PCIe 5.0 NVMe drives striped. One
drive, or a slower one, gives less, and nobody has measured how much.

**The pack** is a community variant of Mistral 5 Nano in the release's own MXFP4 format, converted with `tools/convert/convert.py`: the same layers, experts and sizes as
[the published pack](../models/mistral5.md#pack), other weights.

## Checks

- **The bytes.** `--diag-check-experts` compared every expert in RAM and on the card with the file at the end of three runs (28 GiB free; a 12 GiB budget; most of the card's
  memory held back, which puts the experts in the other of the two arrangements): 9,193, 6,264 and 7,424 experts, 0 differ.
- **Long texts.** A made-up diary with three codes hidden near its start, middle and end, 28 GiB free: 73,071 tokens read at 8,627 tok/s, 202,513 tokens at 7,973 tok/s. All
  codes right both times, and writing after them ran at 96 and 100 tok/s.
- **The answers.** 20 short questions with one right answer (arithmetic, logic, four Python functions that are run, Turkish, JSON, a tool call): all right. A smoke test, not a
  quality score.
- **Other use.** A picture, a growing chat, three requests at once (`--max-running 3`) and requests cut off while they were read or written: right answers, no errors.
- **Tests.** `expert_tier_late_test` drives the new placement through 640 windows and compares every expert with the file after each. It fails when the swaps are broken.

**Not measured:** KLD, power draw, one drive, Windows, a real PC with less RAM, hours of use.
