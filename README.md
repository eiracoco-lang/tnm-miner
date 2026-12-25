# TheNewMiner (tnm-miner)

A Pearl (PRL) miner for NVIDIA GPUs: RTX 30, 40 and 50 series.

## Supported GPUs
- **RTX 30**: 3060 Ti to 3090 Ti, and A10 / A40 / RTX A6000
- **RTX 40**: 4060 to 4090
- **RTX 50**: 5070 to 5090

Linux x86_64 (Ubuntu 22.04 or newer, glibc 2.34+) and HiveOS on an Ubuntu 22.04 image. Older images cannot start the miner. Windows: later.
NVIDIA driver 525 or newer; RTX 50 needs 580 or newer.

## Get it
Download the latest archive from the **Releases** page and unpack it:

    tar -xzf tnm-miner-<version>.tar.gz
    cd tnm-miner

## Run
    ./tnm-miner --pool <host:port> --wallet <your-PRL-address> --worker <name>

The first run saves the pool, wallet and worker in `tnm-miner.toml`. After that, `./tnm-miner` is enough.
For a TLS pool use `--pool stratum+ssl://<host:port>`.

    ./tnm-miner start       mine in the background
    ./tnm-miner --status    hashrate and shares of each GPU
    ./tnm-miner --stop      stop it
    ./tnm-miner --help      all options

## HiveOS
Make a flight sheet with the miner **Custom**:
- **Installation URL:** the link of `tnm-miner-<version>.tar.gz` on the Releases page
- **Hash algorithm:** `pearlhash`
- **Wallet and worker template:** `%WAL%.%WORKER_NAME%`
- **Pool URL:** `host:port`, or `stratum+ssl://host:port` for TLS

## Clocks
Auto-tune is on by default wherever the miner is allowed to change clocks (root, or a desktop session with Coolbits).
It raises the core clock, locks the memory clock, and restores both on a normal exit. Use `--tune off` to keep your own clocks.
On HiveOS it only locks the memory clock, on RTX 30 and RTX 50. Your core offset, power limit and fan settings stay as you set them.

## Fee
1% dev fee. 0% on the project's own pool.

## Notes
- Every GPU must pass a self-test at start before it mines.
- One package for every supported card.

## Terms
© 2026. All rights reserved. Provided as is, without warranty of any kind.
