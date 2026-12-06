# Releasing Setup Shorebird

Users reference this action as `@v1`, a tag we move to each new v1.x.y. Moving it ships the release to everyone, so push the exact version's tag first, verify it, publish its release, and move `v1` last.

An org tag ruleset protects `v*` tags here and on shorebird-release and shorebird-patch: only repository or org admins can create, move or delete them, so an admin cuts each release.

## Maintenance

This action is in maintenance mode. It's a thin wrapper around the [Shorebird CLI](https://github.com/shorebirdtech/shorebird), which any workflow can also run directly, so it gets no v2 and new inputs only where Shorebird's own CI needs one (such as `flutter-version`, for installing Shorebird's Flutter). It is kept working: CI stays green and [zizmor](https://github.com/zizmorcore/zizmor)-clean, real bugs get fixed, and fixes get released rather than left on `main`.

A change must not change behavior that existing `@v1` workflows rely on.

## Steps

`vX.Y.Z` below is the new version: the last release with its patch number bumped for fixes, or its minor number bumped (patch reset to 0) when it adds an input.

1. Confirm the `ci` workflow is green on the `main` commit you are releasing.
1. Push only the tag, not a release yet, so nothing marks it Latest or lists it on the Marketplace before it's verified:
   ```sh
   git fetch origin
   git tag vX.Y.Z <main sha>
   git push origin refs/tags/vX.Y.Z
   ```
1. Verify downstream against the new tag, before moving `v1`. shorebird-release and shorebird-patch pin setup-shorebird by commit in their e2e jobs (`shorebirdtech/setup-shorebird@<sha> # vA.B.C` in `.github/workflows/main.yaml`). In each, push a branch (in that repository, not a fork: e2e can't sign in from a fork) that changes only that line to the new tag's commit and `# vX.Y.Z` (`git rev-parse vX.Y.Z^{commit}`). Open a draft PR and confirm e2e passes. Then close the PR and delete the branch.

   If e2e fails, stop: don't move `v1`. Delete the tag (`git push origin --delete refs/tags/vX.Y.Z`), fix the problem on `main`, and release the fix as the next patch version.
1. Publish the release from the tag:
   ```sh
   gh release create vX.Y.Z --verify-tag --generate-notes
   ```
1. Move the major tag to it. Force-move `v1`; never delete it, since every workflow using `@v1` fails while it's missing:
   ```sh
   git fetch --tags --force
   git tag -f v1 vX.Y.Z
   git push -f origin refs/tags/v1
   ```

## A bad release

If a release turns out to be bad after `v1` moved, point `v1` back at the previous release and mark that release Latest again:

```sh
git tag -f v1 <previous vX.Y.Z>
git push -f origin refs/tags/v1
gh release edit <previous vX.Y.Z> --latest
```

Then release the fix as the next patch version. Leave the bad tag in place, since deleting it breaks any workflow pinned to it, and say in its release notes that it's superseded (`gh release edit vX.Y.Z --notes-file <file>`).

## Stale tags

`v1.1`, `v1.2`, and `v1.2.1` are stale tags from before v0.1.0 (March 2023), not releases. Versions continue from v1.3.0 so they sort above them; never roll back to them. The release before v1.3.0 is v1.0.2.
