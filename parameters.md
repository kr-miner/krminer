# KRminer parameters

```bash
krminer pool -a pearl -o stratum+tcp://prl.kryptex.network:7048 -u WALLET.WORKER -d 0,2 --gpu-power-limit 150
```

## Pool

`-o` takes `stratum+tcp://` (plain) or `stratum+ssl://` (TLS) URLs.

| Parameter | Example | Default |
|---|---|---|
| `-a`, `--algo` | `-a quantus`, `-a pearl`, `-a noid`, `-a tenrai` | `quantus` |
| `-o`, `--url` | `-o stratum+tcp://prl.kryptex.network:7048` | |
| `-u`, `--user` | `-u WALLET.WORKER` | |
| `-p`, `--pass` | `-p x` | `x` |
| `--no-strict-ssl` | `--no-strict-ssl` | check, warn if untrusted |
| `--pearl-stratum` | `--pearl-stratum v1` | `auto` |

Parano1d uses `-a noid` (aliases `parano1d`, `poseidon2b`) with an `o1ADDRESS.WORKER`
login. Suprnova endpoints are `stratum+tcp://noid.suprnova.cc:3337` and
`stratum+ssl://noid.suprnova.cc:3341`. Pool mining and `benchmark` on NVIDIA are supported;
CPU, WGPU and local-node modes are unavailable for NOID. `--pearl-stratum` applies only to Pearl.

Tenrai uses `-a tenrai` (aliases `tenq`, `trai`) with a `trai1ADDRESS.WORKER` login. Its pools
take TLS only, for example `stratum+ssl://hk4.innovpool.com:24243` (InnovPool). Pool mining and
`benchmark` on NVIDIA are supported, on GPUs with 2.5 GB of free video memory. Tenrai's hash rate
follows the memory clock, so leave `--gpu-memory-clock` out for it.

## GPU

| Parameter | Example | Default |
|---|---|---|
| `-d`, `--gpu-list` | `-d 0,2` | all |
| `--list-devices` | `krminer --list-devices` | |

## Tuning (NVIDIA)

| Parameter | Example | Range | Default |
|---|---|---|---|
| `--gpu-core-clock` | `--gpu-core-clock 2460` | MHz, up to the card's highest | unchanged |
| `--gpu-core-offset` | `--gpu-core-offset 200` | MHz, what the driver allows for the card | unchanged |
| `--gpu-memory-clock` | `--gpu-memory-clock 405` | MHz, up to the card's highest; `405`, `810` or the full clock | unchanged |
| `--gpu-memory-offset` | `--gpu-memory-offset -2000` | MHz, what the driver allows for the card | unchanged |
| `--gpu-power-limit` | `--gpu-power-limit 150,_,140` | W, what the driver allows for the card | unchanged |
| `--gpu-target-temp` | `--gpu-target-temp 65` | C, `30 .. 110` | fan left to the driver |
| `--gpu-target-mem-temp` | `--gpu-target-mem-temp 80` | C, `30 .. 110` | fan left to the driver |
| `--gpu-fan-min` | `--gpu-fan-min 40` | %, the card's fan range | the card's lowest |
| `--gpu-fan-max` | `--gpu-fan-max 90,_,100` | %, the card's fan range | 100 |

One value applies to every mining GPU; a comma list gives one per GPU, and `_` leaves a GPU as
it is. A value outside its range stops the miner at start with a message naming the range.
`krminer --list-devices` shows what the driver allows for each card: the highest clocks, the
offset ranges and the power limit range.

`--gpu-memory-clock 405` holds 405 MHz under load on Linux (run as root, RTX 30 and 40 series,
NVIDIA driver 595 or newer): krminer also sets the driver's P5 memory entry to 405 MHz and puts
it back on exit. Elsewhere it locks 810 MHz and logs why.

`--gpu-target-temp` and `--gpu-target-mem-temp` hold a core and a memory temperature in C by
driving the fan while the miner mines (run as root; tested on Linux). With both, the fan follows
whichever needs more; `--gpu-fan-min` and `--gpu-fan-max` bound its speed in percent. The memory
temperature is the `MemTemp` column of the table: a GPU that reports none holds the core target
only. At the upper fan limit the miner only warns; it does not lower the power. Leave these
options out where something else drives the fans, such as HiveOS Autofan.

The previous values come back when the miner exits, and the driver controls the fans again. A
small helper the miner starts for itself, `krminer gpu-guard`, does the same even when the miner
is killed or crashes, and logs that to `krminer-gpu-guard.log` in the temporary directory.

## Output

| Parameter | Example | Default |
|---|---|---|
| `-l`, `--log-file` | `-l miner.log` | |
| `--no-color` | `--no-color` | |
| `--disable-gpu-extra-sensors` | `--disable-gpu-extra-sensors` | RTX 50 hotspot/VRAM shown (Linux, root) |
| `-v`, `--verbose` | `-v` | |
