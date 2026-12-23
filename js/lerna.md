# Lerna Config Prompt (lerna.json)

## Task

Create `lerna.json` at the repository root for independent versioning with
conventional commits. Leave the `packages` list **empty**: this repository's
packages and apps do not exist yet, and the globs are added at implementation
time.

Add `lerna` to the root `devDependencies` at the **most recent published
version**, unless the user specifies a version. Look up the latest version with
`npm view lerna version` and install it with `yarn add -D lerna@latest`, so the
range written to `package.json` is `^<latest>`. Do not hardcode a version from
this prompt.

## 1. `lerna.json`

Create exactly this:

```json
{
  "$schema": "node_modules/lerna/schemas/lerna-schema.json",
  "version": "independent",
  "packages": [],
  "npmClient": "yarn",
  "command": {
    "version": {
      "allowBranch": "main",
      "conventionalCommits": true
    }
  }
}
```

Notes for each decision:

- `"version": "independent"`: each package is versioned on its own, based on its
  own commits. Use a fixed version string (for example `"1.0.0"`) only if every
  package must always share one version.
- `"packages": []` is intentional. Lerna's default is `[
  "packages/*"
]`, so an
  explicit empty array stops it from silently picking up folders that don't
  exist yet. Do not guess globs. When the packages exist, set this to match the
  root `package.json` `workspaces` field exactly.
- `"npmClient": "yarn"` matches the package manager in use. It works with Yarn
  Berry (4.x) as long as the root `package.json` has the `packageManager` field.
- `allowBranch: "main"`: `lerna version` refuses to run on any other branch. Use
  `[
  "main",
  "release/*"
]` if release branches are needed.
- `conventionalCommits: true`: Lerna decides each version bump and writes
  `CHANGELOG.md` files from commit messages. Commits must follow the
  Conventional Commits format (`feat:`, `fix:`, `feat!:` or a `BREAKING CHANGE`
  footer).
- Do **not** set `useNx`. It defaults to `true` in current Lerna versions, so setting it adds
  nothing. Add it only to opt out with `false`.
- Do not add other options (`changelogPreset`, `createRelease`, `message`,
  `push`, `ignoreChanges`) until the project needs them.

## 2. Package settings Lerna depends on

These are set per package when the packages are created, not in this prompt:

- Each package needs a `name` and a `version` in its own `package.json`.
- Packages that must never be published need `"private": true`.
- Packages that will be published need `publishConfig` (and `access` for scoped
  public packages).
- Internal dependencies between packages use the `workspace:*` protocol with
  Yarn Berry. Lerna rewrites them to real versions on publish.

## 3. Pitfalls found in the reference workspace (do NOT replicate)

1. `packages` listed `components/*`, a folder that did not exist. Only list
   folders that exist, and keep the list in sync with `workspaces`.
2. `lerna` was in the root `dependencies` instead of `devDependencies`.
3. `useNx: true` was set explicitly even though it is the default.

## 4. Definition of done

- Only `lerna.json` and the `lerna` devDependency were created or changed.
- `lerna.json` contains `"packages": []` and no `useNx` key.
- `yarn lerna --version` prints the version installed (the latest release, or
  the version the user specified).
- `yarn lerna list` runs without a configuration error. With an empty `packages`
  list it should report that no packages were found, which is expected.
- Report any deviation from this prompt. Do not hide failures.
