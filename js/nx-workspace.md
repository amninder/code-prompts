# Nx Monorepo Bootstrap Prompt

## Task

Set up a new Nx monorepo named `{{WORKSPACE_NAME}}` with npm scope `@{{SCOPE}}`.
It contains:

- `apps/{{APP_NAME}}`: React web app (webpack-bundled)
- `packages/{{LIB_NAME}}`: React component library (tsc-built, Storybook,
  TypeDoc)

Before generating anything, check the current Nx docs (Nx MCP `nx_docs` tool if
available) and use the latest stable Nx 21.x unless I say otherwise. Pin ALL
`@nx/*` packages and `nx` to the same exact version, and add `nx` to
`resolutions`. Run `yarn nx sync` at the end. Verify with
`yarn nx run-many -t lint test build typecheck`. Report anything that fails. Do
not hide failures.

## 1. Tooling and package manager

- **Yarn Berry (latest stable, 4.x) only. Not Yarn classic (1.x), and never
  npm.** Set it up like this:
  1. `corepack enable`, then `yarn set version stable` in the repo root. This
     writes `.yarnrc.yml` (with `yarnPath`) and
     `.yarn/releases/yarn-<version>.cjs`, and adds
     `"packageManager": "yarn@<version>"` to the root `package.json`. Commit all
     three.
  2. Create `.yarnrc.yml` with `nodeLinker: node-modules`. Nx, webpack,
     Storybook and the `@nx/*` plugins work most reliably with a `node_modules`
     layout, so do **not** use Plug'n'Play unless I ask for it.
  3. Do **not** create the old `.yarnrc` file. Delete it if present.
  4. Set `"cli": {"packageManager": "yarn"}` in `nx.json` and
     `"npmClient": "yarn"` in `lerna.json`.
- Yarn Berry command differences to follow everywhere (scripts, CI, docs,
  CLAUDE.md):
  - Install in CI: `yarn install --immutable` (replaces `--frozen-lockfile`).
  - Run a script: `yarn <script>`. Run a binary: `yarn nx ...` or
    `yarn exec <bin>`.
  - Add a dependency: `yarn add` / `yarn add -D`, and in a workspace use
    `yarn workspace <name> add <pkg>`.
  - Upgrade interactively: `yarn upgrade-interactive`. Inspect why a package is
    installed: `yarn why <pkg>`.
  - Internal workspace dependencies: use the `workspace:*` protocol (for example
    `"@{{SCOPE}}/{{LIB_NAME}}": "workspace:*"`).
  - `resolutions` works the same way as in classic.
- Commit `.yarn/releases/` and `.yarnrc.yml`. Do not commit `.yarn/cache`,
  `.yarn/install-state.gz` or `.pnp.*` (see `.gitignore` below). If I ask for
  zero-installs, commit the cache instead and say so in the summary.
- `.nvmrc`: Node `22.x` (LTS). Use the same version in CI. Yarn 4 requires Node
  18 or newer.
- Root `package.json`:
  - `"private": true`, `"name": "@{{SCOPE}}/source"`
  - `"workspaces": ["apps/*", "packages/*"]`
  - Scripts: `build-all`, `test-all`, `test:coverage` (single lib,
    `--skip-nx-cache`), `test:coverage:workspace`
    (`vitest run --workspace --coverage`)
  - Keep React, React DOM and shared runtime deps in root `dependencies`. Put
    all tooling in root `devDependencies`.
- `resolutions` pins for: `nx`, `@types/react`, `@types/react-dom`. Pin both
  `@types` packages to the exact React version.
- Keep the root `.prettierrc` (`singleQuote: true`) for editors. **Biome is the
  formatter and linter** (see section 6).
- `.gitignore` must include: `dist`, `docs` (generated), `tmp`, `out-tsc`,
  `node_modules`, `coverage`, `.nx/cache`, `.nx/workspace-data`,
  `storybook-static`, `vite.config.*.timestamp*`, `vitest.config.*.timestamp*`,
  `.yarn/cache`, `.yarn/install-state.gz`, `.yarn/unplugged`,
  `.yarn/build-state.yml`, `.pnp.*`. Keep `.yarn/releases` and `.yarn/plugins`
  tracked (use `.yarn/*` plus `!.yarn/releases` and `!.yarn/plugins`).

