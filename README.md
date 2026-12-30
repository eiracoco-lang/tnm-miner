# TheNewMiner (tnm-miner)

A miner for Pearl (PRL) and NEB on NVIDIA RTX 30, 40 and 50 cards.

## Supported
- **RTX 30, RTX 40 and RTX 50**, and A10 / A40 / RTX A6000. We have run it on RTX 3080, 4080 SUPER, 4090, 5070 Ti and 5090. The other
  cards run the same program, and every card tests itself before it mines.
- **Linux** x86_64: Ubuntu 18.04 or newer (glibc 2.27+), and **HiveOS** on such an image
- **Windows** 10 and 11, 64 bit
- NVIDIA driver 525 or newer. RTX 50 needs 580 or newer.
  On Windows 528 or newer.

Every download is on the [Releases](https://github.com/eiracoco-lang/tnm-miner/releases/latest) page, with its sha256.

## Linux
    tar -xzf tnm-miner-<version>.tar.gz
    cd tnm-miner
    ./tnm-miner setup      asks for the pool and for your wallet; Enter takes our own pool
    sudo ./tnm-miner run   mines

Without `sudo` it mines too, but it may not tune the clocks: about 4 % less on an RTX 4080 SUPER.

Without questions, with any pool:

    sudo ./tnm-miner -o stratum+ssl://HOST:PORT -u YOUR_WALLET -w NAME

In the background: `sudo ./tnm-miner start`, then `--status`, `--logs -f` and `--stop`. All options: `./tnm-miner --help`.
To mine again by itself after a restart of the computer: the README in the package has the lines for systemd.

## Windows
The newest package for Windows is [tnm-miner-1.3.2-windows.zip](https://github.com/eiracoco-lang/tnm-miner/releases/tag/v1.3.2).
Unpack it into a folder of its own, for example on the desktop, and double-click `start-mining.bat`. In
`C:\Program Files` it cannot save its settings. The first time it asks for the pool (Enter takes our own), for your wallet and for a name
for this PC. The title of the window shows that name. After a crash it starts again by itself.

Windows and antivirus programs warn of every mining program. Compare the sha256 before you allow it.

## HiveOS
Make a flight sheet with the miner **Custom**:
- **Installation URL:** the link of `tnm-miner-<version>.tar.gz` on the Releases page
- **Hash algorithm:** `pearlhash`
- **Wallet and worker template:** `%WAL%.%WORKER_NAME%`
- **Pool URL:** `stratum+ssl://prl-stratum.the-new.win:3334` (our own pool), or any other: `stratum+ssl://HOST:PORT` or `HOST:PORT`
- **Extra config arguments:** empty, or options of the miner, for example `--gpus 0,2`

To see the table of the cards type `miner` in the Hive shell; Ctrl+A, then D leaves it, and it mines on.

A new version: the miner says it on the screen in one line. Put the new link into the flight sheet, the rig installs it by itself.
If the version you run has a serious problem, a red line on the screen says so and which version to use; HiveOS shows it short beside the version.

Leave the memory clock empty in the overclock settings. The miner locks it low by itself: on an RTX 4080 SUPER that gives
1.5 % more at full power and 13 % more at 180 W.

## NEB
The same download mines NEB (Neural Engine Byte). Put the word `neb` behind the name of the program:

    ./tnm-miner neb setup      asks for the pool and for your NEB wallet; Enter takes our own pool
    sudo ./tnm-miner neb run   mines

Without questions: `./tnm-miner neb -o HOST:PORT -u YOUR_NEB_WALLET -w NAME`. In the background: `neb start`, then `neb --status`,
`neb --logs -f` and `neb --stop`. NEB has settings and a log of its own: what you set for Pearl stays as it is.

In **HiveOS** take the same flight sheet with your NEB address (it starts with `neb1`) in the wallet, hash algorithm `neb` and the pool URL
`neb-tcp.the-new.win:13442` (our own pool). The address decides which coin is mined.

- 1.3.2 ran on an RTX 3080 and an RTX 3070, earlier builds of it on an RTX 4090 and an RTX 5090. Every card tests itself before it mines.
- Pools: tried with our own and with HeroMiners, LuckyPool, Suprnova, KoboldPool, K1Pool and VeinPool. A pool that speaks only the official
  protocol `neb-pool/1` does not work yet; the miner says so.
- One card mines one coin at a time. With several cards `--gpus` gives each coin its own.
- **The hashrate of NEB goes up and down, and that is normal.** Every block brings other models, easier or harder ones, for every miner alike: the same RTX 3080 makes about 800 MH/s on
  some and 1250 on others. Judge your card by its watts, its core clock and its rejected shares, and compare two miners only at the same time.
- While it mines NEB the miner locks the memory clock low, where it may (HiveOS, or `sudo`): on an RTX 3080 the same hashrate with about 35 W less.
  Core clock, power limit and fans stay as you set them. `--tune off` leaves the memory clock alone too.
- RTX 40 and 50: a memory lock of your own at 810 MHz, as many set it for Pearl, makes NEB slow. Leave the memory clock empty for NEB and the miner
  chooses; on HiveOS it says so on the screen.
  To compare two miners or two settings, run them in turns within the same hour.

## Several cards
| you want | how |
|---|---|
| only some of the cards | `--gpus 0,2`, the numbers of nvidia-smi; `--list-devices` shows them |
| a second pool | `-o first:port,second:port`, in HiveOS the same in the pool URL |
| less power | set a power limit yourself, it stays; or `--tune balanced` or `--tune eco` |
| to watch the rig from another computer | `--api-port 4068 --api-bind ADDRESS_OF_THE_RIG`: JSON, read only |

## Clocks
Auto-tune is on by default wherever the miner is allowed to change clocks (root, or a desktop session with Coolbits).
It raises the core clock, locks the memory clock, and restores both on a normal exit. Use `--tune off` to keep your own clocks.
On HiveOS it only locks the memory clock. Your core offset, power limit and fan settings stay as you set them.
On Windows it leaves clocks, power limit and fans as they are.

## Fee
1 % developer fee. None on our own pool.

## If it does not work
- **HiveOS says `Unable to install miner`:** the rig cannot reach github.com. Download the file on another computer, keep its name, put it
  into `/hive/miners/custom/downloads/` on the rig and start the miner again.
- **A card is shown in red as left out:** it failed its self-test, or it ended the miner three times, each time within ten
  minutes, or it stopped answering while it mined. Lower its overclock, then stop and start the miner to try it again. On Linux and
  HiveOS you can also wait: the miner tries it again by itself within two hours, and less often while it keeps failing; the table says when. (Not while it mines NEB:
  there stop the miner and start it again.)
- **The cards are paused:** the pool does not answer. They mine again by themselves when it is back. A second pool helps, see above.
- **0 to 9 TH/s:** a second miner works on the same card. Stop all of them, start one.
- **Anything else:** `tnm-miner report` writes one text file without wallet and password. Add it to an [issue](https://github.com/eiracoco-lang/tnm-miner/issues).
  On HiveOS type `cd /hive/miners/custom/tnm-miner && ./tnm-miner report`.

## Terms
© 2026. All rights reserved. Provided as is, without warranty of any kind.
