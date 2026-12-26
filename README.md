# TheNewMiner (tnm-miner)

A Pearl (PRL) miner for NVIDIA RTX 30, 40 and 50 cards.

## Supported
- **RTX 30**: 3060 Ti to 3090 Ti, and A10 / A40 / RTX A6000
- **RTX 40**: 4060 to 4090
- **RTX 50**: 5070 to 5090
- **Linux** x86_64: Ubuntu 18.04 or newer (glibc 2.27+), and **HiveOS** on such an image
- **Windows** 10 and 11, 64 bit
- NVIDIA driver 525 or newer. RTX 50 needs 580 or newer.
  On Windows 528 or newer.

Every download is on the [Releases](https://github.com/eiracoco-lang/tnm-miner/releases/latest) page, with its sha256.

## Linux
    tar -xzf tnm-miner-<version>.tar.gz
    cd tnm-miner
    ./tnm-miner setup      asks for the pool and for your wallet; Enter takes our own pool
    ./tnm-miner run        mines

Without questions, with any pool:

    ./tnm-miner -o stratum+ssl://HOST:PORT -u YOUR_WALLET -w NAME

In the background: `./tnm-miner start`, then `--status`, `--logs -f` and `--stop`. All options: `./tnm-miner --help`.

## Windows
Unpack `tnm-miner-<version>-windows.zip` into a folder of its own, for example on the desktop, and double-click `start-mining.bat`. In
`C:\Program Files` it cannot save its settings. The first time it asks for the pool (Enter takes our own), for your wallet and for a name
for this PC. The title of the window shows that name. After a crash it starts again by itself.

Windows and antivirus programs warn of every mining program. Compare the sha256 before you allow it.

## HiveOS
Make a flight sheet with the miner **Custom**:
- **Installation URL:** the link of `tnm-miner-<version>.tar.gz` on the Releases page
- **Hash algorithm:** `pearlhash`
- **Wallet and worker template:** `%WAL%.%WORKER_NAME%`
- **Pool URL:** `stratum+ssl://prl-stratum.the-new.win:3334` (our own pool), or any other: `stratum+ssl://HOST:PORT` or `HOST:PORT`

## Clocks
Auto-tune is on by default wherever the miner is allowed to change clocks (root, or a desktop session with Coolbits).
It raises the core clock, locks the memory clock, and restores both on a normal exit. Use `--tune off` to keep your own clocks.
On HiveOS it only locks the memory clock, on RTX 30 and RTX 50. Your core offset, power limit and fan settings stay as you set them.
On Windows it leaves clocks, power limit and fans as they are.

**RTX 40 with version 1.1.0 on plain Linux as root:** add `--tune-max 110`, for example `./tnm-miner run --tune-max 110`. Without it the miner
can raise the core clock too far, about 25 minutes after its first start: the cards stop and the miner ends. HiveOS and Windows are not concerned.
The next version will not need it.

## Fee
1 % developer fee. None on our own pool.

## Good to know
- Every card tests itself before it mines.
- A question? `tnm-miner report` writes one text file without wallet and password. Add it to an [issue](https://github.com/eiracoco-lang/tnm-miner/issues).

## Terms
© 2026. All rights reserved. Provided as is, without warranty of any kind.
