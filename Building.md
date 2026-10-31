# Build from source

NestLock does not commit the native payloads. The APK build needs four files
from the two source repos:

| File | Source |
|---|---|
| `libghostlock.so` | GhostLock fork |
| `ksud` | BakaSU fork |
| `bakasu-sparrow-targetcfg.ko` | BakaSU fork |
| `sparrow.bin` | BakaSU fork |

The exact versions are pinned by SHA-256 in `payloads/manifest.json`.

## Toolchain

- JDK 21
- Android SDK platform 35, build tools 35.0.0
- For the payload repos: Android NDK `27.3.13750724`, Rust nightly, and
  `cargo-ndk` or a target linker

## Build the payload repos

GhostLock:

```sh
make -C src ghostlock
```

BakaSU:

```sh
cd userspace/ksud
cargo build --target aarch64-linux-android --release
```

The LKM is built with the device's kheaders; see the BakaSU wiki.

## Fetch the pins into NestLock

Point the two variables at directories or release URLs and run:

```sh
GHOSTLOCK_PAYLOAD_URL=... \
BAKASU_PAYLOAD_URL=... \
./payloads/fetch.sh
```

The script copies each file to its destination and refuses to continue unless
the SHA-256 matches the manifest. To check existing files only:

```sh
./payloads/fetch.sh --check
```

If you rebuild a payload, update its hash in `payloads/manifest.json` in the
same change. A mismatch is a build error, not a warning.

## Build

```sh
./gradlew :app:assembleCtsDebug
./gradlew :app:assembleCtsRelease
```

The `cts` flavor uses `com.nestlock.app.cts`, which the vendor allows to start
at boot. The `standard` flavor uses `com.nestlock.app`.

## Release signing

The release build reads `signing.properties` or these environment variables:

| Variable | Meaning |
|---|---|
| `KEYSTORE_FILE` | path to the keystore |
| `KEYSTORE_PASSWORD` | store password |
| `KEY_ALIAS` | key alias |
| `KEY_PASSWORD` | key password |

PKCS#12 is expected. If no keystore is present, the release build falls back to
the debug key. Do not publish that APK.

On CI the workflow expects these repository secrets:

- `SIGNING_KEY` — base64 keystore
- `KEYSTORE_PASSWORD`
- `KEY_ALIAS`
- `KEY_PASSWORD`

and these repository variables:

- `GHOSTLOCK_PAYLOAD_URL`
- `BAKASU_PAYLOAD_URL`

## What is ignored

```gitignore
app/src/main/jniLibs/arm64-v8a/*.so
app/src/main/assets/profiles/*/ksud
app/src/main/assets/profiles/*/*.ko
*.jks  *.keystore  *.p12  *.pfx  signing.properties
```

The three payload binaries must never be committed.
