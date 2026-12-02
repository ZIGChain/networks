# ZIGChain v6.2 Upgrade

**Coordinated binary swap on MainNet, with no governance proposal.** MainNet (`zigchain-1`) halted after block 14,198,858 following the PermaPod v2 exploit of 2026-11-30. Every validator restarts on `v6.2.0`, which applies the recovery lock from block 14,198,859.

**Consensus-breaking.** A `v6.1.0` node cannot follow the chain from block 14,198,859. There is no state migration, and blocks up to 14,198,858 replay unchanged.

> **MainNet only.** TestNet (`zig-test-2`) stays on `v6.1.0`. There is nothing to do on TestNet.

## Coordinates

| Field | Mainnet (`zigchain-1`) |
|-------|------------------------|
| Mechanism | coordinated binary swap, no proposal |
| Binary version | `v6.2.0`, from `v6.1.0` |
| Last block on `v6.1.0` | **14,198,858** |
| First block on `v6.2.0` | **14,198,859**, the recovery lock applies from this block |
| Restart time | announced by the team in the validator channels |

## Binaries

| Platform | Download | SHA-256 |
|----------|----------|---------|
| `linux-amd64` | [zigchaind-v6.2.0-linux-amd64.tar.gz](https://github.com/ZIGChain/networks/raw/refs/heads/main/binaries/v6.2.0/zigchaind-v6.2.0-linux-amd64.tar.gz) | `5bd7d2507e36be781e42415e94981dd935938c3ad5558742db31703a774a4406` |

Full checksums: [`SHA256SUMS-v6.2.0.txt`](https://github.com/ZIGChain/networks/raw/refs/heads/main/binaries/v6.2.0/SHA256SUMS-v6.2.0.txt). Built from commit `00c42030b6aa1585359916f3bc99008fb8be49a4` with go1.26.10. Like `v6.1.0`, it is built with the Cosmos Labs security releases, so its dependency list shows `cosmos/evm`, `wasmd`, `wasmvm`, `cosmos-sdk` and `cometbft` as replaced.

This release ships **Linux binaries only**, as `v6.1.0` did.

## What changes

14 accounts are recovery-locked. A locked account can only send coins to the recovery address `zig1czjthle62j7uqc7qpx5qrwcd5ydevyp0d9zpqm`, in a transaction whose fee is paid by `zig1l9pfysxt0qdup6f97xfrygf2ueygm7epwfs359`. Every other account is unaffected. `app.toml` needs no changes, and `config.toml` needs one for this restart only, see below.

## Swap the binary

```bash
sha256sum -c --ignore-missing SHA256SUMS-v6.2.0.txt
tar -xzf zigchaind-v6.2.0-linux-amd64.tar.gz
```

From the extracted `zigchaind-v6.2.0-linux-amd64/` folder:

```bash
sudo systemctl stop zigchaind                  # if it is still running
pgrep -a zigchaind                             # must print nothing
```

A halted `v6.1.0` can ignore `SIGTERM` and keep holding the database lock, and then `v6.2.0` fails to start. If `pgrep` still lists a `zigchaind` process, `kill -9` it. The last committed block is 14,198,858, so this loses nothing.

```bash
sudo install -m 0755 ./zigchaind $(which zigchaind)
zigchaind version                              # expect: v6.2.0
```

If `double_sign_check_height` in `config.toml` is above `0`, set it to `0` for this restart. Otherwise the node finds its own signatures on the blocks before the halt and refuses to start. You can restore your value once the chain is producing blocks again.

If you set `halt-height` (in `app.toml` or with `--halt-height`) to stop at the halt, set it back to `0` before you start, or the node stops again immediately.

**Cosmovisor:** there is no upgrade plan for this swap, so cosmovisor does not switch binaries by itself. Either replace the binary that `$DAEMON_HOME/cosmovisor/current/bin/zigchaind` points to, or stop cosmovisor and run `v6.2.0` directly.

Keep a snapshot of `data/` and your `v6.1.0` binary before you start.

```bash
sudo systemctl start zigchaind
```

## Verify after restart

At startup each node logs one `recovery lock config` line. On `zigchain-1` it must show:

```
mode=release test_values=false chain_id=zigchain-1 fork_height=14198859 activates=true
list_count=14 list_sha256=faa73709d6804e66f9721c10253060069389beaea63e49e6c1d5ef9eb5b77124
```

A different value means a different binary. Stop and report it to the team.

```bash
zigchaind version --long | grep '^commit'      # commit: 00c42030b6aa1585359916f3bc99008fb8be49a4
curl -s localhost:26657/status | jq '.result.sync_info.latest_block_height'
```

CometBFT still reports itself as `0.38.26`, so check the commit rather than the CometBFT version. Confirm your node is signing and blocks are advancing once enough voting power is back.

## Rollback

**Not possible from block 14,198,859.** From that block `v6.1.0` computes a different state than the network. Before the chain resumes, going back to `v6.1.0` is harmless, but that node cannot rejoin. Report any start-up problem to the team instead.
