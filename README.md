# Aria Energy PRL

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="Aria Energy PRL, the Pearl miner of AriaPool" width="100%">
</picture>

**The Pearl (PRL) GPU miner of AriaPool. NVIDIA RTX 30, 40 and 50 series, Linux, Windows and HiveOS.**

[AriaPool Pearl](https://pool.ariabrain.com/pearl.html) | [Discord](https://discord.gg/7M966hHqfQ) | Linux x86-64, Windows and HiveOS | binaries only

Aria Energy PRL mines Pearl (PRL), the proof of work built on large integer matrix products, computed here on the
tensor cores of NVIDIA GPUs. It is developed by the AriaPool team. This repository publishes the Linux, Windows and
HiveOS builds.

## Table of contents
- [Highlights](#highlights)
- [Download](#download)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [HiveOS](#hiveos)
- [Main options](#main-options)
- [Dev fee](#dev-fee)
- [Verifying a download](#verifying-a-download)
- [Troubleshooting](#troubleshooting)
- [Support](#support)
- [License](#license)

## Highlights
- **GPU kernels for each generation.** Dedicated tensor-core kernels for the RTX 30, 40 and 50 series, plus a
  portable kernel. At start-up the miner measures them on your card and keeps the fastest.
- **Checked at every start.** Each kernel runs a fixed test job on your card and its results are recomputed on the
  CPU. The miner refuses to start if anything differs. While mining, every share is recomputed on the CPU before it
  is sent.
- **Nothing to install.** The CUDA runtime is built into the miner. It only needs the NVIDIA driver.
- **Two builds in one archive.** `run.sh` (`run.bat` on Windows) starts the CUDA 13 build with the NVIDIA driver 580
  or newer, and the CUDA 12 build with the drivers 525 to 579 (528 to 579 on Windows).
- **Stays connected.** When the pool restarts or the network drops, the miner connects again by itself.
- **Compressed shares.** With the pools that announce it at login, shares are sent compressed (gzip): far less
  network traffic. The other pools receive them as before. Nothing to set (from 2.0.4).
- **Light on the CPU.** While the GPU computes, the miner sleeps: the CPU stays free for other work.
- **Ready for HiveOS and monitoring.** A HiveOS package (one process per card, hashrate and shares in the dashboard)
  and a local JSON stats endpoint.

## Download
| File | Content |
|---|---|
| `ariaenergy-prl-v<version>-linux-x86_64.tar.gz` | the miner (CUDA 13 and CUDA 12 builds), `run.sh`, README, checksums |
| `ariaenergy-prl-<version>.tar.gz` | the HiveOS package (custom miner) |
| `ariaenergy-prl-v<version>-windows-x86_64.zip` | the miner for Windows (CUDA 13 and CUDA 12 builds), `run.bat`, `start-mining.bat`, README, checksums (from 2.0.3) |
| `SHA256SUMS.txt` | SHA-256 checksums of the Linux and HiveOS archives |
| `SHA256SUMS-windows.txt` | SHA-256 checksum of the Windows archive |

The files are in the [releases](../../releases) of this repository and on the
[AriaPool Pearl page](https://pool.ariabrain.com/pearl.html).

## Requirements
- An NVIDIA GeForce RTX 30, 40 or 50 series card.
- The NVIDIA driver 525 or newer, 528 or newer on Windows (580 or newer recommended).
- Linux x86-64: Ubuntu 20.04 or newer, Debian, HiveOS. Or Windows 10 (1809 or newer) or 11, 64-bit.
- A Pearl address (prl1...).

## Quick start
```
tar xzf ariaenergy-prl-v<version>-linux-x86_64.tar.gz
cd ariaenergy-prl-v<version>-linux-x86_64
./run.sh --pool <pool host:port> --wallet prl1YOUR_ADDRESS --worker rig1
```
The miner works with the public Pearl GPU pools: give the address of your pool with `--pool`.

One process mines one card. On a rig with several cards, start one process per card, each with its own worker name
and stats port. Cards are numbered as in `nvidia-smi`:
```
CUDA_VISIBLE_DEVICES=0 ./run.sh --pool <pool host:port> --wallet prl1YOUR_ADDRESS --worker rig1-gpu0 --stats-port 4068 &
CUDA_VISIBLE_DEVICES=1 ./run.sh --pool <pool host:port> --wallet prl1YOUR_ADDRESS --worker rig1-gpu1 --stats-port 4069 &
```

Windows: extract the zip, put your pool, address and rig name in `start-mining.bat` and double-click it, or open a
command prompt in the folder and run `run.bat --pool <pool host:port> --wallet prl1YOUR_ADDRESS --worker rig1` (same
options). On a rig with several cards, open one command prompt per card and run `set CUDA_VISIBLE_DEVICES=N` before
`run.bat`. The NVIDIA Windows driver does not allow clock offsets through NVML: set the offset with your overclocking
tool and leave `--gpu-coffset` out. The miner is not signed: the first start may show a SmartScreen warning ("More
info", then "Run anyway").

## HiveOS
In a new flight sheet:
1. Miner: pick "Custom miner".
2. Installation URL: the link of `ariaenergy-prl-<version>.tar.gz` in the [releases](../../releases). HiveOS fills in
   the miner name, `ariaenergy-prl`.
3. Wallet and worker: your Pearl address in clear (prl1...), without `%WAL%` and without suffix. The rig name is
   appended automatically.
4. Pool URL: the host:port of your Pearl GPU pool. Pass: `x`, or the syntax of your pool for a fixed difficulty.
5. Extra config arguments: nothing needed by default.

Every NVIDIA card of the rig mines, one miner process per card, shown at the pool as `<rig>-gpu0`, `<rig>-gpu1` and
so on.

## Main options
```
    --pool <host:port>       pool (required)
    --wallet <address>       your Pearl address, prl1... (required)
    --worker <name>          rig name (default: aria)
    --password <password>    stratum password (default: x)
    --stats-port <port>      JSON stats endpoint on 127.0.0.1:<port> (hashrate, accepted, rejected, uptime)
    --color <mode>           auto (default: colours and timestamps on a terminal only), always, never
    --gpu-coffset <MHz>      core clock offset applied through NVML (needs root, not available on Windows), restored on exit
    --gpu-plimit <W>         power limit applied through NVML (needs root, administrator on Windows), restored on exit
-h, --help                   print help
-V, --version                print version
```
Environment: `ARIA_CUDA12=1 ./run.sh ...` forces the CUDA 12 build (Windows: `set ARIA_CUDA12=1` before `run.bat`).

## Dev fee
2 % of mining time: one 120-second round every 100 minutes mines to the dev wallet. It is announced at start-up.

## Verifying a download
In the folder of the download:
```
sha256sum -c --ignore-missing SHA256SUMS.txt
```
On Windows: `certutil -hashfile ariaenergy-prl-v<version>-windows-x86_64.zip SHA256`, to compare with
`SHA256SUMS-windows.txt`. Each archive also carries the checksums of its files: `sha256sum -c SHA256SUMS` in the
folder of the miner. A
checksum only proves that the file is the one that was published: download only from the releases of this
repository or from the AriaPool Pearl page.

## Troubleshooting
- **"NVIDIA driver too old for this miner build".** `run.sh` picks the CUDA 12 build below the driver 580. Below the
  driver 525, update the driver (HiveOS: `nvidia-driver-update`).
- **"selftest failed, refusing to start".** A kernel gave a result different from the CPU on your card. Send the
  start-up output on Discord.
- **"share mismatch".** A share found on the GPU failed the CPU check and the miner stopped. This usually comes from
  an overclock that is too high: lower the core clock offset.
- **"GPU tuning failed".** `--gpu-coffset` and `--gpu-plimit` need root on the rig itself (on Windows: run the miner
  as administrator, `--gpu-coffset` is not available there). Most containers cannot change GPU settings: set them on the host, or leave these options out.

## Support
- [Aria DevCode Discord](https://discord.gg/7M966hHqfQ)
- [AriaPool Pearl](https://pool.ariabrain.com/pearl.html)

## License
Proprietary, see [LICENSE](LICENSE). The binaries may be redistributed and used as published, unmodified.
