# PRLminer

A fast Pearl (PRL) miner for NVIDIA GPUs — RTX 30, 40 and 50 series.

## Supported GPUs
- **RTX 30** (sm_86): 3060 Ti … 3090 Ti, and A10 / A40 / A6000
- **RTX 40** (sm_89): 4060 … 4090
- **RTX 50** (sm_120): 5070 … 5090

Linux, including HiveOS. Windows: later.

## Get it
Download the latest archive from the **Releases** page and unpack it:

    tar -xzf prlminer-<version>.tar.gz
    cd prlminer-<version>

## Run
    ./prlminer --pool <host:port> --wallet <your-PRL-address> --worker <name>

Or edit `config.env` and run `./start.sh`. See `./prlminer --help` for all options.

## Fee
1% dev fee. 0% on the project's own pool.

## Notes
- A self-test runs at start and must pass before mining begins.
- No overclock is applied by default.
- One version, one package, for every supported card.

## Terms
© 2026. All rights reserved. Provided as is, without warranty of any kind.
