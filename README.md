## 👋 Welcome to android 🚀

Debian-based Android build toolchain image. It is the shared build image
(`casjaysdev/android`) consumed by every CasjaysDev Android app project — see
[APPLICATION.md](https://github.com/claudemgr/android) for the project template
that builds against it. Nothing app-specific (no baked `build.gradle`
dependencies, no project source) lives in this image; only the toolchain that
is identical across projects does.

### What's included

| Component | Version | Notes |
|---|---|---|
| Base OS | `casjaysdev/debian` | via `ENV_PULL_URL` |
| Shell and config tooling | `bash`, `shfmt`, `shellcheck`, `actionlint`, `jq`, `yq` | actionlint resolves the latest GitHub release at build time and verifies its release checksum |
| Markdown linting | `markdownlint-cli2` | latest release compatible with installed Node; fallbacks are `0.22.1` for Node 20 and `0.17.0` for Node 18 |
| JDK | 17 (Temurin) | installed from the Adoptium apt repo, `JAVA_HOME=/opt/jdk-17` |
| Android SDK cmdline-tools | amd64: `17093898`; arm64: `15859902` | `$ANDROID_SDK_ROOT/cmdline-tools/latest` |
| Android platforms | `android-34`, `android-35`, `android-36`, `android-37.0`, `android-37.2` | SDK package IDs installed via `sdkmanager`; API 37 extensions 22 and 24 |
| Android build-tools | `37.0.0` | latest stable `sdkmanager` package |
| Android NDK | `30.0.16248370` (r30) | via `sdkmanager` on amd64; checksum-verified community host build on arm64 |
| CMake | `4.5.2` | official GitHub release binaries for amd64 and arm64, SHA-256 verified |
| Gradle | `9.9.4` | wrapper distribution pre-warmed into `$GRADLE_USER_HOME` (hashed dist dir, `.ok` marker) so `./gradlew` never re-downloads it; also linked as `/usr/local/bin/gradle` |
| Kotlin compiler | `kotlinc` `2.5.0` | official JetBrains release zip in `/opt/kotlinc`, SHA-256 verified |
| ktlint | latest GitHub release at build time | native amd64 binary or cross-platform ARM64 release executable, SHA-256 verified |
| detekt CLI | `detekt` `1.23.8` | standalone jar in `/opt/detekt`, SHA-256 verified |
| GitHub CLI | `gh` | from the official apt repo, for release/CI steps that shell out to `gh` |
| GitLab CLI | `glab` `1.141.0` | official release tarball, SHA-256 verified |
| Gitea CLI | `tea` `0.16.0` | official release binary, SHA-256 verified |

Google ships no Linux arm64 host binaries for the NDK, build-tools or
platform-tools. The `linux/arm64` image uses checksum-verified community builds
(`lzhiyong/android-sdk-tools` 37.0.0 and
`kaspersigi/android-ndk-r30-linux-aarch64` v1.0.1). CMake uses the same official
GitHub release binary on both architectures.

`ANDROID_HOME` / `ANDROID_SDK_ROOT` default to `/opt/android-sdk`.
`GRADLE_USER_HOME` defaults to `/root/.gradle`. All of the above are
overridable at build time via `--build-arg` (see `Dockerfile` for the full
`ARG` list and defaults: `ANDROID_CMDLINE_TOOLS_VERSION`,
`ANDROID_CMDLINE_TOOLS_ARM64_VERSION`,
`ANDROID_PLATFORM_VERSIONS`, `ANDROID_BUILD_TOOLS_VERSION`,
`ANDROID_NDK_VERSION`, `ANDROID_CMAKE_VERSION`, `GRADLE_VERSION`, `GLAB_VERSION`, `TEA_VERSION`, `KOTLIN_VERSION`).

### How it's built

- `PACK_LIST` (wired from `ENV_PACKAGES` in `.env.scripts`) installs
  `wget unzip git curl gnupg xz-utils bash shfmt shellcheck jq yq nodejs npm` from the base distro's own repos: the fetch and
  unpack tools plus the shell tooling. `ca-certificates` is already
  installed by the base template before `PACK_LIST` runs.
- `rootfs/root/docker/setup/02-packages.sh` adds the Adoptium Temurin and
  GitHub CLI apt repositories (both need a keyring + `sources.list.d` entry
  that `pkmgr install` alone can't set up) and then installs
  `temurin-17-jdk` and `gh` through `pkmgr install`, same as any other
  package-manager install.
- `rootfs/root/docker/setup/05-custom.sh` downloads and unpacks the Android
  SDK cmdline-tools, accepts the SDK licenses, installs the pinned
  platforms/build-tools/cmake/NDK via `sdkmanager`, and pre-warms the Gradle
  wrapper distribution zip so the wrapper never fetches it at build time.
- No project `build.gradle`/dependency pre-warm is baked in here — that step
  is project-specific and belongs in each app's own CI, not in the shared
  base image.

## Install my system scripts

```shell
 sudo bash -c "$(curl -q -LSsf "https://github.com/systemmgr/installer/raw/main/install.sh")"
 sudo systemmgr --config && sudo systemmgr install scripts
```

## Automatic install/update

```shell
dockermgr update os android
```

## Install and run container

```shell
mkdir -p "/var/lib/srv/root/docker/casjaysdev/android/latest"
git clone "https://github.com/dockermgr/android" "$HOME/.local/share/CasjaysDev/dockermgr/android"
cp -Rfva "$HOME/.local/share/CasjaysDev/dockermgr/android/rootfs/." "/var/lib/srv/root/docker/casjaysdev/android/latest/"
docker run -d \
--restart always \
--privileged \
--name casjaysdev-android-latest \
--hostname android \
-e TZ=${TIMEZONE:-America/New_York} \
-v "/var/lib/srv/root/docker/casjaysdev/android/latest/data:/data:z" \
-v "/var/lib/srv/root/docker/casjaysdev/android/latest/config:/config:z" \
casjaysdev/android:latest
```

## Exit status and output

- A command passed to the container runs with `exec`, so its exit status is
  the container's.
- Startup is quiet (`ENTRYPOINT_MESSAGE=no`), so captured output holds only
  what your command prints.
- Services stream errors only (`ENTRYPOINT_STREAM_LOGS=errors`).

## Environment variables

### Android toolchain

| Variable | Default | Purpose |
|----------|---------|---------|
| `JAVA_HOME` | `/opt/jdk-17` | JDK |
| `ANDROID_SDK_ROOT`, `ANDROID_HOME` | `/opt/android-sdk` | SDK root |
| `ANDROID_CMDLINE_TOOLS_VERSION` | `17093898` | amd64 cmdline-tools archive ID |
| `ANDROID_CMDLINE_TOOLS_ARM64_VERSION` | `15859902` | ARM64-compatible cmdline-tools archive ID |
| `ANDROID_PLATFORM_VERSIONS` | `android-34,android-35,android-36,android-37.0,android-37.2` | Comma-separated SDK platform package IDs |
| `ANDROID_BUILD_TOOLS_VERSION` | `37.0.0` | Installed build-tools |
| `ANDROID_NDK_VERSION` | `30.0.16248370` | Installed NDK |
| `ANDROID_CMAKE_VERSION` | `4.5.2` | Installed CMake |
| `GRADLE_VERSION` | `9.9.4` | Pre-warmed Gradle |
| `GRADLE_USER_HOME` | `/root/.gradle` | Gradle caches and wrapper |
| `GRADLE_OPTS` | *(arm64: `aapt2` override)* | On arm64 the entrypoint appends the native `aapt2` path |
| `KOTLIN_VERSION` | `2.5.0` | Installed Kotlin compiler |

The `*_VERSION` variables describe what was installed; changing one at run
time installs nothing.

### Container runtime

| Variable | Default | Purpose |
|----------|---------|---------|
| `TZ` / `TIMEZONE` | `America/New_York` | Time zone |
| `LANG` | `en_US.UTF-8` | Locale; `LC_ALL` follows it |
| `ENTRYPOINT_MESSAGE` | `no` | `yes` prints the startup messages |
| `ENTRYPOINT_STREAM_LOGS` | `errors` | `errors`: service stderr reaches the container log; `all`: stdout and stderr; `yes`: the monitor follows `/data/logs/*/*.log`; `no`: nothing |
| `DEBUGGER` | *(unset)* | `on` traces the entrypoint, as does a `/config/.debug` file |
| `DEBUGGER_OPTIONS` | *(unset)* | Extra `set` flags used while debugging |
| `HEALTH_ENABLED` | `yes` | Healthcheck switch |
| `ENV_CONTAINER_NAME` | `android` | Name used in messages |
| `CUSTOM_DNS` | *(unset)* | `yes` keeps your `/etc/resolv.conf` |
| `DOCKER_HOST` | `unix://var/run/docker.sock` | Docker endpoint |
| `BACKUP_DIR` | `/data/backups` | Target of the `backup` command |
| `BACKUP_MAX_DAYS` | *(unset)* | Days of backups to keep |
| `BACKUP_RUN_CRON` | *(unset)* | Hours between repeated backups |

Set the host name with `--hostname`, not with `-e`. For a persistent
override, put `export` lines in `/config/env/*.sh`; those files are read
last and win.

### Services

The image ships no service. These apply to `init.d` scripts you add to an
image built from it.

| Variable | Default | Purpose |
|----------|---------|---------|
| `PUID`, `PGID` | *(unset)* | User and group a service runs as |
| `START_SERVICES` | `yes` | Set to `no` once the PID file exists |
| `CONTAINER_INIT` | `no` | `yes` initializes without running services |
| `{APPNAME}_ENABLED` | `yes` | Any other value disables that service |
| `ENTRYPOINT_STOP_SERVICES` | `no` | `yes` stops services cleanly on container stop or failed start |
| `ENTRYPOINT_EXIT_ON_SERVICE_EXIT` | `no` | `yes` stops the container when a daemon exits |
| `ENTRYPOINT_STOP_TIMEOUT` | `8` | Seconds to wait for services to stop |
| `EXIT_ON_SERVICE_FAILURE` | `true` | Exit when two or more services fail to start |
| `SERVICE_MONITOR_INTERVAL` | `60` | Seconds between process checks |
| `SERVICE_FAILURE_THRESHOLD` | `3` | Missing processes that end the container |

## Build an Android app with this image

This image is a build toolchain, not a long-running service — run it once per
build and let it exit:

```shell
docker run --rm --name {project_name}-$(tr -dc 'a-z0-9' </dev/urandom | head -c8) \
  --memory=4g --cpus=2 \
  -v "$PWD":/workspace -w /workspace \
  -e GRADLE_USER_HOME=/workspace/.gradle \
  casjaysdev/android:latest ./gradlew assembleDebug
```

- Source tree → `/workspace`; Gradle cache → `GRADLE_USER_HOME=/workspace/.gradle`
  (project-scoped, safe for concurrent builds across app repos).
- Never volume-mount over `/opt/android-sdk` — it overlays the SDK baked into
  the image. `ANDROID_HOME`/`ANDROID_SDK_ROOT` are preset and should be left
  alone unless the consuming project intentionally overrides the SDK.
- `cmake`/`ndk` versions referenced in `app/build.gradle` must match the
  versions baked into this image (see the table above) — the image never
  lazily downloads SDK components mid-build, so a mismatch fails the build
  instead of silently fetching a different version.
- `gh` is on `PATH` for CI steps (e.g. `gh release delete`, `gh release
  upload`) that run inside this image.

## Static analysis with detekt

The standalone CLI reads the sources directly, without Gradle, so it does not
depend on a project's Kotlin, Gradle or AGP versions. It takes `--input`,
`--build-upon-default-config` and `--baseline`; add `--create-baseline` once
to record the existing findings. Rules that need type resolution do not run
without a classpath.

## via docker-compose

```yaml
version: "2"
services:
  ProjectName:
    image: casjaysdev/android
    container_name: casjaysdev-android-latest
    environment:
      - TZ=America/New_York
      - HOSTNAME=android
    volumes:
      - "/var/lib/srv/root/docker/casjaysdev/android/latest/data:/data:z"
      - "/var/lib/srv/root/docker/casjaysdev/android/latest/config:/config:z"
    restart: always
```

## Get source files

```shell
dockermgr download src os android
```

## Build container

```shell
git clone "https://github.com/dockersrc/android" "$HOME/Projects/github/dockersrc/android"
cd "$HOME/Projects/github/dockersrc/android" && buildx all
```

To override a pinned version at build time:

```shell
docker build --build-arg ANDROID_BUILD_TOOLS_VERSION=37.0.0 -t casjaysdev/android:latest .
```

## Authors

🤖 casjay: [Github](https://github.com/casjay) 🤖
⛵ casjaysdev: [Github](https://github.com/dockersrc) [Docker](https://hub.docker.com/u/casjaysdev) ⛵
