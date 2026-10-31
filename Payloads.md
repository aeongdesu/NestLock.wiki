# Payloads

The exploit binary, the kernel module, and ksud are not in this repository.
They are released by the source repos and pinned here by hash.

## Where each file comes from

| File | Source | Notes |
|---|---|---|
| `libghostlock.so` | GhostLock fork | Built with `make -C src ghostlock` |
| `ksud` | BakaSU fork | Must include `--run-stages` |
| `bakasu-sparrow-targetcfg.ko` | BakaSU fork | Kernel-specific; vermagic must match `uname -r` |
| `sparrow.bin` | BakaSU fork | GLK1 profile; small, kept in the repo |

## Pins

`payloads/manifest.json` lists every fetched file with its SHA-256 and
destination.

```sh
./payloads/fetch.sh --check
```

prints `ok` for each match and exits non-zero on any mismatch.

## Fetching

```sh
GHOSTLOCK_PAYLOAD_URL=https://github.com/aeongdesu/ghostlock-app_sparrow/releases/download/<tag> \
BAKASU_PAYLOAD_URL=https://github.com/aeongdesu/BakaSU_sparrow/releases/download/<tag> \
./payloads/fetch.sh
```

A local directory or `file://` URL also works.

CI passes the current tags:

| Source | Tag |
|---|---|
| GhostLock fork | `pre-release` |
| BakaSU fork | `latest` (default) |

Both are overridable with repo variables of the same name.

BakaSU publishes `sparrow-<commit>` tags, so `latest` always resolves to the
newest build and the URL never needs editing.

The GhostLock tag is named `pre-release` but is published as a normal release,
so both `latest` and the explicit tag resolve.

## Updating a payload

1. Build and test the new payload in its source repo.
2. Publish it as a release asset under a new tag.
3. Update the SHA-256 in `payloads/manifest.json`.
4. Point `BAKASU_PAYLOAD_URL`/`GHOSTLOCK_PAYLOAD_URL` at the new tag.
5. Run `./payloads/fetch.sh --check`.
6. Cold-boot test NestLock.

Never update the manifest without testing the matching LKM. A mismatched
module is a kernel-panic risk, not a version warning.

## Why not fetch at boot

Boot is the worst time to depend on the network: the device may be offline,
GitHub may be unreachable, and a failed download would count as a failed root
attempt. The fetch happens at build time. The APK is then self-contained.

The native binary also cannot be replaced at runtime: NestLock executes it from
the APK's native library directory, and Android blocks exec from app data for
this target SDK. Only `ksud` and the LKM could be swapped in app storage, and
doing so without signature checks would turn boot into a remote-root path.
