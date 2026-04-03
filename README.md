# infra

Centralized reusable GitHub Actions workflows for maimon33 repositories.

## Workflows

### `chrome-extension-release.yml`

Builds, versions, and publishes a Chrome extension (Manifest V3).

**What it does:**
1. Reads the latest git tag for the extension to determine the current version
2. Bumps the version (patch / minor / major)
3. Writes the new version back into `manifest.json` and commits it (`[skip ci]`)
4. Runs `npm install` → generates icons → validates files → packages a `.zip`
5. Uploads the zip as a workflow artifact (always)
6. Creates a GitHub Release with the zip attached (skipped on PRs)

**Usage** — call from any repo's workflow:

```yaml
jobs:
  my-extension:
    uses: maimon33/infra/.github/workflows/chrome-extension-release.yml@main
    with:
      extension_name: "My Extension"   # display name in the release
      extension_dir:  "my-extension"   # folder path in the calling repo
      tag_prefix:     "my-extension-v" # e.g. produces tag my-extension-v1.2.3
      bump:           "patch"          # patch | minor | major  (default: patch)
      create_release: "true"           # "false" to skip release (e.g. on PRs)
    secrets: inherit
    permissions:
      contents: write
```

**Inputs:**

| Input | Required | Default | Description |
|---|---|---|---|
| `extension_name` | yes | — | Display name used in the GitHub Release title |
| `extension_dir` | yes | — | Directory containing the extension in the calling repo |
| `tag_prefix` | yes | — | Prefix for git tags (e.g. `profile-guardian-v`) |
| `bump` | no | `patch` | Version component to increment: `patch`, `minor`, or `major` |
| `create_release` | no | `true` | Set to `"false"` to build without publishing a release |

**Version resolution:**

| Situation | Result |
|---|---|
| No tags exist yet | Starts at `1.0.0` |
| Tags exist, bump = patch | `1.2.3` → `1.2.4` |
| Tags exist, bump = minor | `1.2.3` → `1.3.0` |
| Tags exist, bump = major | `1.2.3` → `2.0.0` |

**Requirements** — the calling extension folder must have:
- `manifest.json` with a `version` field
- `package.json` with `icons` and `zip` scripts
- `scripts/build.js` for validation
- `scripts/generate-icons.js` for icon generation

See [maimon33/chrome-extensions](https://github.com/maimon33/chrome-extensions) for a full working example.

---

## Adding a new workflow

Add a new `.yml` file under `.github/workflows/` with `on: workflow_call`. Follow the same pattern as `chrome-extension-release.yml`.
