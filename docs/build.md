# Build, run and configure

Everything here uses the Cartesi CLI, `cartesi-machine` and `jq`. There are no helper scripts.

## Prerequisites

| tool | version | used for |
|---|---|---|
| Docker with `linux/riscv64` emulation (`docker/setup-qemu-action` on CI, `binfmt` locally) | any recent | `cartesi build` builds the drives from the `Dockerfile` |
| Cartesi CLI | `2.0.0-beta.1` (`npm i -g @cartesi/cli@2.0.0-beta.1`, SDK `0.12.0-beta.1`) | build, hash, run, send, deposit, address-book |
| `cartesi-machine` + kernel, `xgenext2fs`, `mksquashfs` | emulator `0.23.0`, `linux-6.5.13-ctsi-2-v0.21.0` at `/usr/share/cartesi-machine/images/linux.bin`, xgenext2fs `1.5.6`, squashfs-tools | `cartesi build` (the CLI runs the host tools when they are installed and needs `cartesi-machine ^0.23.0`; 0.23 refuses machines stored by 0.22 (marchid 23, config archive 9); it falls back to the SDK image only for a tool that is missing), `tests/machine` and manual snapshot work |
| Foundry `cast` | `1.4.x` | encoding inputs ([inputs.md](inputs.md)) and the tests |
| `jq` | any | the accounts-drive index check below |

## Build the template

```sh
cartesi build            # root.ext2 + app.sqfs from the Dockerfile, then boots and stores .cartesi/image
cartesi hash             # template hash
```

`cartesi.toml` declares the state as one 64 MiB NVRAM (`[nvrams.state]`, `/dev/uio0`: a UIO
range with no page cache and no filesystem), so a plain `cartesi build` produces a template that
already contains the state range. The emulator places NVRAMs after the last flash drive, each
aligned to its own length: with the current root and app drives `state` lands at `0x8c000000`
(the sequencer variant adds the 4 KiB `config` range at `0x90000000`, [sequencer.md](sequencer.md)).

Template hashes with the pinned stack (`cartesi build`, CLI 2.0.0-beta.1, host emulator `0.23.0`
and kernel `6.5.13-ctsi-2`, Alpine 3.24.4 with guest tools 0.18.1, libcma alpha.11, state layout version 1 with the meta page and nonce
table): see the end of this page. The CLI quotes the `[machine.env]` exports in the machine's init
script, so a hand-booted machine hashes differently; `cartesi build` is the reference.

The kernel is part of the hash, and the SDK `0.12.0-beta.1` image carries another one
(`6.18.56-ctsi-1`, a cartesi/linux release, not machine-linux-image). A machine without a host
`cartesi-machine` builds through that image and gets other hashes; the application runs on both
kernels (the sequencer machine tests pass on each). Install the pinned emulator and kernel to
reproduce the hashes below.

The hashes do not depend on the day of the build. The `Dockerfile` pins both base images by digest
and, by exact version, every apk package that lands in the root drive (guest tools, `libgcc`,
`libstdc++`) or shapes the static binaries (gcc, g++, libstdc++-dev, binutils, musl-dev,
fortify-headers), and the root drive keeps no apk index cache, no `apk.log` and no password-change
day for `dapp`; `cartesi build` already zeroes the filesystem timestamps. Alpine keeps only the
latest revision of each package, so a superseded pin makes `apk add` fail with "unable to select
packages": bump the `*_VERSION` argument, rebuild, and record the new hashes here (a security
update in one of those packages is a new template). To check a pin set, resolve it in the pinned
base image:

```sh
podman run --rm --platform linux/riscv64 docker.io/riscv64/alpine@<digest> \
  sh -c 'apk add --no-cache --simulate alpine-sdk' | grep -E 'gcc|binutils|musl-dev|fortify'
```

### The accounts drive and the withdrawal config

`[nvrams.state]` is marked `accounts_drive = true` with `accounts_drive_size = "4Mi"` (2^17
accounts of 32 bytes at the beginning of the 64 MiB range), and `[withdrawal]` carries only the
guardian and the withdrawal output builder. After booting, `cartesi build` reads the range's start
from the stored machine and prints the config it derived (`log2_leaves_per_account = 0`,
`log2_max_num_of_accounts = 17`, `accounts_drive_start_index` = start / 2^22) together with the
`--withdrawal-config` JSON; it fails when the start is not a multiple of the accounts-drive size.
The index depends on the drive sizes; today it is 560:

```sh
start=$(jq -r '(.config // .).nvram[] | select(.label == "state") | .start' .cartesi/image/config.json)
echo $((start >> 22))                     # 560, the accounts_drive_start_index `cartesi build` prints
```

CI runs this check; `docs/sequencer-kit.md` and the tests quote the same value.

## Run on the devnet

```sh
cartesi run --epoch-length 10 --claim-staging-period 0      # anvil + node (Docker compose)
```

`cartesi run`/`cartesi deploy` pass the derived withdrawal config to `cartesi-rollups-cli deploy application
--withdrawal-config` (guardian = anvil account 0, `2^17` accounts of one 32-byte leaf,
`TestUsdWithdrawalOutputBuilder`). For another chain edit the `[machine.env]` addresses, the builder
and the guardian.

## Addresses

