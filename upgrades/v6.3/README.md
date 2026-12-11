# ZIGChain v6.3 Upgrade

**Governance software upgrade on MainNet.** MainNet (`zigchain-1`) halts at the `v6.3` upgrade height, and every validator restarts on `v6.3.0`. The upgrade adds a second group to the recovery lock, covering the ZIGChain wallets exposed by the November 2026 compromise of Web3Auth-created Keplr keys.

**Consensus-breaking.** A `v6.2.x` node cannot follow the chain past the upgrade height. Install `v6.3.0` only at the upgrade height, never earlier: the Web3Auth lock applies whenever `v6.3.0` runs.

> **MainNet only.** TestNet (`zig-test-2`) is not part of this upgrade.

## Coordinates

| Field | Mainnet (`zigchain-1`) |
|-------|------------------------|
| Mechanism | governance software upgrade, proposal **#TBD** |
| Upgrade plan name | `v6.3` |
| Binary version | `v6.3.0`, from `v6.2.0` or `v6.2.1` |
| Upgrade height | **14,595,000** |
| Estimated time | 2026-12-17 09:00 UTC, which moves with block times |

## Binaries

| Platform | Download | SHA-256 |
|----------|----------|---------|
| `linux-amd64` | [zigchaind-v6.3.0-linux-amd64.tar.gz](https://github.com/ZIGChain/networks/raw/refs/heads/main/binaries/v6.3.0/zigchaind-v6.3.0-linux-amd64.tar.gz) | `555daab34073fa8dd69f1e6b21dbc8458bdd983fe17a27e60d5ef5dcec2ee94e` |
| `darwin-arm64` | [zigchaind-v6.3.0-darwin-arm64.tar.gz](https://github.com/ZIGChain/networks/raw/refs/heads/main/binaries/v6.3.0/zigchaind-v6.3.0-darwin-arm64.tar.gz) | `38ce6e42a523d21b70509455836da8fc7613f5eecee4c286c74eba8ba9782576` |
| `darwin-amd64` | [zigchaind-v6.3.0-darwin-amd64.tar.gz](https://github.com/ZIGChain/networks/raw/refs/heads/main/binaries/v6.3.0/zigchaind-v6.3.0-darwin-amd64.tar.gz) | `51893df5a92ecc1391ae56b6a2c6be05ccc164c55bc7ebec020b603697ec59e1` |

Full checksums: [`SHA256SUMS-v6.3.0.txt`](https://github.com/ZIGChain/networks/raw/refs/heads/main/binaries/v6.3.0/SHA256SUMS-v6.3.0.txt). Built from commit `5e92985798d518e00521baa6bf32c840c5e2cf44` (tag `v6.3.0`) with go1.26.12. Every dependency resolves from its public tag: `cosmos/evm` v0.6.6, `wasmd` v0.60.11, `wasmvm` v2.3.7, Cosmos SDK v0.53.9 and CometBFT v0.38.27.

This release ships **macOS binaries again** (`darwin-arm64`, `darwin-amd64`), alongside `linux-amd64`. `v6.1.0` and `v6.2.0` shipped Linux binaries only.

## What changes

- **Web3Auth recovery lock.** The recovery lock becomes one lock with two groups. The PermaPod group from `v6.2.0` is unchanged. The new Web3Auth group locks 34 wallets until 2027-12-17 09:00 UTC.
- A locked Web3Auth wallet may only send to the Web3Auth recovery address `zig1ng0kmvd2rz7mzh9x6227n8mqc43whn58fes0d6`, undelegate, cancel an unbonding, withdraw rewards, and set its withdraw address to itself or to the recovery address. Each of these must be in a transaction it signs, with the fee paid by one of the two Web3Auth fee payers (`zig1mhwea2pnk7td6pt44fwl2r8vx4nhm2dcqmz2en` or `zig1m0rl5rjq8djmzm9heqzhwlxd8l7aj4v3d2n20f`). Everything else is refused. A transaction may not involve wallets of both groups, and one group's fee payer cannot pay for the other group.
- **At the upgrade height** the handler resets the withdraw address of every Web3Auth wallet to the wallet itself. It also makes the Web3Auth recovery address and fee payers plain accounts, converting any vesting account created at those addresses.
- **Go 1.26.12** fixes GO-2026-6859, a crash any client can trigger in the node's HTTP/1 servers (CometBFT RPC, REST, EVM JSON-RPC), along with the 2026-12-08 Go security fixes.
- Every other account is unaffected. There are no store migrations, and `app.toml` and `config.toml` need no changes.

Coming from `v6.2.0`, you also get the `v6.2.1` changes: stored CosmWasm contracts recompile the first time they run, so their first calls are slower, and `debug_trace*` accepts go-ethereum's named tracers (`callTracer` and others) again. See the [changelog](https://github.com/ZIGChain/zigchain/blob/main/CHANGELOG.md).

## Upgrade with Cosmovisor

Put the binary in place before the upgrade height. Cosmovisor switches to it when the chain halts.

```bash
sha256sum -c --ignore-missing SHA256SUMS-v6.3.0.txt
tar -xzf zigchaind-v6.3.0-linux-amd64.tar.gz

mkdir -p $DAEMON_HOME/cosmovisor/upgrades/v6.3/bin
cp zigchaind-v6.3.0-linux-amd64/zigchaind $DAEMON_HOME/cosmovisor/upgrades/v6.3/bin/
$DAEMON_HOME/cosmovisor/upgrades/v6.3/bin/zigchaind version   # expect: v6.3.0
```

The folder name must be `v6.3`, the plan name, exactly.

## Upgrade manually

Wait until the node halts at height 14,595,000 and logs `UPGRADE "v6.3" NEEDED at height: 14595000`. Then:

```bash
sudo systemctl stop zigchaind
sudo install -m 0755 ./zigchaind-v6.3.0-linux-amd64/zigchaind $(which zigchaind)
zigchaind version                              # expect: v6.3.0
sudo systemctl start zigchaind
```

If you start `v6.3.0` before the upgrade height, it stops with `BINARY UPDATED BEFORE TRIGGER`. Switch back to `v6.2.x` until the halt.

Keep a snapshot of `data/` and your `v6.2.x` binary before you start.

## Verify after the upgrade

The node logs `Upgrade v6.3 complete` in the upgrade block. At every startup it logs one `recovery lock config` line per group. On `zigchain-1` they must show:

```
group=permapod mode=release test_values=false chain_id=zigchain-1 fork_height=14198859 activates=true
  recovery_address=zig1czjthle62j7uqc7qpx5qrwcd5ydevyp0d9zpqm fee_payers=1
  list_count=14 list_sha256=faa73709d6804e66f9721c10253060069389beaea63e49e6c1d5ef9eb5b77124

group=web3auth mode=release test_values=false chain_id=zigchain-1 expected_upgrade_height=14595000
  expiry=2027-12-17T09:00:00Z recovery_address=zig1ng0kmvd2rz7mzh9x6227n8mqc43whn58fes0d6
  fee_payers=2 fee_payers_sha256=ce80738c2aa9de2cd9afbc743d577f4118d68a9b3d033b77cee776bd01408891
  list_count=34 list_sha256=bf5841dc2b42b2f0c80420eecb3847b4dc1e5914fea4f70a6ae94199ff44f1f8
```

A different value means a different binary. Stop and report it to the team.

```bash
zigchaind version --long | grep '^commit'      # commit: 5e92985798d518e00521baa6bf32c840c5e2cf44
curl -s localhost:26657/status | jq '.result.sync_info.latest_block_height'
```

CometBFT still reports itself as `0.38.26`, so check the commit rather than the CometBFT version.

## Rollback

**Not possible after height 14,595,000.** A `v6.2.x` node cannot process the upgrade block. If the upgrade fails, wait for instructions from the team in the validator channels.
