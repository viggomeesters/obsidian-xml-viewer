# Contributing

Thanks for helping improve XML Viewer.

## Local setup

```bash
npm ci
./scripts/check.sh
```

`./scripts/check.sh` is the one local check: manifest and version rules, a clean `npm ci`, build, tests, Obsidian lint, bundle and privacy scans, and the type check. It needs Node with npm and `jq`, and checks the working tree, so commit or stash first. Enable the pre-push hook once per clone:

```bash
git config core.hooksPath .githooks
```

After publishing a release, `./scripts/check.sh --release` (needs `gh`) verifies it: tag without `v`, not a draft, the assets and the manifest version.

For manual testing, copy the repository into `.obsidian/plugins/xml-viewer/` in a test vault, reload the app, and open `.xml` files.

## Pull requests

- Keep the plugin read-only.
- Do not add network APIs in runtime plugin code.
- Do not add clipboard access without explicit user action and documentation.
- Preserve parser fixture coverage for nested elements, attributes, namespaces, SOAP, comments, CDATA, processing instructions, malformed XML, and render caps.
- Run `./scripts/check.sh` before opening a PR.

## Release assets

Community releases must include:

- `main.js`
- `manifest.json`
- `styles.css`

## Releasing

Only the maintainer, or an agent the maintainer asked to release. With the version bump and the `CHANGELOG.md` section merged to `main`:

```bash
./scripts/release-local.sh 0.1.3 --dry-run   # clean clone of main, version and changelog check, ./scripts/check.sh, checksums; nothing tagged or published
./scripts/release-local.sh 0.1.3             # the same, then tag, GitHub release (main.js, manifest.json, styles.css, SHA256SUMS.txt) and ./scripts/check.sh --release
```

The manually started workflow in `.github/workflows/release.yml` is not used while GitHub Actions is unavailable on this account; the release then carries SHA-256 checksums instead of a build attestation. A published release is never replaced; a fix gets a new version.
