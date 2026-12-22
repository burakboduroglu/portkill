# Releasing

Scoped package: **`@burakboduroglu/portkill`** (unscoped `portkill` is blocked by npm as too similar to `port-kill`). The CLI binary remains **`portkill`**.

Releases are cut by [release-please](https://github.com/googleapis/release-please). It keeps a release pull request open against `main` that bumps `package.json` and writes `CHANGELOG.md` from the Conventional Commit messages. Do not bump the version or push tags by hand.

## 1. Merge the release pull request

Merging it creates the `vX.Y.Z` tag and the GitHub Release, with the changelog entries as its notes.

## 2. Publish

[`.github/workflows/release-please.yml`](.github/workflows/release-please.yml) then calls [`.github/workflows/release.yml`](.github/workflows/release.yml), which:

1. Stops if the tag disagrees with `package.json` or the `NPM_TOKEN` secret is missing, before anything is published, because npm never releases a version number back.
2. Runs lint, types, formatting, the test suite and the build, then asks the built CLI for its version.
3. Packs the tarball and publishes to npm with `--provenance`, so the registry records the commit and workflow it came from.
4. Attaches the tarball to the GitHub Release as `portkill-X.Y.Z.tgz`, which is the file the Homebrew formula downloads.

If it fails before the npm publish, fix the cause and run the `Release` workflow manually with the tag. A fix that needs a new commit needs a new release.

`NPM_TOKEN` is a granular access token with **publish** permission on the package, stored under Settings → Secrets and variables → Actions. It replaces the interactive 2FA prompt; a classic automation token works too.

## 3. Update the Homebrew tap

The workflow's run summary prints the `url` and `sha256` for the new tarball. Put them in `Formula/portkill.rb` in [burakboduroglu/homebrew-portkill](https://github.com/burakboduroglu/homebrew-portkill), and update the `chalk` and `commander` resources if either dependency moved:

```bash
brew audit --strict --online burakboduroglu/portkill/portkill
brew install burakboduroglu/portkill/portkill
portkill --version
```

## 4. Verify

```bash
bun info @burakboduroglu/portkill version
bunx @burakboduroglu/portkill@latest --version
```

## Publishing by hand

Only needed when the workflow itself is broken. `prepublishOnly` re-checks the version against the registry and re-runs the build and tests.

```bash
bun run lint && bun run typecheck && bun run test && bun run build
# publish stays on the npm CLI: `bun publish` has no --provenance
npm login
npm publish
npm pack
mv burakboduroglu-portkill-X.Y.Z.tgz portkill-X.Y.Z.tgz
gh release upload vX.Y.Z portkill-X.Y.Z.tgz
```
