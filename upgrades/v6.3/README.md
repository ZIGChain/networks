# ZIGChain v6.3 Upgrade

ZIGChain `v6.3.0` through the `v6.3` governance upgrade, on TestNet first and then on MainNet. The upgrade adds a second group to the recovery lock, covering the ZIGChain wallets exposed by the November 2026 compromise of Web3Auth-created Keplr keys. It also ships the Go 1.26.12 security fixes.

The two networks start from different versions: **TestNet (`zig-test-2`) runs `v6.1.0`**, because the `v6.2` swap was MainNet only, and **MainNet (`zigchain-1`) runs `v6.2.0` or `v6.2.1`**. Both go straight to `v6.3.0`.

**Consensus-breaking.** An older node cannot follow the chain past the upgrade height. Install `v6.3.0` only at the upgrade height, never earlier: the Web3Auth lock applies whenever `v6.3.0` runs.

## Coordinates

| Field | Testnet (`zig-test-2`) | Mainnet (`zigchain-1`) |
|-------|------------------------|------------------------|
| Mechanism | governance software upgrade | governance software upgrade |
| Upgrade plan name | `v6.3` | `v6.3` |
| Binary version | `v6.3.0`, from `v6.1.0` | `v6.3.0`, from `v6.2.0` or `v6.2.1` |
| Proposal | **#TBD**, submitted Mon 2026-12-14 | **#TBD**, submitted Tue 2026-12-15 |
| Upgrade height | **9,178,000** (Tue 2026-12-15 ~09:00 UTC) | **14,595,000** (Thu 2026-12-17 ~09:00 UTC) |
| Status | scheduled | scheduled |

> Proposal links are filled in once each proposal is submitted. The **height is authoritative**. Any time given next to it is an estimate from the current block rate and will drift.

## Binaries

