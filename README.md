<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header_dark.png">
    <img src="assets/header_light.png" alt="ChazMiner" width="720">
  </picture>
</p>

<h3 align="center">Pearl (PRL) mining on NVIDIA GeForce RTX 50-series GPUs</h3>

<p align="center">
  <a href="https://github.com/windyrunx/ChazMiner/releases"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="docs/hiveos.md"><b>HiveOS guide</b></a> &nbsp;·&nbsp;
  <a href="https://discord.gg/4aCZM7BdC"><b>Discord</b></a>
</p>

<br>

ChazMiner is a fast, modern GPU miner for **Pearl (PRL)** and its **PearlHash** algorithm, tuned for more hash per watt. It's built with Rust and CUDA and ships as a single program: point it at your pool, add your wallet, and it gets to work on every card in the rig. Support for other algorithms and GPU architectures will be added soon.

I'm a solo developer, and I test ChazMiner on my own mining rigs. I focus on sustained hashrate, power draw, and pool-accepted shares.

- **Automatic GPU tuning profiles.** ChazMiner picks a kernel for each card and respects the clocks and power limits you set.
- **HiveOS-ready.** Add the custom miner to your flight sheet and use your own pool, wallet, and worker name.

## Command line

```text
--pool host:port      Your pool. Add more, separated by commas, as backups.
--wallet ADDRESS      Your Pearl wallet address.
--worker NAME         A name for this rig (default: chazminer).
--password X          Pool password, if your pool uses one (default: x).
--gpu 0,1,3           Mine only on these cards.
--api-bind ADDR:PORT  Serve live stats as JSON, e.g. 127.0.0.1:7777.
--log-file PATH       Also save the log to a file.
--list-devices        Show the GPUs ChazMiner can see.
--self-test           Check every card's results, then exit.
--bench               Measure each card's hashrate, then exit.
--help                Everything else.
```

Most options can also be set with environment variables such as `CHAZ_POOL`, `CHAZ_WALLET` and `CHAZ_GPU`, which is handy in HiveOS *Extra config*.

## Live stats

Start ChazMiner with `--api-bind 127.0.0.1:7777` and open that address for a read-only JSON summary: total hashrate and, for each card, its hashrate, temperature, power, fan speed and share counts. The stats service can't change anything in the miner. Keep it on `127.0.0.1` unless it sits behind your own router or firewall.

## Hardware

ChazMiner currently supports **NVIDIA GeForce RTX 50-series** cards with driver **575 or newer**. RTX 40 and RTX 30 support is planned, and AMD and Intel cards may follow.

## What's next

More algorithms, starting with **Quantus** and **Parano1d (NOID)**, Windows and Docker builds, support for more NVIDIA generations, and continued performance work. Progress is shared on [Discord](https://discord.gg/4aCZM7BdC).

## Support

Questions, bug reports and ideas are welcome on [Discord](https://discord.gg/4aCZM7BdC) or at **chazminer@protonmail.com**.

## License

Copyright © 2026 windyrunx. All rights reserved.

This software may be used only for lawful cryptocurrency mining on hardware or systems that you own or are authorized to use. You are solely responsible for complying with all applicable laws, regulations, network rules and third-party terms.

All embedded or precompiled GPU binaries and machine code distributed with ChazMiner are proprietary. They may be executed only as part of an official or otherwise expressly authorized ChazMiner release.

Extracting, copying, modifying, reverse engineering, decompiling, disassembling, redistributing, sublicensing, selling, publishing, incorporating into another product or otherwise using these binaries without prior written permission from the copyright holder is prohibited, except where applicable law provides otherwise.

Third-party components remain subject to their respective licenses, listed in `THIRD-PARTY-NOTICES.txt` in each release package.

THIS SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR ITS USE.

<br>
<p align="center"><img src="assets/icon.png" alt="" width="64"></p>
<p align="center"><sub>© 2026 windyrunx · ChazMiner is not affiliated with NVIDIA, AMD, Intel or the Pearl project.</sub></p>
