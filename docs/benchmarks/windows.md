# Windows benchmarks

[`--low-ram`](../low-ram.md) on Windows 11, on the PC of the [Linux benchmarks](low-ram.md#the-machine) with the same packs.

| tokens per second | Basalt, Windows | SSDamn, Windows | SSDamn, Linux |
|---|---:|---:|---:|
| **DeepSeek-V4.1-Flash**, 64 GB of RAM: conversation | 12.8 | 36.6 | 48.0 |
| essay | not run | 38.9 | 52.0 |
| reading a 2K prompt | 47.0 | 598 | 715 |
| reading a 16K prompt | not run | 1,624 | about 2,700 |
| **Mistral 5 Nano**, 28 GiB of RAM free: conversation | 20.9 | 86.7 | 104.4 |
| essay | stopped, RAM low | 99.1 | 117.3 |
| reading a 2K prompt | 128 | 1,408 | 1,446 |
| reading a 16K prompt | 557 | 6,536 | 6,953 |
| **Mistral 5 Nano**, 12 GiB free: conversation | not run | 44.8 | 47.5 |
| essay | not run | 55.3 | 58.9 |
| reading a 2K prompt | not run | 1,085 | 1,187 |
| reading a 16K prompt | not run | 5,080 | 5,313 |

**The Windows columns come from short runs**: SSDamn's are the mean of two, Basalt's are one run. The two runs of a setting differ by up to 8%, so read them as "about". The Linux column is the mean of three runs ([DeepSeek](low-ram.md), with the
direct path; [Mistral 5 Nano](low-ram-mistral5.md)). The PCs with 28 and 12 GiB free are simulated: another program locks the rest of the RAM for the whole run.

"Basalt" is the unmodified commit `bd6cf5ce6`, built with MSVC as its documentation says, with the settings it picks by itself. For DeepSeek it took 48 GiB of RAM for experts and
left almost none free; for the essay with Mistral 5 Nano it stopped with "RAM low". A smaller `--resident-budget-gib` would avoid that. It was not tried, so this is not
Basalt at its best on Windows.

## Every run

`basalt-bench --seed 1`, 1,200 tokens at most for each text. The files are its own JSON, with folder names removed.

| Run | Engine | Model, free RAM | Conversation | Essay | 2K prompt | 16K prompt | Drafts accepted, % (conv, essay) |
|---:|---|---|---:|---:|---:|---:|---|
| [1](runs/windows/1-basalt-deepseek.json) | Basalt | DeepSeek, all | 12.8 | not run | 47.0 | not run | 85 |
| [2](runs/windows/2-basalt-mistral5-28-stopped.txt) | Basalt | Mistral, 28 GiB | 20.9 | stopped | | | 68 |
| [3](runs/windows/3-basalt-mistral5-28-prompts.json) | Basalt | Mistral, 28 GiB | | | 128 | 557 | |
| [4](runs/windows/4-ssdamn-deepseek.json) | SSDamn `--low-ram --resident-budget-gib 41` | DeepSeek, all | 35.9 | 38.6 | 592 | 1,562 | 74, 74 |
| [5](runs/windows/5-ssdamn-mistral5-28.json) | SSDamn `--low-ram` | Mistral, 28 GiB | 88.9 | 99.1 | 1,434 | 6,519 | 60, 59 |
| [6](runs/windows/6-ssdamn-mistral5-12.json) | SSDamn `--low-ram` | Mistral, 12 GiB | 46.3 | 54.6 | 1,067 | 5,082 | 46, 70 |
| [7](runs/windows/7-ssdamn-deepseek.json) | SSDamn `--low-ram --resident-budget-gib 41` | DeepSeek, all | 37.4 | 39.3 | 603 | 1,685 | 76, 78 |
| [8](runs/windows/8-ssdamn-mistral5-28.json) | SSDamn `--low-ram` | Mistral, 28 GiB | 84.5 | 99.2 | 1,381 | 6,553 | 63, 56 |
| [9](runs/windows/9-ssdamn-mistral5-12.json) | SSDamn `--low-ram` | Mistral, 12 GiB | 43.3 | 55.9 | 1,103 | 5,077 | 52, 68 |

Context: 131,072 tokens for DeepSeek, 262,144 for Mistral 5 Nano. Runs 7 to 9 are a build of a fresh clone made with the [published steps](../low-ram.md#build-it-on-windows). Runs 4 to 6 came before the last fixes, which touch the end of a
run and the rounding in the CPU kernels.

## Why Windows needed its own work

The first build of the Linux code on Windows wrote 15 tok/s with DeepSeek, and 12 with Mistral 5 Nano on 12 GiB. Four things held it back:

1. **A mapped file is read one piece at a time.** NTFS completes the unbuffered reads of a file one after another while anything has the file mapped, or has read it
   through the file cache shortly before. The engine did both. With `--low-ram` nothing maps the pack or reads it through the cache now. This alone took
   Mistral 5 Nano on 12 GiB from 12 to 36 tok/s.
2. **The card reached too little RAM.** The engine left a wide margin below what Windows lets a card hold. With one card it now holds up to 41 GiB of 64. A larger page file does not
   help: it is on the drive.
3. **MSVC's code for the CPU's experts is slow.** An expert in MXFP4 runs at 23 GB/s from MSVC and at 60 GB/s from Clang on this CPU, with the same source. `clang-cl` compiles those
   files when it is there, MSVC the rest. Mistral 5 Nano on 28 GiB went from 61 to 91 tok/s with it.
4. **There was no way from the drive into the card.** Linux has dma-buf. On Windows 11 an I/O ring reads into a window onto the card's memory, whose pages are locked once: 21 GB/s
   from these two drives. `ReadFile` locks them for each request and stops at 4 GB/s. The card then copies each piece from the window to its place. If Windows moves the
   window, a mark in it tells the engine, which reads the piece again and goes on through RAM.

DeepSeek stays behind Linux, most in reading. One reason is the RAM: 41 GiB of experts instead of 50, so more of them come from the drives. The rest was not taken apart. How much the fourth point alone brings
was not measured cleanly. `--drive-map none` turns it off.

## Checks

- **Experts:** after runs 4 to 9 (`--diag-check-experts`) every expert in RAM and on the card was compared with the file: 5,760 with DeepSeek, up to 8,294 with Mistral 5 Nano. 0 differ.
- **Answers:** 20 short questions with one right answer: 19 right with DeepSeek, with the same miss as on Linux, and 20 with Mistral 5 Nano.
- **Long texts:** three codes hidden in texts of 72,000 and 73,000 tokens, one text for each model: all found.
- **A full card:** another program filled the card past its 16 GB while experts were read into it. 3,947 batches of three experts, 0 wrong, and nothing written into the other program's memory.
- **Pictures and three requests at once** work with both models.
- **Tests:** all 154 CPU tests pass. Of 121 GPU tests, 106 pass, 9 need a second card or shared memory and skip, and six fail: `mistral5_kernels`, `mistral5_sdsa`, `ds41_router`, `ds41_attn_index`, `ds41_dspark` and `ds41_vision_reserve`. They fail the same way in the
  unmodified Basalt on Windows. The Linux build of the same commit passes the first five on this card (Debian 13 in WSL2). The sixth expects a full card to refuse memory, which the Windows driver does not do.

**Not tried:** Windows 10, a single drive, a real PC with 32 or 16 GB, a card that also drives the screen, hours of use, texts longer than 73,000 tokens, KLD.

## The software

| | |
|---|---|
| System | Windows 11 Pro, build 26300, driver 621.47, balanced power plan |
| Drives | the same two, as one Storage Spaces stripe (simple, 2 columns, 256 KB) with NTFS |
| Built with | MSVC 19.44, clang-cl 23.1.7 for the CPU kernels, CUDA 13.5.79 |

## Run it yourself

```bat
bin\basalt-bench --model PACK.basalt --seed 1 -t conv,prose -p 2048,16384 -o json -- --low-ram --resident-budget-gib 41
```

Leave the budget out for Mistral 5 Nano. Close WSL first (`wsl --shutdown`): it can hold many GB of RAM.
