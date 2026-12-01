# Installing ChazMiner on HiveOS

ChazMiner runs on HiveOS as a **custom miner**. HiveOS downloads and installs it from the release link when you apply the flight sheet.

This release targets NVIDIA GeForce RTX 50-series (Blackwell) and RTX 30-series (Ampere) GPUs, including rigs that mix both, and needs NVIDIA driver 575 or newer.

## 1. Add your Pearl wallet

In HiveOS, open **Wallets → Add Wallet**. Choose the coin **PRL** (add it as a custom coin if it is not listed), paste your Pearl address and save.

## 2. Create the flight sheet

Open **Flight Sheets** and create a new one:

1. **Coin:** PRL
2. **Wallet:** the wallet from step 1
3. **Pool:** `Configure in miner`
4. **Miner:** `Custom`, then click **Setup Miner Config** and fill in:

| Field | What to enter |
|---|---|
| Miner name | `chazminer` (filled in automatically from the installation URL) |
| Installation URL | `https://github.com/windyrunx/ChazMiner/releases/download/<tag>/chazminer-<version>.tar.gz` (copy the exact link from the release page) |
| Hash algorithm | leave as is (ChazMiner always mines PearlHash) |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | your Pearl pool as `host:port`, for example `pearl-us-east.luckypool.io:3360`. Add backup pools separated by commas. |
| Pass | leave empty, unless your pool asks for a password |
| Extra config arguments | leave empty |

Click **Apply Changes**, give the flight sheet a name, click **Create Flight Sheet**, and then apply it to your rig with the rocket button.

## 3. Check that it is working

- **Miner log:** on the rig, open **Miner** (or run `miner log` in the Hive shell). When ChazMiner starts, it lists each GPU it detected. Over the next minutes you should see shares reported as accepted.
- **Dashboard:** after a minute or two, the rig shows the ChazMiner hashrate per GPU and the accepted and rejected share counts.
- **Pool:** your worker shows up on the pool's page for your wallet.

The first job takes about a minute to prepare, so the hashrate shows 0 for a short time after a start.

## GPU settings

ChazMiner does not change clocks, power limits or fan speeds. Set them in HiveOS (Overclocking) as you normally would.

## Optional extra config

Put one item per line in **Extra config arguments**:

| Line | Effect |
|---|---|
| `--gpu 0,2` | mine only on these GPUs (numbers as shown in the miner log) |
| `RUST_LOG=debug` | more detailed log |

## Going back to another miner

Open **Flight Sheets** and apply your previous flight sheet to the rig with the rocket button. HiveOS stops ChazMiner and starts that miner. ChazMiner stays installed, but it does nothing until a flight sheet uses it again.

## Updating

Change the installation URL in the flight sheet to the link from the newer release and apply it. HiveOS downloads the new version automatically.