## 2. `nx.json` (use exactly this shape)

```jsonc
{
  "$schema": "./node_modules/nx/schemas/nx-schema.json",
  "cli": { "packageManager": "yarn" },
  "tui": { "enabled": false },
  "namedInputs": {
    "default": ["{projectRoot}/**/*", "sharedGlobals"],
    "production": [
      "default",
      "!{projectRoot}/**/?(*.)+(spec|test).[jt]s?(x)?(.snap)",
      "!{projectRoot}/tsconfig.spec.json",
      "!{projectRoot}/src/test-setup.[jt]s",
      "!{projectRoot}/**/*.stories.@(js|jsx|ts|tsx|mdx)",
      "!{projectRoot}/.storybook/**/*",
      "!{projectRoot}/tsconfig.storybook.json"
    ],
    "sharedGlobals": ["{workspaceRoot}/.circleci/config.yml"]
  },
  "plugins": [
    {
      "plugin": "@nx/js/typescript",
      "options": {
        "typecheck": { "targetName": "typecheck" },
        "build": {
          "targetName": "build",
          "configName": "tsconfig.lib.json",
          "buildDepsName": "build-deps",
          "watchDepsName": "watch-deps"
        }
      }
    },
    {
      "plugin": "@nx/vite/plugin",
      "exclude": ["vitest.config.ts"],
      "options": {
        "buildTargetName": "build",
        "testTargetName": "test",
        "serveTargetName": "serve",
        "devTargetName": "dev",
        "previewTargetName": "preview",
        "serveStaticTargetName": "serve-static",
        "typecheckTargetName": "typecheck",
        "buildDepsTargetName": "build-deps",
        "watchDepsTargetName": "watch-deps"
      }
    },
    {
      "plugin": "@nx/webpack/plugin",
      "options": {
        "buildTargetName": "build",
        "serveTargetName": "serve",
        "previewTargetName": "preview",
        "buildDepsTargetName": "build-deps",
        "watchDepsTargetName": "watch-deps",
        "serveStaticTargetName": "serve-static"
      }
    },
    {
      "plugin": "@nx/storybook/plugin",
      "options": {
        "serveStorybookTargetName": "storybook",
        "buildStorybookTargetName": "build-storybook",
        "testStorybookTargetName": "test-storybook",
        "staticStorybookTargetName": "static-storybook"
      }
    }
  ],
  "generators": {
    "@nx/react": {
      "library": {
        "style": "css",
        "linter": "none",
        "unitTestRunner": "vitest"
      },
      "application": {
        "babel": true,
        "style": "css",
        "linter": "none",
        "bundler": "webpack"
      },
      "component": { "style": "css" }
    }
  },
  "targetDefaults": {
    "@nx/js:tsc": {
      "cache": true,
      "dependsOn": ["^build"],
      "inputs": ["production", "^production"]
    },
    "test": {
      "cache": true,
      "inputs": ["default", "^production"],
      "outputs": ["{workspaceRoot}/coverage"]
    }
  },
  "nxCloudId": "{{NX_CLOUD_ID_OR_REMOVE}}"
}
```

Required plugins and their dev dependencies (all same Nx version): `@nx/js`,
`@nx/react`, `@nx/vite`, `@nx/web`, `@nx/webpack`, `@nx/storybook`.

### Key conventions

- Change `sharedGlobals` if CI is not CircleCI.
- The `vitest.config.ts` exclusion exists because the root workspace vitest
  config is not an Nx project.
- Target names are standardized across plugins: `build`, `serve`, `test`,
  `typecheck`, `build-deps`, `watch-deps`, `storybook`. Always call work through
  `nx` (`nx run`, `nx run-many`, `nx affected`) rather than the underlying tool.
- Projects are **inferred** from plugins. `project.json` only holds what
  inference cannot express.
- Project names are scoped: `"name": "@{{SCOPE}}/<project>"`. Use that exact
  name in `nx <target> @{{SCOPE}}/<project>`.

## 3. TypeScript layout

