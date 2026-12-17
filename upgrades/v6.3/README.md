# ZIGChain v6.3 Upgrade

Every node moves to `v6.3.0` at the `v6.3` upgrade height, TestNet first, then MainNet. The upgrade adds a Web3Auth group to the recovery lock and ships the Go 1.26.12 security fixes.

| | TestNet (`zig-test-2`) | MainNet (`zigchain-1`) |
|---|---|---|
| Upgrade from | `v6.1.0` | `v6.2.0` or `v6.2.1` |
| Upgrade to | `v6.3.0` | `v6.3.0` |
| Plan name | `v6.3` | `v6.3` |
| Height | **9,178,000** | **14,596,400** |
| Estimated time | Tue 2026-12-15 ~09:00 UTC | Thu 2026-12-17 ~09:00 UTC |
| Proposal | [#132](https://explorer.nodestake.org/zigchain-testnet/gov/132), passed Mon 2026-12-14 12:55 UTC | [#49](https://explorer.nodestake.org/zigchain/gov/49) (expedited), passed Thu 2026-12-17 07:21 UTC |
| Status | upgraded, running `v6.3.0` since 9,178,000 | upgraded, running `v6.3.0` since 14,596,400 |

The height is what counts. The time is an estimate and moves with block times.

**Do not run `v6.3.0` before the upgrade height.** It is consensus-breaking, and its lock applies as soon as it runs.

## Binaries

| Platform | Download | SHA-256 |
|----------|----------|---------|
| `linux-amd64` | [zigchaind-v6.3.0-linux-amd64.tar.gz](https://github.com/ZIGChain/networks/raw/refs/heads/main/binaries/v6.3.0/zigchaind-v6.3.0-linux-amd64.tar.gz) | `555daab34073fa8dd69f1e6b21dbc8458bdd983fe17a27e60d5ef5dcec2ee94e` |
| `darwin-arm64` | [zigchaind-v6.3.0-darwin-arm64.tar.gz](https://github.com/ZIGChain/networks/raw/refs/heads/main/binaries/v6.3.0/zigchaind-v6.3.0-darwin-arm64.tar.gz) | `38ce6e42a523d21b70509455836da8fc7613f5eecee4c286c74eba8ba9782576` |
| `darwin-amd64` | [zigchaind-v6.3.0-darwin-amd64.tar.gz](https://github.com/ZIGChain/networks/raw/refs/heads/main/binaries/v6.3.0/zigchaind-v6.3.0-darwin-amd64.tar.gz) | `51893df5a92ecc1391ae56b6a2c6be05ccc164c55bc7ebec020b603697ec59e1` |

Checksums: [`SHA256SUMS-v6.3.0.txt`](https://github.com/ZIGChain/networks/raw/refs/heads/main/binaries/v6.3.0/SHA256SUMS-v6.3.0.txt). Built from commit `5e92985798d518e00521baa6bf32c840c5e2cf44` (tag `v6.3.0`) with go1.26.12.

## What changes

- **Web3Auth recovery lock.** 34 wallets exposed by the November 2026 compromise of Web3Auth-created Keplr keys are locked from the upgrade height until 2027-12-17 09:00 UTC. They can only move funds to the recovery address `zig1ng0kmvd2rz7mzh9x6227n8mqc43whn58fes0d6`, undelegate and withdraw rewards, with the fee paid by a Web3Auth fee payer.
- The release ships the Go 1.26.12 security fixes.
- No other account is affected. There are no store migrations, and `app.toml` needs no changes. `config.toml` may need one for the restart only, see [`double_sign_check_height`](#double_sign_check_height).

## Upgrade

Snapshot `data/` and keep your current binary before the height.

```bash
sha256sum -c --ignore-missing SHA256SUMS-v6.3.0.txt
tar -xzf zigchaind-v6.3.0-linux-amd64.tar.gz
```

**With Cosmovisor**, stage the binary under the plan name `v6.3` (not `v6.3.0`). Cosmovisor switches to it when the node halts:

```bash
mkdir -p $DAEMON_HOME/cosmovisor/upgrades/v6.3/bin
cp zigchaind-v6.3.0-linux-amd64/zigchaind $DAEMON_HOME/cosmovisor/upgrades/v6.3/bin/
$DAEMON_HOME/cosmovisor/upgrades/v6.3/bin/zigchaind version   # v6.3.0
```

**Without Cosmovisor**, wait until the node halts and logs `UPGRADE "v6.3" NEEDED at height: <height>`, then:

```bash
sudo systemctl stop zigchaind
sudo install -m 0755 ./zigchaind-v6.3.0-linux-amd64/zigchaind $(which zigchaind)
zigchaind version                              # v6.3.0
sudo systemctl start zigchaind
```

Do not set `halt-height`. The node stops on its own at the upgrade height.

### `double_sign_check_height`

If `double_sign_check_height` in `config.toml` is above `0`, set it to `0` before the node restarts on `v6.3.0`. Otherwise the node finds its own signatures on the blocks before the halt and refuses to start. You can restore your value once the chain is producing blocks again.

## Verify

```bash
zigchaind version --long | grep '^commit'      # commit: 5e92985798d518e00521baa6bf32c840c5e2cf44
curl -s localhost:26657/status | jq '.result.sync_info.latest_block_height'
```

Check the commit, not the CometBFT version: it still reports `0.38.26`.

The node logs `Upgrade v6.3 complete` at the upgrade height. It also logs `upgrade height differs from the expected height` (`expected=14595000`) on both networks. The binary carries an earlier planned MainNet height, so that warning is expected and harmless.

At startup the node logs two `recovery lock config` lines. These values must match; if they don't, stop and report it to the team:

| Field | `group=permapod` | `group=web3auth` |
|---|---|---|
| `test_values` | `false` | `false` |
| `list_count` | `14` | `34` |
| `list_sha256` | `faa73709d6804e66f9721c10253060069389beaea63e49e6c1d5ef9eb5b77124` | `bf5841dc2b42b2f0c80420eecb3847b4dc1e5914fea4f70a6ae94199ff44f1f8` |
| `fee_payers_sha256` | `5414c3217be0ad742185c7be3ac6dc81d26c68f0cabe0d7e127e84cf4503f8cb` | `ce80738c2aa9de2cd9afbc743d577f4118d68a9b3d033b77cee776bd01408891` |
| `activates` | TestNet `false`, MainNet `true` | |
| `expiry` | | `2027-12-17T09:00:00Z` |

## Rollback

Not possible after the upgrade height. If the upgrade fails, wait for instructions from the team in the validator channels.
