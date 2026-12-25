# Low-RAM benchmarks

What [`--low-ram`](../low-ram.md) and `--drive-map` bring on a PC whose memory holds 45% of the model's experts.

| tokens per second | Basalt | SSDamn `--low-ram` | SSDamn `--low-ram --drive-map` |
|---|---:|---:|---:|
| Conversation | 22.7 | 45.4 | 48.0 |
| Essay | 24.7 | 47.8 | 52.0 |
| JSON output | 35.9 | 66.3 | 70.0 |
| **Average of the three** | **27.7** | **53.2** | **56.6** |
| Reading a 512-token prompt | 92 | 235 | the same |
| Reading a 2K prompt | 269 | 715 | the same |
| Reading a 16K prompt | 1,066 | about 2,700 | the same |

Writing: mean of 3 runs per engine. Reading: see [below](#reading-prompts). "Basalt" is the unmodified commit `cf65943e9`, 24 commits before 0.11.0.
SSDamn was built on that commit when these runs were made; it has since moved to `bd6cf5ce6` (0.11.0 and later). It also keeps
more of the card free for long chats now: 19 experts per layer there instead of 20. One later run of the released code: conversation 48.4, essay 49.8,
JSON 68.4 (average 55.5), 2K prompt 696, 16K prompt 2,688 tok/s.
The average of the three texts varies by at most 0.5 tok/s (standard deviation) between runs of one engine.

## The current code, with the screen on the card

The runs above had the screen on a second card. These are later, single runs with the desktop on the RTX 5070 Ti itself, where it takes about 0.4 GB, and at the longest context tried:

| tokens per second | DeepSeek, `--low-ram --drive-map`, context 524,288 | DeepSeek, `--low-ram` alone, context 131,072 | DeepSeek, 12 GB card (simulated) | Mistral 5 Nano, 28 GiB of RAM free | the same, 12 GB card (simulated) |
|---|---:|---:|---:|---:|---:|
| Conversation | 47.7 | 45.2 | 38.5 | 93.6 | 86.1 |
| Essay | 49.1 | 47.4 | 42.3 | 105.1 | 90.4 |
| JSON output | 65.9 | not run | not run | not run | not run |
| Reading a 2K prompt | 703 | 678 | 698 | 1,443 | 1,744 |
| Reading a 16K prompt | 2,665 | 2,640 | 2,038 | 6,513 | 5,799 |
| File | [1](runs/release/1-deepseek-512k.json) | [2](runs/release/2-deepseek-low-ram-only.json) | [3](runs/release/3-deepseek-12gb-card.json) | [4](runs/release/4-mistral5-28.json) | [5](runs/release/5-mistral5-28-12gb-card.json) |

0 of the experts in RAM and on the card differ from the file in all five. Version 0.1.0 read the 16K prompt of the first column at 1,957: with the desktop's share gone, a chunk of 8,192
tokens missed the room by a little and the prompt went in chunks of 4,096. The two Mistral columns are version 0.1.0; its code has not changed since. The first three files name
version 0.1.0's commit too, because the change was not committed yet when they ran. A text of 310,890 tokens with five
hidden codes was read in 95 seconds, all five codes right, with at least 318 MiB of the card free.

With the screen on a second card again, as in the first table, and the 524,288-token context: conversation 46.7, essay 51.2, JSON 68.3 (average 55.4), 2K prompt 693, 16K prompt 2,664
tok/s ([one run](runs/release/6-deepseek-512k-screen-elsewhere.json)). The size of the context costs next to nothing.

**From a fresh clone**, built and started with the README's commands: the 20 short questions of the [checks](#checks) gave 19 with DeepSeek, the one it misses in Basalt too, and 20 with
Mistral 5 Nano on 28 GiB of free RAM. Both read the numbers off a picture of a chart and found the three codes in a text of 23,000 tokens.

**Tests** of this code on Linux 7.4: 167 of 167 on the CPU, 112 of 121 on the card. The other 9 skip themselves: they need a second card, another kind of card, or Windows.

## Every run

In the order they ran, before SSDamn read prompts faster: the 16K column shows the old way for all three. The way it writes has not changed since. The files are `basalt-bench`'s own JSON, with folder names shortened.

| Run | Engine | Conversation | Essay | JSON | Average | 16K prompt | Tokens per pass (conv, essay, JSON) |
|---:|---|---:|---:|---:|---:|---:|---|
| [1](runs/1-basalt.json) | Basalt | 22.4 | 24.1 | 36.0 | 27.5 | 1,055 | 1.68, 1.40, 5.93 |
| [2](runs/2-low-ram.json) | SSDamn `--low-ram` | 43.3 | 48.8 | 66.4 | 52.8 | 1,072 | 1.77, 1.53, 5.84 |
| [3](runs/3-drive-map.json) | SSDamn `--low-ram --drive-map` | 48.2 | 52.8 | 69.7 | 56.9 | 1,088 | 2.12, 1.69, 5.98 |
| [4](runs/4-drive-map.json) | SSDamn `--low-ram --drive-map` | 47.1 | 51.5 | 70.2 | 56.3 | 1,062 | 2.37, 1.66, 6.22 |
| [5](runs/5-low-ram.json) | SSDamn `--low-ram` | 46.9 | 48.0 | 66.2 | 53.7 | 1,084 | 1.91, 1.56, 5.53 |
| [6](runs/6-basalt.json) | Basalt | 22.8 | 24.7 | 36.0 | 27.8 | 1,057 | 1.78, 1.41, 5.99 |
| [7](runs/7-basalt.json) | Basalt | 22.9 | 25.1 | 35.5 | 27.9 | 1,086 | 1.63, 1.39, 5.60 |
| [8](runs/8-low-ram.json) | SSDamn `--low-ram` | 46.0 | 46.5 | 66.5 | 53.0 | 1,081 | 1.98, 1.45, 5.93 |
| [9](runs/9-drive-map.json) | SSDamn `--low-ram --drive-map` | 48.6 | 51.6 | 69.9 | 56.7 | 1,133 | 2.18, 1.63, 5.98 |

Tokens per pass is the luck and skill of the drafter: higher means more tokens per step. The prompts, the seed and the settings are the same for all, but
the text a run writes is not, because placement changes rounding. This is why single runs differ, and why the table shows means.

## Reading prompts

`--low-ram` reads prompts its own way since commit "`--low-ram` reads prompts faster"; `--drive-map` changes nothing there. These numbers come from fewer runs
than the writing speeds.

| Prompt | Basalt | SSDamn | Where from |
|---:|---:|---:|---|
| 512 tokens | 92 | 235 | `basalt-bench -p 512`, one run each |
| 2K tokens | 269 | 715 | `basalt-bench -p 2048`, one run each |
| 16K tokens | 1,066 | about 2,700 | Basalt: runs 1, 6 and 7. SSDamn: 2,683 to 2,706 in three reads of 15,000 and 15,431 tokens through the engine's own protocol |

Basalt's short prompts are in [this file](runs/10-basalt-prompts.json); SSDamn's run was stopped after them, before it wrote its own.

## The machine

| | |
|---|---|
| Card | RTX 5070 Ti 16 GB, 300 W limit, PCIe 5.0 x16, driver 620.85.02 (a second card drives the screen and does no work) |
| CPU | Ryzen 7 7800X3D, 8 cores |
| RAM | 64 GB DDR5-5200 (4 x 16 GB), 50 GiB of it for experts, about 5 GB left free |
| Drives | two KIOXIA Exceria Pro G2 (PCIe 5.0 x4 each), dm-striped in 256 KB chunks, ntfs3, mounted read-only |
| System | CachyOS, Linux 7.4.0, CUDA 13.5.79, PCIe ASPM policy `performance` |

One slower drive will do worse: about 8 to 10% of the experts a window asks for come from the drives. Estimates: [which drives](../low-ram.md#which-drives).

## The pack

DeepSeek-V4.1-Flash-1214 with the experts and trunk of [ISTA-DASLab's GSQ-RCO IQ2_XXS GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF), 123 GiB of experts. The drafter, the vision tower and the
MXFP8 Engram table are those of an existing DeepSeek-V4.1-Flash-1214 `.basalt` pack, copied with `tools/convert/convert.py --gguf ... --sections-from`. All
1,043 tensors were compared with the sources (`--verify`). The pack is not published; [this command](../low-ram.md#convert-a-pack) makes one with the same experts.

Smaller experts mean more of them in memory, so the pack matters as much as the engine. They also cost quality: on the earlier 1017 checkpoint Basalt
[measured](../precision/deepseek41.md#against-the-bf16-reference) a mean KLD of 0.43 for GSQ-RCO IQ2_XXS against 0.24 for UD-IQ2_XXS. This 1214 pack was not scored.

## Checks

**Real requests.** Eight new chat requests through the server's API, greedy, no thinking, at a 524,288-token context. None was used while tuning. One run each.

| Request (up to 600 tokens) | Basalt | `--low-ram` | `--low-ram --drive-map` |
|---|---:|---:|---:|
| Review and rewrite a function | 21.2 | 43.2 | 50.6 |
| Explain heat pumps | 21.6 | 47.0 | 51.2 |
| Write an email | 20.5 | 45.7 | 50.1 |
| Compare theories in history | 21.5 | 45.1 | 49.0 |
| Write and explain SQL | 22.2 | 47.3 | 56.1 |
| Write a story | 20.0 | 45.2 | 50.2 |
| Explain a recipe, in Turkish | 24.6 | 44.8 | 62.6 |
| Plan a trip | 23.7 | 46.3 | 51.5 |
| **All tokens over all time** | **22.1** | **45.6** | **52.7** |

**Time to the first token** of the same eight requests, in seconds, measured before prompts were read faster:

| | Basalt | `--low-ram` | `--low-ram --drive-map` |
|---|---:|---:|---:|
| Mean | 1.49 | 1.11 | 1.01 |
| Fastest, slowest | 1.01, 2.18 | 0.60, 2.37 | 0.50, 2.42 |

**Not measured:** KLD, power draw, pictures.

**Long context**, `--low-ram`, context 524,288. A made-up diary with three codes hidden near its start, middle and end:

| Prompt | Reading | Writing after it | All three codes right |
|---:|---:|---:|---|
| 24,545 tokens | 2,636 tok/s | 38.5 tok/s | yes |
| 302,574 tokens | 3,018 tok/s | 44.4 tok/s | yes |

With `--drive-map`, in an earlier run, writing after the same two prompts was 46.9 and 48.7 tok/s.

**The bytes.** After eight texts of 400 tokens, `--diag-check-experts` compared the 6,200 experts in RAM and the 800 on the card with the file: 0 differ.

**Reading.** While prompts of 87, 999 and 3,999 tokens were read, each of the 19,575 experts the card used was compared with the file: 0 differ. After 12
prompts of 87 to 15,431 tokens, Basalt's way of reading and the new one name the same likeliest next token. Its probability differs by rounding, in a few cases a
little more than between two runs of the old way.

**The answers.** 20 short questions with one right answer (arithmetic, logic, four Python functions that are run, Turkish, JSON, a tool call): 19 of 20 with
Basalt, with `--low-ram` and with `--low-ram --drive-map`, and the same one wrong. This is a smoke test, not a quality score; no KLD was measured.

**Tests.** Basalt's test suite for this build and a new test of every way an expert reaches a window (`expert_tier_refill_test`) pass on this PC. The tests that
measure the card's free memory need it to themselves: run them with `ctest -j1`.

## Windows

The same PC and packs on Windows 11 write 37 to 39 tok/s with DeepSeek: [Windows benchmarks](windows.md).

## Run it yourself

```sh
bin/basalt-bench --model PACK.basalt --seed 1 -t conv,struct,prose -p 16384 -o json -- \
    --resident-budget-gib 50 --low-ram --drive-map pack.map
```

Leave out `--drive-map`, or both flags, for the other two columns. `--engine PATH` runs another build of the engine with the same prompts.

These numbers cannot go into Basalt's community table: it takes runs with every expert in memory only.
