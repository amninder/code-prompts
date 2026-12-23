# Biome Config Prompt (biome.json)

## Task

Set up [Biome](https://biomejs.dev) 2.x as the single formatter, linter and
import organizer for this project, using one `biome.json` at the repository
root.

1. Install Biome pinned to an exact version: `yarn add -D -E @biomejs/biome`
   (use the repository's package manager).
2. Create `biome.json` as shown below.
3. Add the scripts from section 3.
4. Run the checks from section 5 and report the result.

## 1. `biome.json`

Create this at the repository root:

```json
{
  "$schema": "https://biomejs.dev/schemas/2.6.12/schema.json",
  "vcs": {
    "enabled": true,
    "clientKind": "git",
    "useIgnoreFile": true
  },
  "files": {
    "ignoreUnknown": true,
    "includes": ["src/**/*.js", "src/**/*.jsx", "src/**/*.ts", "src/**/*.tsx"]
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 120
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true
    }
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "semicolons": "always"
    }
  },
  "json": {
    "formatter": {
      "enabled": true
    }
  },
  "assist": {
    "enabled": true,
    "actions": {
      "source": {
        "organizeImports": "on"
      }
    }
  }
}
```

The `$schema` version above (`2.6.12`) was the latest release when this prompt
was written. If the installed version differs (run `yarn biome --version`),
replace it with the exact installed version. The `$schema` version must match
the installed CLI, or
Biome prints a version-mismatch notice on every run. After any Biome upgrade run
`yarn biome migrate --write`.

Notes for each decision:

- `vcs` with `useIgnoreFile: true` makes Biome skip everything in `.gitignore`
  (`node_modules`, build output, coverage) so none of it is listed again here.
- `files.includes` limits Biome to source files. The `src/` folder is a
  convention: change it to the project's real source folders (for example add
  `scripts/**` or `test/**`) and keep the extensions list. Do not list
  individual packages or apps.
- `files.ignoreUnknown: true` stops Biome from erroring on file types it does
  not handle.
- `formatter` sets 2-space indentation and a 120-character line width. It
  applies to every language Biome handles. Do not repeat these values under
  `javascript.formatter`.
- `linter.rules.recommended: true` enables Biome's recommended rule set. Do not
  add `linter.includes`: the linter already follows `files.includes`.
- `javascript.formatter` sets single quotes and always-on semicolons.
- `json.formatter.enabled: true` formats JSON files that match `files.includes`.
  Add `"**/*.json"` to `files.includes` if root JSON files should be formatted
  too.
- `assist.actions.source.organizeImports: "on"` sorts imports and exports.
  `biome check` reports unsorted imports and `--write` fixes them.
- Do not add rule overrides, `overrides` blocks or `// biome-ignore` comments up
  front. Add them only when a real violation needs one, with the reason in the
  commit message.

## 2. Replace other formatters and linters

Biome replaces Prettier and ESLint for the file types above. Unless the project
needs ESLint for a rule Biome lacks:

- Do not create `.prettierrc`, `.prettierignore` or an ESLint config.
- Do not add `prettier`, `eslint` or their plugins to `devDependencies`.
- If the project already has them, remove them in the same change and say so in
  the summary.

If ESLint must stay, say why, and make sure its formatting rules are off so the
two tools do not fight.

## 3. Scripts

Add to the root `package.json`:

```json
{
  "scripts": {
    "lint": "biome lint .",
    "format": "biome format --write .",
    "check": "biome check .",
    "check:fix": "biome check --write ."
  }
}
```

- `check` runs the formatter, linter and import sorting in one pass. Use it in
  CI.
- `check:fix` applies all safe fixes. Do not use `--unsafe` in scripts.

## 4. Editor and CI

- Add the Biome extension recommendation to `.vscode/extensions.json`
  (`biomejs.biome`) and set it as the default formatter for TypeScript,
  JavaScript and JSON in `.vscode/settings.json`, with format on save and
  `source.organizeImports.biome` on save.
- Run `yarn check` in CI as a required step.

## 5. Pitfalls found in the reference workspace (do NOT replicate)

1. The `$schema` pointed at version 2.3.2 while the installed CLI was 2.3.6, so
   Biome reported a version mismatch. Always match the installed version.
2. `@biomejs/biome` was installed with a caret range (`^2.3.2`), so the schema
   and the CLI drifted apart. Pin it exactly.
3. The same `includes` list was written twice, under `files` and under `linter`.
   Set it once under `files`.
4. A `.prettierrc` and a `prettier` dependency stayed in the repository next to
   Biome. They could format files differently from Biome (80 against 120
   characters). Keep one formatter.
5. `files.includes` covered only `src/**`, so root config and script files were
   never checked. Extend it when the project has code outside `src/`.

## 6. Definition of done

- `biome.json` exists at the root and contains no package, app or project names.
- `@biomejs/biome` is pinned to an exact version, and the `$schema` version
  equals it.
- `yarn biome check .` runs with no configuration errors or version-mismatch
  notice.
- `yarn biome check --write .` leaves a second `yarn biome check .` clean.
- No Prettier or ESLint config or dependency remains, unless a stated reason was
  given.
- Report any deviation from this prompt. Do not hide failures.