Root `tsconfig.base.json` (shared by everything):

- `strict: true`, `target: es2022`, `module: esnext`,
  `moduleResolution: bundler`, `jsx: react-jsx`, `noEmit: true`,
  `skipLibCheck: true`, `forceConsistentCasingInFileNames: true`,
  `allowSyntheticDefaultImports: true`
- `lib: ["es2020","dom","dom.iterable"]`,
  `types: ["node","react","vitest/globals"]`
- `baseUrl: "."` and `paths`:
  - `@{{SCOPE}}/{{LIB_NAME}}` → `packages/{{LIB_NAME}}/src/index.ts`
  - `@{{SCOPE}}/{{LIB_NAME}}/*` → `packages/{{LIB_NAME}}/src/*`
  - `@{{SCOPE}}/{{APP_NAME}}` → `apps/{{APP_NAME}}/src/index.ts`
- `exclude`: `**/.*`, `**/build`, `**/dist`, `**/node_modules`

Root `tsconfig.json` extends the base, excludes tests and stories, and sets
`ts-node` to `nodenext`.

Per project, use the **solution-style trio**:

- `tsconfig.json`: extends base, adds strictness flags (`noImplicitOverride`,
  `noImplicitReturns`, `noFallthroughCasesInSwitch`,
  `noPropertyAccessFromIndexSignature`, `importHelpers`), has `"files": []`,
  `"include": []`, and `references` to the lib/app and spec configs.
- `tsconfig.lib.json` (libraries) or `tsconfig.app.json` (apps): the real build
  config. Libraries set `noEmit: false`, `declaration`, `declarationMap`,
  `outDir ../../dist/packages/<name>`, `rootDir ./src`. Both exclude tests.
- `tsconfig.spec.json`: `module: nodenext`,
  `types: [vitest/globals, vitest/importMeta, vite/client, node, vitest]`,
  includes tests and the vite config.
- Libraries with Storybook also get `tsconfig.storybook.json`. It includes
  `*.stories.*` and `.storybook/*`, and lists the `@nx/react/typings/*.d.ts`
  files.

Always run `yarn nx sync` after changing references. CI runs
`yarn nx sync:check`.

## 4. App: `apps/{{APP_NAME}}` (webpack)

`project.json` (`projectType: application`):

- `build` uses the `@nx/webpack:webpack` executor:
  - `outputPath: dist/apps/{{APP_NAME}}`
  - `main: src/index.tsx`
  - `index: public/index.html`
  - `tsConfig: tsconfig.app.json`
  - `webpackConfig: webpack.config.ts`
  - `assets` copies `public/**/*`
  - **`dependsOn: ["@{{SCOPE}}/{{LIB_NAME}}:build"]`**
  - `configurations`: `production` (optimization, sourceMap, extractLicenses)
    and `development`, with `defaultConfiguration: production`
- `serve` uses `@nx/webpack:dev-server`:
  - `buildTarget: @{{SCOPE}}/{{APP_NAME}}:build:development`
  - `port: 4200`
  - `dependsOn` the lib's `watch-deps` target, via
    `{ "projects": "...", "target": "watch-deps" }`

`webpack.config.ts`:

- `ts-loader` with `transpileOnly: true` and `configFile: tsconfig.app.json`,
  plus `style-loader`/`css-loader` and asset modules.
- `TsconfigPathsPlugin` so the `@{{SCOPE}}/*` aliases resolve.
- `HtmlWebpackPlugin`.
- Output filename `[name].[contenthash].js`, `clean: true`.
- Dev server with `historyApiFallback: true`, `hot: true`, and `port: 4200`.

`vite.config.ts` is used for **tests only** (vitest, jsdom, `globals: true`,
`setupFiles: ['./test-setup.ts']`, v8 coverage to
`../../coverage/apps/{{APP_NAME}}`). Plugins: `nxViteTsPaths()` and
`nxCopyAssetsPlugin(['*.md'])`.

The app's `package.json` lists the library as a dependency
(`"@{{SCOPE}}/{{LIB_NAME}}": "workspace:*"`).

## 5. Library: `packages/{{LIB_NAME}}` (tsc + Vite tests + Storybook + TypeDoc)

