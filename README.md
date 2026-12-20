# KRminer

GPU miner for Quantus (QTC), Pearl (PRL), Parano1d (NOID) and Tenrai (TRAI) on NVIDIA RTX 30, 40 and 50 series. Linux x86_64 and HiveOS.
Dev fee 1%.

**Website and downloads: [krminer.com](https://krminer.com)**

[![KRminer console mining Pearl on an RTX 5070 Ti and an RTX 5080](https://krminer.com/console.webp)](https://krminer.com)

## Algorithms

| Coin | Algorithm | Option | Devices | Dev fee |
|---|---|---|---|---:|
| Quantus Network (QTC) | Poseidon2 | `-a quantus` (default) | NVIDIA | 1.00% |
| Pearl (PRL) | pearlhash | `-a pearl` | NVIDIA | 1.00% |
| Parano1d (NOID) | Poseidon2b | `-a noid` | NVIDIA | 1.00% |
| Tenrai (TRAI) | TenQ | `-a tenrai` | NVIDIA | 1.00% |

The dev fee targets 1% of mining time (120 s per 200 min). Your pool connection stays open. Once a switch is due and both pools have work, the miner switches after submitting a share to the current pool; it waits at most 120 s more for that share on the developer pool. Extra time on the developer pool postpones the next fee window.

### Supported GPUs

- **RTX 50 series** Blackwell, `sm_120`, driver 570 or newer
- **RTX 40 series** Ada Lovelace, `sm_89`
- **RTX 30 series** Ampere, `sm_86`

## Performance

**Quantus** (`-a quantus`)

| GPU | Core MHz | Rate | GPU W | MH/s per W | Build |
|---|---:|---:|---:|---:|---|
| RTX 5080 `sm_120` | 2500 | **882 MH/s** | 201 | 4.4 | 1.0.40 |
| RTX 5070 Ti `sm_120` | 2500 | **730 MH/s** | 178 | 4.1 | 1.0.40 |
| RTX 4070 Ti `sm_89` | 2400 | **604 MH/s** | 159 | 3.8 | 1.0.40 |
| RTX 5060 Ti `sm_120` | 2692 | **409 MH/s** | 99 | 4.1 | 1.0.40 |
| RTX 3070 `sm_86` | 1500 | **290 MH/s** | 103 | 2.8 | 1.0.35 |

**Pearl** (`-a pearl`)

| GPU | Core MHz | Rate | GPU W | TH/s per W | Build |
|---|---:|---:|---:|---:|---|
| RTX 5080 `sm_120` | 2692 | **230.5 TH/s** | 221 | 1.04 | 1.0.56 |
| RTX 5070 Ti `sm_120` | 2595 | **184.2 TH/s** | 180 | 1.02 | 1.0.56 |
| RTX 4070 Ti `sm_89` | 2610 | **159.2 TH/s** | 167 | 0.96 | 1.0.58 |
| RTX 5060 Ti `sm_120` | 2600 | **94.4 TH/s** | 93 | 1.02 | 1.0.58 |
| RTX 3070 `sm_86` | 1650 | **77.2 TH/s** | 121 | 0.64 | 1.0.58 |

**Parano1d** (`-a noid`)

| GPU | Core MHz | Rate | GPU W | MH/s per W | Build |
|---|---:|---:|---:|---:|---|
| RTX 4070 Ti `sm_89` | 2550 | **96.2 MH/s** | 169 | 0.57 | 1.0.48 |
| RTX 5060 Ti `sm_120` | 2692 | **57.3 MH/s** | 96 | 0.60 | 1.0.50 |
| RTX 3070 `sm_86` | 1650 | **45.7 MH/s** | 107 | 0.43 | 1.0.48 |

**Tenrai** (`-a tenrai`)

| GPU | Core MHz | Rate | GPU W | MH/s per W | Build |
|---|---:|---:|---:|---:|---|
| RTX 5080 `sm_120` | 2692 | **7.10 MH/s** | 219 | 0.032 | 1.0.60 |
| RTX 5070 Ti `sm_120` | 2587 | **6.44 MH/s** | 210 | 0.031 | 1.0.60 |
| RTX 4070 Ti `sm_89` | 2505 | **3.90 MH/s** | 148 | 0.026 | 1.0.60 |
| RTX 3070 Ti `sm_86` | 1410 | **3.90 MH/s** | 195 | 0.020 | 1.0.61 |
| RTX 3070 `sm_86` | 1605 | **3.35 MH/s** | 144 | 0.023 | 1.0.60 |
| RTX 5060 Ti `sm_120` | 2000 | **3.06 MH/s** | 85 | 0.036 | 1.0.61 |

## Download

The current version and its checksums are on **[krminer.com](https://krminer.com)**. Every version is kept at
`https://dl.krminer.com/<version>/`:

| File | For |
|---|---|
| `krminer-<version>.tar.gz` | HiveOS custom miner (flight sheet installation URL) |
| `krminer-<version>-linux.tar.gz` | Linux x86_64: Ubuntu, RaveOS, mmpOS, minerstat custom miner |
| `krminer-<version>-win64.zip` | Windows 10 or 11, x64 (`start_quantus.bat`, `start_pearl.bat`, `start_noid.bat`, `start_tenrai.bat`) |
| `SHA256SUMS` | SHA-256 checksums of the three archives |

The HiveOS package of each version is also attached to the
[GitHub releases](https://github.com/kr-miner/krminer/releases) of this repository:
`https://github.com/kr-miner/krminer/releases/download/<version>/krminer-<version>.tar.gz`.

Requirements: Linux x86_64 with glibc 2.28 or newer (Ubuntu 20.04 or newer), or Windows 10 or 11 x64; NVIDIA driver
with CUDA 12 (RTX 50: driver 570 or newer). No macOS build. On Windows, GPU tuning options such as
`--gpu-power-limit` need the miner to run as Administrator.

## Quick start

### Linux

```bash
wget https://dl.krminer.com/<version>/krminer-<version>-linux.tar.gz
tar -xzf krminer-<version>-linux.tar.gz
cd krminer-<version>-linux
./krminer pool -o stratum+tcp://qtc.kryptex.network:7049 -u WALLET/WORKER
./krminer pool -a pearl -o stratum+tcp://prl.kryptex.network:7048 -u WALLET.WORKER
./krminer pool -a noid -o stratum+tcp://noid.suprnova.cc:3337 -u o1ADDRESS.WORKER
./krminer pool -a tenrai -o stratum+ssl://hk4.innovpool.com:24243 -u trai1ADDRESS.WORKER
```

### Windows

Unzip `krminer-<version>-win64.zip`, replace WALLET and WORKER in `start_quantus.bat`, `start_pearl.bat`,
`start_noid.bat` or `start_tenrai.bat` and run it, or run `krminer.exe` with the same options as on Linux.

### HiveOS

Flight sheet with a custom miner: see [hiveos.md](hiveos.md).

## Pools

| Coin | Pool | URL | SSL | User |
|---|---|---|---|---|
| Quantus | Kryptex | `stratum+tcp://qtc.kryptex.network:7049` | `stratum+ssl://qtc.kryptex.network:8049` | `WALLET/WORKER` |
| Quantus | Suprnova | `stratum+tcp://quantus.suprnova.cc:7071` | `stratum+ssl://quantus.suprnova.cc:7074` | `WALLET.WORKER` |
| Pearl | Kryptex | `stratum+tcp://prl.kryptex.network:7048` | `stratum+ssl://prl.kryptex.network:8048` | `WALLET.WORKER` |
| Pearl | PearlFortune | `stratum+tcp://global.pearlfortune.org:8888` | same port (self-signed) | `WALLET.WORKER` |
| Pearl | LuckyPool | `stratum+tcp://pearl-eu1.luckypool.io:3360` | same port (self-signed) | `WALLET.WORKER` |
| Pearl | HeroMiners | `stratum+tcp://pearl.herominers.com:1200` | same port | `WALLET.WORKER` |
| Pearl | AlphaPool | `stratum+tcp://us1.alphapool.tech:5571` | none | `WALLET.WORKER` |
| Pearl | F2Pool | `stratum+tcp://pearl.f2pool.com:5500` | none | `ACCOUNT.WORKER` (F2Pool account) |
| Parano1d | Suprnova | `stratum+tcp://noid.suprnova.cc:3337` | `stratum+ssl://noid.suprnova.cc:3341` | `o1ADDRESS.WORKER` |
| Tenrai | InnovPool | none (TLS only) | `stratum+ssl://hk4.innovpool.com:24243` | `trai1ADDRESS.WORKER` |

Parano1d supports pool mining and `krminer benchmark -a noid`. The aliases `-a parano1d`
and `-a poseidon2b` also select NOID. Use an address beginning with `o1`; the local-node
command is not available for this algorithm.

Tenrai supports pool mining and `krminer benchmark -a tenrai`. The aliases `-a tenq` and
`-a trai` also select it. Use an address beginning with `trai1`. Tenrai pools take TLS only,
so the pool URL starts with `stratum+ssl://`. A GPU needs 2.5 GB of free video memory. The hash
rate follows the memory clock: leave `--gpu-memory-clock` out for Tenrai, and lower the core
clock with `--gpu-core-clock` to save power. The local-node command is not available for this
algorithm.

## Options

Pool, GPU selection, tuning (core and memory clocks, power limit) and output options: [parameters.md](parameters.md).

## Support

Bug reports and questions: [GitHub Issues](https://github.com/kr-miner/krminer/issues).

## License

Copyright (c) 2026 the KRminer author. All rights reserved. See [LICENSE](LICENSE).

You may use KRminer to mine on hardware you own or are authorized to use. Without written permission you may not
modify, reverse engineer, decompile or disassemble it (including its embedded GPU kernels), or redistribute,
sublicense or sell it.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED. IN NO EVENT SHALL THE AUTHOR BE
LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY ARISING FROM THE SOFTWARE OR ITS USE.

Third-party components keep their own licenses: parts of KRminer come from
[Quantus-Network/quantus-miner](https://github.com/Quantus-Network/quantus-miner) (Apache License 2.0,
[third-party/quantus-miner.LICENSE](third-party/quantus-miner.LICENSE)). Parano1d hash constants and reference
material retain their [Apache License 2.0 notice](third-party/parano1d.LICENSE). The TenQ reference
implementation of the Tenrai node retains its [Apache License 2.0 notice](third-party/tenrai.LICENSE). The bundled
cudarc loader keeps its MIT/Apache licenses.