| Platform | Download | SHA-256 |
|----------|----------|---------|
| `linux-amd64` | [zigchaind-v6.3.0-linux-amd64.tar.gz](https://github.com/ZIGChain/networks/raw/refs/heads/main/binaries/v6.3.0/zigchaind-v6.3.0-linux-amd64.tar.gz) | `555daab34073fa8dd69f1e6b21dbc8458bdd983fe17a27e60d5ef5dcec2ee94e` |
| `darwin-arm64` | [zigchaind-v6.3.0-darwin-arm64.tar.gz](https://github.com/ZIGChain/networks/raw/refs/heads/main/binaries/v6.3.0/zigchaind-v6.3.0-darwin-arm64.tar.gz) | `38ce6e42a523d21b70509455836da8fc7613f5eecee4c286c74eba8ba9782576` |
| `darwin-amd64` | [zigchaind-v6.3.0-darwin-amd64.tar.gz](https://github.com/ZIGChain/networks/raw/refs/heads/main/binaries/v6.3.0/zigchaind-v6.3.0-darwin-amd64.tar.gz) | `51893df5a92ecc1391ae56b6a2c6be05ccc164c55bc7ebec020b603697ec59e1` |

Full checksums: [`SHA256SUMS-v6.3.0.txt`](https://github.com/ZIGChain/networks/raw/refs/heads/main/binaries/v6.3.0/SHA256SUMS-v6.3.0.txt). Built from commit `5e92985798d518e00521baa6bf32c840c5e2cf44` (tag `v6.3.0`) with go1.26.12. Every dependency resolves from its public tag: `cosmos/evm` v0.6.6, `wasmd` v0.60.11, `wasmvm` v2.3.7, Cosmos SDK v0.53.9 and CometBFT v0.38.27.

This release ships **macOS binaries again** (`darwin-arm64`, `darwin-amd64`), alongside `linux-amd64`. `v6.1.0` and `v6.2.0` shipped Linux binaries only.

## What changes

- **Web3Auth recovery lock.** The recovery lock becomes one lock with two groups. The new Web3Auth group locks 34 wallets from the upgrade height until 2027-12-17 09:00 UTC, on both networks.
- A locked Web3Auth wallet may only send to the Web3Auth recovery address `zig1ng0kmvd2rz7mzh9x6227n8mqc43whn58fes0d6`, undelegate, cancel an unbonding, withdraw rewards, and set its withdraw address to itself or to the recovery address. Each of these must be in a transaction it signs, with the fee paid by one of the two Web3Auth fee payers (`zig1mhwea2pnk7td6pt44fwl2r8vx4nhm2dcqmz2en` or `zig1m0rl5rjq8djmzm9heqzhwlxd8l7aj4v3d2n20f`). Everything else is refused. A transaction may not involve wallets of both groups, and one group's fee payer cannot pay for the other group.
- **PermaPod group.** On MainNet its behaviour, list and fork height are unchanged from `v6.2.0`. On TestNet it is compiled in but never activates (`activates=false`), as in `v6.2.0`.
- **At the upgrade height** the handler resets the withdraw address of every Web3Auth wallet to the wallet itself. It also makes the Web3Auth recovery address and fee payers plain accounts, converting any vesting account created at those addresses.
- **Go 1.26.12** fixes GO-2026-6859, a crash any client can trigger in the node's HTTP/1 servers (CometBFT RPC, REST, EVM JSON-RPC), along with the 2026-12-08 `net/http`, `mime` and `mime/multipart` security fixes.
- **Dependency updates** (OpenTelemetry v1.47.0, `klauspost/compress` v1.20.2, `golang.org/x/net` v0.64.0, `go-jose` v4.1.6) clear advisories in code `zigchaind` rarely or never reaches.
- Every other account is unaffected. There are no store migrations, and `app.toml` and `config.toml` need no changes.

The `v6.2.1` changes come along on both networks. `debug_trace*` accepts go-ethereum's named tracers (`callTracer` and others) again, and stored CosmWasm contracts recompile the first time they run, so their first calls after the upgrade are slower.

## Upgrade through governance

The proposal schedules the `v6.3` plan at a height. This is a coded upgrade, so **do not set `halt-height`**: the running binary stops on its own at the upgrade height.

### 1. Vote

```bash
# TestNet
zigchaind tx gov vote <proposal-id> yes --from <your-key> \
  --chain-id zig-test-2 --node https://public-zigchain-testnet-rpc.numia.xyz \
  --gas auto --gas-adjustment 1.5 --gas-prices 2500000000azig

# MainNet
zigchaind tx gov vote <proposal-id> yes --from <your-key> \
  --chain-id zigchain-1 --node https://public-zigchain-rpc.numia.xyz \
  --gas auto --gas-adjustment 1.5 --gas-prices 2500000000azig
```

### 2. Stage the binary

```bash
sha256sum -c --ignore-missing SHA256SUMS-v6.3.0.txt
tar -xzf zigchaind-v6.3.0-linux-amd64.tar.gz
```

- **Cosmovisor:** place it at `$DAEMON_HOME/cosmovisor/upgrades/v6.3/bin/zigchaind`. The folder name must be `v6.3`, the plan name, exactly.

  ```bash
  mkdir -p $DAEMON_HOME/cosmovisor/upgrades/v6.3/bin
  cp zigchaind-v6.3.0-linux-amd64/zigchaind $DAEMON_HOME/cosmovisor/upgrades/v6.3/bin/
  $DAEMON_HOME/cosmovisor/upgrades/v6.3/bin/zigchaind version   # expect: v6.3.0
  ```

- **Manual:** keep it staged next to your current binary. Do not replace anything yet.

Keep a snapshot of `data/` and your current binary (`v6.1.0` on TestNet, `v6.2.x` on MainNet) before the height.

### 3. At the upgrade height

Your node logs `UPGRADE "v6.3" NEEDED at height: <height>` (9178000 on TestNet, 14595000 on MainNet) and stops. Cosmovisor swaps the binary and restarts it.

Manually, from the extracted `zigchaind-v6.3.0-linux-amd64/` folder:

```bash
sudo systemctl stop zigchaind
sudo install -m 0755 ./zigchaind $(which zigchaind)
zigchaind version                              # expect: v6.3.0
sudo systemctl start zigchaind
```

If you start `v6.3.0` before the upgrade height, it stops with `BINARY UPDATED BEFORE TRIGGER`. Switch back to your previous binary until the halt.

## Verify after the upgrade

The node logs `Upgrade v6.3 complete` in the upgrade block.

On TestNet the upgrade block also logs this warning. It is expected, because the Web3Auth group records the MainNet height:

```
v6.3: upgrade height differs from the expected height height=9178000 expected=14595000
```

At every startup the node logs one `recovery lock config` line per group. The fields below must match exactly. A different value means a different binary: stop and report it to the team.

**TestNet (`zig-test-2`):**

```
recovery lock config group=permapod mode=release test_values=false chain_id=zig-test-2
  fork_height=0 activates=false frozen_contracts=0
  recovery_address=zig1czjthle62j7uqc7qpx5qrwcd5ydevyp0d9zpqm
  fee_payers=1 fee_payers_sha256=5414c3217be0ad742185c7be3ac6dc81d26c68f0cabe0d7e127e84cf4503f8cb
  list_count=14 list_sha256=faa73709d6804e66f9721c10253060069389beaea63e49e6c1d5ef9eb5b77124

recovery lock config group=web3auth mode=release test_values=false chain_id=zig-test-2
  activation="v6.3 upgrade height" expected_upgrade_height=14595000 expiry=2027-12-17T09:00:00Z
  recovery_address=zig1ng0kmvd2rz7mzh9x6227n8mqc43whn58fes0d6
  fee_payers=2 fee_payers_sha256=ce80738c2aa9de2cd9afbc743d577f4118d68a9b3d033b77cee776bd01408891
  list_count=34 list_sha256=bf5841dc2b42b2f0c80420eecb3847b4dc1e5914fea4f70a6ae94199ff44f1f8
```

**MainNet (`zigchain-1`):** the same values, except `chain_id=zigchain-1` on both lines and, on the PermaPod line, `fork_height=14198859 activates=true`.

Then check the commit and that blocks advance:

```bash
zigchaind version --long | grep '^commit'      # commit: 5e92985798d518e00521baa6bf32c840c5e2cf44
curl -s localhost:26657/status | jq '.result.sync_info.latest_block_height'
```

CometBFT still reports itself as `0.38.26`, so check the commit rather than the CometBFT version.

## Rollback

**Not possible after the upgrade height.** A `v6.1.0` or `v6.2.x` node cannot process the upgrade block. If the upgrade fails, wait for instructions from the team in the validator channels. Do not use `--unsafe-skip-upgrades` on your own: that forks your node off the network.