`project.json` (`projectType: library`):

- `build` uses `@nx/js:tsc`:
  - `outputPath: dist/packages/{{LIB_NAME}}`
  - `main: src/index.ts`
  - `tsConfig: tsconfig.lib.json`
  - `assets`: `*.md` and `src/types/**/*.d.ts`
- `storybook` has `options.port: 4000`.
- `docs` uses `nx:run-commands`: `typedoc`, with `cwd` set to the package.

`package.json`:

- `"type": "module"`, `private: true`
- `exports`: `"."` and `"./*"`, each with `types`, `import` and `default`
- Dependencies: MUI, Emotion, etc. Dev dependencies: Storybook 8.x (all
  `@storybook/*` pinned to the same exact version), `typedoc`,
  `typedoc-plugin-markdown`, `@microsoft/tsdoc`, `vite-tsconfig-paths`,
  `vitest`.

`vite.config.ts` (vitest):

- Plugins: `nxViteTsPaths()` and `nxCopyAssetsPlugin(['*.md'])`.
- `resolve.alias` regex maps `^@{{SCOPE}}/{{LIB_NAME}}/(.*)$` to `./src/$1`, and
  the bare name to `./src/index.ts`.
- `test`:
  - `environment: 'jsdom'`, `globals: true`, `watch: false`
  - `setupFiles: ['./.config/test-setup.ts']`
  - `include: src/**/*.{test,spec}.*`, `exclude: stories`
- Coverage:
  - `provider: 'v8'`
  - reporters: text, json, json-summary, html, lcov
  - `reportsDirectory: ../../coverage/packages/{{LIB_NAME}}`
  - `exclude: [...coverageExcludePatterns, 'src/icons/**']`
  - **thresholds: 75** for lines, functions, branches and statements
- Mark `@storybook/manager-api` and `@storybook/theming` as
  `build.rollupOptions.external` and `optimizeDeps.exclude`.

`.storybook/main.ts`: `@storybook/react-vite` framework,
`viteConfigPath: 'vite.config.ts'`, stories glob
`../src/**/*.@(mdx|stories.@(js|jsx|ts|tsx))`, addons `essentials` + `docs`.
Keep `preview.tsx` and `manager.ts` (theme provider wrapper, branding).

`typedoc.json`: entry `./src/index.ts`, `typedoc-plugin-markdown`,
`tsconfig: ./tsconfig.lib.json`, exclude tests and stories, `excludePrivate`,
`excludeExternals`, `groupOrder: [Components, Themes, ...]`. **Make `out` match
the documented output directory** (see Pitfalls).

Component folder convention (`src/components/<Name>/`): `<Name>.tsx`,
`<Name>.stories.tsx`, `<Name>.test.tsx`, `index.ts` (default export, named
exports of styled subcomponents, and prop interfaces). Use TSDoc (`@remarks`,
`@example`, `@param`, `@returns`, `@group`) on public APIs. Inside the lib,
import through the full alias (`@{{SCOPE}}/{{LIB_NAME}}/colours`), not relative
paths.

## 6. Workspace-level test, lint and format config

- `vitest.workspace.ts`:
  `['**/vite.config.{mjs,js,ts,mts}', '**/vitest.config.{mjs,js,ts,mts}']`.
