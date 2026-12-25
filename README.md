# TheNewMiner (tnm-miner)

A Pearl (PRL) miner for NVIDIA GPUs: RTX 30, 40 and 50 series.

## Supported GPUs
- **RTX 30**: 3060 Ti to 3090 Ti, and A10 / A40 / RTX A6000
- **RTX 40**: 4060 to 4090
- **RTX 50**: 5070 to 5090

Linux x86_64 (Ubuntu 22.04 or newer, glibc 2.34+) and HiveOS. Windows: later.
NVIDIA driver 525 or newer; RTX 50 needs 580 or newer.

## Get it
Download the latest archive from the **Releases** page and unpack it:

    tar -xzf tnm-miner-<version>.tar.gz
    cd tnm-miner

## Run
    ./tnm-miner --pool <host:port> --wallet <your-PRL-address> --worker <name>

Or put `PRL_POOL=`, `PRL_WALLET=` and `PRL_WORKER=` in a file named `config.env` in the same folder and run `./tnm-miner run`.
See `./tnm-miner --help` for all options.

## Clocks
Auto-tune is on by default wherever the miner is allowed to change clocks (root, or a desktop session with Coolbits).
It raises the core clock, locks the memory clock, and restores both on a normal exit. Use `--tune off` to keep your own clocks.
On HiveOS your core offset, power limit and fan settings stay as you set them.

## Fee
1% dev fee. 0% on the project's own pool.

## Notes
- Every GPU must pass a self-test at start before it mines.
- One package for every supported card.

## Terms
© 2026. All rights reserved. Provided as is, without warranty of any kind.