Devnet defaults are the rollups-contracts `v3.0.0-beta.1` devnet deployment (the release's anvil
dump, `deployments/31337/*.txt`; the SDK 0.12.0-beta.1 devnet has the same contracts). The ledger
token defaults to **TestUsdc** `0xdCA18148a57e1A3891114a418aF219e7cB6e321e` (what the USD withdrawal
builder pays out). The CLI devnet also ships TestToken; check the running devnet's address book
(`cartesi address-book`) before depositing. `QA_SAFE_ERC20_TRANSFER` is not in the address book: read it from the builder,

```sh
cast call $BUILDER 'buildWithdrawalOutput(address,bytes)(bytes)' $APP 0x<32-byte account>
```

and decode the delegate-call voucher's destination, or pass it explicitly in the input.

| env (`[machine.env]`) | default | meaning |
|---|---|---|
| `QA_TOKEN` | TestUsdc | the ERC-20 whose balances are the accounts drive; pinned in the state at genesis (the sequencer variant takes it from the `config` range) |
| `QA_ETHER_PORTAL`, `QA_ERC20_PORTAL`, `QA_ERC721_PORTAL`, `QA_ERC1155_SINGLE_PORTAL`, `QA_ERC1155_BATCH_PORTAL` | beta.1 devnet | deposit senders |
| `QA_SAFE_ERC20_TRANSFER` | 0 | default `withdrawErc20Safe` destination |
| `QA_DEPOSIT_POLICY` | 0 | 0 credit all, 1 reject non-token deposits, 2 reject all |
| `QA_LOG` | 1 | stderr logging |
| `QA_STATE_DEVICE` | `/dev/uio0` (argv[1] wins) | the state range: accounts drive, both ledgers, meta page, nonce table |
| `QA_SINGLE_ACCOUNTS`, `QA_REGION_A_LENGTH`, `QA_REGION_B_LENGTH`, `QA_REGION_C_LENGTH`, `QA_MULTI_ACCOUNTS`, `QA_MULTI_ASSETS`, `QA_MULTI_BALANCES` | 2^17, 32 MiB, 28 MiB, 4 MiB, 8192, 64, 65536 | state layout (changing them changes the accounts drive and the dump size) |
| `QA_ENGINE_WORKDIR` | `$TMPDIR` or `/tmp` | host only: where the sequencer's engine keeps its private copy of a dump |

## Host build and tests

```sh
make deps            # clones machine-guest-tools v0.18.1 + machine-asset-tools v0.1.0-alpha.11, builds libcmt mock + libcma
make host-test       # unit tests (selectors vs cast, ABI, ledger routing, engine flows, meta page, nonces, fees, the C seam) + mock-rollup e2e (needs cast)
pytest tests/machine -v     # drives .cartesi/image with the host cartesi-machine, one input per process (needs cast)
```

The sequencer variant's host binary, fold tests, image, cycle-0 image and end-to-end test are in
[sequencer.md](sequencer.md) (`make seq-deps seq-host seq-test seq-image seq-cycle0`).

## Release artifacts (CI)

`.github/workflows/build-and-release.yml`: `host-tests` runs `make deps seq-deps`, `make host-test`
and `make seq-host seq-test seq-guest-lib` with g++-14 and Rust 1.99.0, and packages
`qa-tester-sequencer-linux-amd64.tar.gz` (the host sequencer + `qa-tester-genesis`);
`build-and-test` installs emulator `0.23.0`, the `6.5.13-ctsi-2` kernel (machine-linux-image `v0.21.0`), xgenext2fs/mksquashfs, Foundry,
Rust and the Cartesi CLI, runs `cartesi build`, `cartesi hash`, the index check above and the
classic machine tests, archives `qa-tester-snapshot.tar.gz` + `qa-tester-app.sqfs`, then builds the
sequencer variant (`make seq-image`, the range checks, `make seq-cycle0` and the hash-equality
check, its machine tests and the end-to-end test) and archives `qa-tester-seq-genesis-devnet.tar.gz`,
`qa-tester-seq-cycle0.tar.gz`, `qa-tester-seq-app.sqfs` and the devnet kit
`qa-tester-seq-devnet-linux-x86_64.tar.gz` (`make seq-kit`, [sequencer-kit.md](sequencer-kit.md));
`release` attaches everything (with sha256 files) to a GitHub pre-release on `v*` tags; the
workflow also runs on `workflow_dispatch`, with the artifacts kept for 30 days. Versions are repository variables
(`EMULATOR_VERSION`, `MACHINE_LINUX_VERSION`, `KERNEL_VERSION`, `XGENEXT2_VERSION`,
`CARTESI_CLI_VERSION`, `FOUNDRY_VERSION`, `RUST_VERSION`).

## Template hashes

| variant | built | hash |
|---|---|---|
| classic (`cartesi build`) | 2026-12-04 | `0x3a25044c29fac75b6eec8495c8a59feee7a8da08976111e3bb4accd55352c0a5` |
| sequencer (`cartesi build -c cartesi-seq.toml`, devnet submitter + TestUsdc in the `config` range; the cycle-0 image boots to the same hash) | 2026-12-04 | `0x747cf916367e7ea6f82e3b566bb6054aa470a0e88ec248d3841e172153f033cb` |

Every earlier hash is obsolete: emulator 0.23 refuses machines stored by 0.22, and builds before
2026-12-04 left date-dependent files in the root drive (see "Build the template").