- Root `vitest.config.ts` has `test.projects` listing **every project that has
  tests** (add each new project, don't leave any out), a v8 workspace coverage
  config (`reportsDirectory: ./coverage/workspace`, 75% thresholds), and shared
  excludes.
- `.config/vitest.shared.ts` exports `coverageExcludePatterns` (tests, stories,
  `index.*`, `.d.ts`, `*.config.*`, mocks). Every vite config imports it.
- `biome.json`:
  - VCS git, `useIgnoreFile: true`
  - formatter: 2 spaces, `lineWidth: 120`
  - JS: single quotes, always semicolons
  - linter: `recommended`
  - `organizeImports: on`
  - `files.includes` limited to `src/**/*.{js,jsx,ts,tsx}`
- Biome is the single source of truth for style. ESLint is only a fallback. Set
  up a `lint` target (see Pitfalls).
- `.codecov.yml`: 75% target with 1% threshold, ignore `apps/**`, tests, stories
  and config files.
- `lerna.json` (only if publishing): `"version": "independent"`, `useNx: true`,
  `npmClient: yarn`, conventional commits, `allowBranch: main`.

## 7. CI

CircleCI (`.circleci/config.yml`, image `cimg/node:lts-browsers`, codecov orb):

1. `corepack enable`, then `yarn install --immutable`
2. `yarn nx run-many -t lint test build typecheck`
3. `yarn test:coverage:workspace` (`when: always`)
4. Store `coverage/` as artifacts and upload to Codecov

If using GitHub Actions instead, update `namedInputs.sharedGlobals` to point at
the workflow file. Add an `nx affected` variant for PRs. Add a main-branch job
that publishes TypeDoc output (the GitHub Wiki in this project).

## 8. Repo docs and agent files to create

- `CLAUDE.md`: project overview, "use Yarn not npm", monorepo structure,
  commands (serve/storybook/build/test/docs/sync), component conventions, path
  aliases, test and coverage rules, and CI summary. Mirror this prompt's
  structure.
- `AGENTS.md`: keep the Nx-generated block between
  `<!-- nx configuration start-->` and `<!-- nx configuration end-->`. Do not
  hand-edit inside it.
- `README.md` with the quick-start commands.

## 9. Pitfalls found in the reference workspace (do NOT replicate)

1. **No `lint` target exists** even though CI runs `-t lint`, and both
   `generators` set `linter: none`. Add Biome as an Nx target (for example a
   root or per-project `nx:run-commands` target running `biome check src`, or
   the `@gregorg/nx-biome`-style plugin), so `run-many -t lint` is meaningful.
2. **Duplicate app build definitions.** The `@nx/webpack/plugin` infers a
   `build` target while `project.json` also defines an explicit
   `@nx/webpack:webpack` one. Choose ONE approach. Prefer the plugin-inferred
   target and put the custom config in `webpack.config.ts`, adding explicit
   targets only when needed.
3. **TypeDoc output mismatch.** `typedoc.json` writes to
   `../../docs/fusion-components` (and `docs` is gitignored), but the docs say
   `apps/docs/fusion-components/`. Pick one location and make the config,
   `.gitignore`, CI and docs agree. Do not leave a `netlify.toml` pointing at an
   `apps/docs` project that doesn't exist.
4. **Root `vitest.config.ts` only lists one project** in `test.projects`, so
   workspace coverage ignores the app. Include every tested project.
5. **Inconsistent versions between root and projects** (React `^19.2.0` at root
   vs `19.2.0` in packages, differing `@types/node`, `typescript`,
   `webpack-cli`, and `@testing-library/react`). Pick one version per dependency
   and hoist shared tooling to the root only.
6. **Duplicated dependencies** appear in both `dependencies` and
   `devDependencies` (`@emotion/*` in the lib). Declare each once.
7. **`moduleResolution` differs** between base (`bundler`) and app (`node`), and
   `tsconfig.lib.json` carries a stray `@mui/material` path override. Keep all
   projects on `bundler` and remove path hacks.
8. The `Makefile` is a leftover from a Python project (Sphinx/flake8 targets).
   Keep only targets that call `nx`, or delete it.
9. Don't commit `.env`, `dist/`, `storybook-static/` or `tmp/`. `MEMORY.md` and
   similar agent scratch files belong in `.gitignore`.

## 10. Definition of done

- `yarn --version` reports 4.x, `packageManager` is set in the root
  `package.json`, and `yarn install --immutable` succeeds on a clean clone.
- `yarn nx run-many -t lint test build typecheck` is green.
- `yarn nx serve @{{SCOPE}}/{{APP_NAME}}` serves on :4200, and
  `yarn nx storybook @{{SCOPE}}/{{LIB_NAME}}` serves on :4000.
- `yarn nx sync:check` passes.
- `yarn test:coverage:workspace` meets the 75% thresholds.
- `yarn nx graph` shows `{{APP_NAME}}` depending on `{{LIB_NAME}}`.
- A short summary lists what was generated, every deviation from this prompt,
  and any failures.
