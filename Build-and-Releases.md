# Build and Releases

## What GitHub Actions does

The `Build` workflow runs on:

- manual dispatch
- pushes to `main`
- pull requests to `main`
- version tags matching `v*.*.*`

For normal branch and pull request builds, the workflow compiles the Windows x86 Release package and uploads a downloadable workflow artifact.

For version tags, the workflow also publishes the zip to a GitHub Release.

## Release assets

Release zip name:

```text
discord-connector-<tag>-win32.zip
```

Release contents:

- `plugins/discord-connector.dll`
- `log-core2.dll`
- `pawno/include/discord-connector.inc`
- `LICENSE`

## Publishing a release

Use a semantic version tag:

```powershell
git tag v0.3.6
git push origin v0.3.6
```

The workflow uses the built-in `GITHUB_TOKEN` to create the release and upload the zip.

If a release already exists for the tag, the zip is uploaded again with `--clobber`.
