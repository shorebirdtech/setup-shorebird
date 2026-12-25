# Setup Shorebird

[![ci](https://github.com/shorebirdtech/setup-shorebird/actions/workflows/main.yaml/badge.svg)](https://github.com/shorebirdtech/setup-shorebird/actions/workflows/main.yaml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

Installs and sets up [Shorebird](https://github.com/shorebirdtech/shorebird) for use in GitHub Actions.

## Features

✅ Downloads the Shorebird CLI

✅ Adds `shorebird` to the system path

✅ Optionally installs Shorebird's Flutter and adds `flutter` and `dart` to the system path

✅ Optionally cache the Shorebird installation

## Inputs

- `cache`: Cache the Shorebird installation and artifacts. Default: false
- `shorebird-version`: **Not recommended.** Pins the Shorebird CLI release to
  install (the version `shorebird --version` prints, e.g. `1.6.125`; this is
  not a Flutter version). Defaults to the latest stable release.
  - Pinning is likely to break over time: Shorebird's servers require newer
    CLI versions as they evolve, so an old pinned version will eventually be
    rejected. It exists for those who need it.
  - To build with a specific Flutter version, pass `--flutter-version` to
    `shorebird release` instead. That is supported and doesn't require pinning
    the CLI.
- `flutter-version`: Also install Shorebird's Flutter, precache its build
  artifacts, and add its `bin` and the pub cache's `bin` to the path, so later
  steps can run `flutter` and `dart`. Takes a Flutter version (e.g. `3.38.5`),
  a commit, or `latest` for the Flutter this Shorebird CLI builds with, as
  `shorebird release --flutter-version` does (but not `system` or `fvm`).
  Default: none, so Flutter isn't put on the path. Before Shorebird CLI
  1.6.148 (e.g. with an older `shorebird-version`), only `latest` goes on the
  path, without precaching; another version gives a warning and is downloaded
  by `shorebird release` as before. Use `shorebird flutter versions list` to
  see what's available. With `cache: true`, the cache covers Flutter too and
  is keyed on its revision (see [Caching](#caching); on macOS that includes
  its iOS artifacts, a few GB).

## Usage

```yaml
steps:
  - uses: shorebirdtech/setup-shorebird@v1
    with:
      cache: true # Optionally cache the Shorebird installation
  - run: shorebird --version
```

To publish a patch, name the track it goes to:

```yaml
steps:
  - uses: shorebirdtech/setup-shorebird@v1
  - run: shorebird patch android --release-version latest --track stable
```

`stable` is your production track; `staging` lets you test a patch before you promote
it. In CI, pass `--track` for every new patch: leaving it out publishes to
`stable` for now, with a warning, and the CLI is moving to requiring it.

### Caching

With `cache: true`, the cache is keyed on the Flutter revision the build uses
(the one `flutter-version` names, or the CLI's own when it's unset) and the
Shorebird CLI release. A build with another Flutter version is a cache miss and
installs it; a later build with a version cached before (a patch to an older
release, say) restores that cache, until GitHub evicts it (after 7 days unused,
or sooner past the repository's cache limit). After a new CLI release, the
first run restores the older cache for that Flutter revision, upgrades the CLI
and saves it again. With `shorebird-version` pinned, the CLI isn't upgraded.

A version names the current commit of its Shorebird Flutter release branch,
which can take fixes after it's cut. The cache key is that commit, so a moved
branch is a cache miss that installs the new one, as `shorebird release
--flutter-version` would build with. A patch builds with the commit its release
was built with: to precache that for a release made before its branch moved,
pass the Flutter commit hash that release was built with as
`flutter-version`.

If you build with one Flutter version, set it so the cache holds it. That also
puts it on PATH as `flutter` and `dart`, instead of a separate Flutter setup
action:

```yaml
steps:
  - uses: shorebirdtech/setup-shorebird@v1
    with:
      cache: true
      flutter-version: 3.38.5
  - run: flutter pub get
  - run: shorebird release android --flutter-version 3.38.5
```

Android builds also download Flutter's engine libraries into the Gradle cache
(`~/.gradle`), which this action doesn't keep. To keep them between runs, cache
Gradle too, for example with
[`gradle/actions/setup-gradle`](https://github.com/gradle/actions).
