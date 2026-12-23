# TypeScript Config Prompt (tsconfig.base.json + tsconfig.json)

## Task

Create the TypeScript configuration for this project using two files at the
repository root:

1. `tsconfig.base.json`: holds all shared compiler options.
2. `tsconfig.json`: extends `tsconfig.base.json` and adds only what it needs.

Use TypeScript `~5.9.x`, pinned in the root `devDependencies`.

## 1. Inheritance model

```text
tsconfig.base.json   <- all shared compiler options
└── tsconfig.json    <- extends the base, adds excludes and tool settings
```

Rules:

- Shared compiler options live in `tsconfig.base.json` only. `tsconfig.json`
  must not repeat them.
- `tsconfig.json` always uses `"extends": "./tsconfig.base.json"`.
- Path aliases are **not** defined here. `paths` stays an empty object in the
  base and is filled in at implementation time, once the project's modules are
  known.

## 2. `tsconfig.base.json`

Create exactly this at the repository root:

```json
{
  "compilerOptions": {
    "target": "es2022",
    "lib": ["es2022", "dom", "dom.iterable"],
    "module": "esnext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noEmit": true,
    "skipLibCheck": true,
    "isolatedModules": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "resolveJsonModule": true,
    "forceConsistentCasingInFileNames": true,
    "noErrorTruncation": false,
    "types": ["node", "react", "vitest/globals"],
    "baseUrl": ".",
    "paths": {}
  },
  "exclude": ["**/.*", "**/build", "**/dist", "**/node_modules"]
}
```

Notes for each decision:

- `moduleResolution: "bundler"` is correct for Vite and webpack projects. Use it
  everywhere. Do not override it to `node`.
- `lib` and `target` stay aligned. Do not set `lib: es2020` with
  `target: es2022`.
- `isolatedModules: true` is required for Vite, SWC and `ts-loader` with
  `transpileOnly`.
- `noEmit: true` in the base. Only a build config turns emit back on.
- `paths` is intentionally empty, and `baseUrl` stays `"."` so aliases can be
  added later without changing anything else. Do not invent aliases.
- Do not add `ignoreDeprecations`, `experimentalDecorators` or `allowJs` unless
  the project needs them. If one is required, state the reason in the commit
  message (JSON has no comments).

## 3. `tsconfig.json`

This file is what editors, `ts-node` and scripts read. It extends the base and
excludes test and story files so they don't pollute the root view:

```json
{
  "extends": "./tsconfig.base.json",
  "exclude": [
    "**/.*",
    "**/build",
    "**/dist",
    "**/node_modules",
    "**/*.test.ts",
    "**/*.test.tsx",
    "**/*.spec.ts",
    "**/*.spec.tsx",
    "**/*.stories.tsx"
  ],
  "ts-node": {
    "compilerOptions": {
      "module": "nodenext",
      "moduleResolution": "nodenext"
    }
  }
}
```

Do not add `include`, `files`, `references` or `compilerOptions` here. Anything
that applies to every file belongs in the base.

## 4. Pitfalls found in the reference workspace (do NOT replicate)

1. `moduleResolution` was `bundler` in the base but `node` in one child config.
   Keep one value.
2. `strict` and `forceConsistentCasingInFileNames` were repeated in several
   configs. Set them once, in the base.
3. The base used `lib: es2020` with `target: es2022`, and carried
   `ignoreDeprecations` and `experimentalDecorators` that nothing needed.
4. A hand-copied `paths` block was duplicated in child configs. Define `paths`
   in one place only (the base), when the implementation needs it.

## 5. Definition of done

- Only `tsconfig.base.json` and `tsconfig.json` were created or changed.
- `tsconfig.base.json` contains `"paths": {}`.
- `tsconfig.json` extends the base and repeats none of its compiler options.
- `npx tsc --noEmit -p tsconfig.json` runs without configuration errors.
- Report any deviation from this prompt. Do not hide failures.
