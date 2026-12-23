# Vitest Config Prompt (vitest.config.ts + .config/vitest.shared.ts)

## Task

Create the root Vitest configuration for this project using two files:

1. `.config/vitest.shared.ts`: shared coverage exclusion patterns.
2. `vitest.config.ts` at the repository root: imports from
   `.config/vitest.shared.ts`.

Use Vitest `^3.2.x` with `@vitest/coverage-v8` and `jsdom`, added to the root
`devDependencies`.

**Scope limit:** this prompt covers the root config only. Do **not** add a
`projects` or `workspace` list, and do **not** reference any package, app or
sub-project config (no `./packages/...` or `./apps/...` paths). If sub-projects
are added later, wiring them in is a separate step done at implementation time.

## 1. File layout

```text
.config/
└── vitest.shared.ts   <- exports coverageExcludePatterns
vitest.config.ts       <- root config, imports from .config/vitest.shared.ts
```

## 2. `.config/vitest.shared.ts`

Create exactly this:

```ts
/**
 * Shared Vitest configuration.
 *
 * Holds the coverage exclusion patterns so every Vitest config in the
 * repository can import one list instead of redefining it.
 */

/**
 * File patterns excluded from code coverage. These keep non-implementation
 * files out of the coverage metrics.
 */
export const coverageExcludePatterns = [
  // Test files
  'src/**/*.{test,spec}.{ts,tsx,js,jsx}',

  // Storybook story files (.stories and .story naming)
  'src/**/*.stories.{js,jsx,ts,tsx}',
  'src/**/*.story.{js,jsx,ts,tsx}',

  // Index files (typically only re-exports)
  'src/**/index.{ts,tsx,js,jsx}',

  // TypeScript declaration files
  'src/**/*.d.ts',

  // Configuration files
  'src/**/*.config.{ts,tsx,js,jsx}',

  // Mock files
  'src/**/*.mock.{ts,tsx,js,jsx}',
  'src/**/__mocks__/**',
];
```

## 3. `vitest.config.ts`

Create exactly this at the repository root:

```ts
import { defineConfig } from 'vitest/config';
import { coverageExcludePatterns } from './.config/vitest.shared';

export default defineConfig({
  test: {
    globals: true,
    environment: 'jsdom',
    include: ['src/**/*.{test,spec}.{ts,tsx,js,jsx}'],
    watch: false,
    reporters: ['default'],
    coverage: {
      provider: 'v8',
      reportsDirectory: './coverage',
      reporter: ['text', 'json', 'json-summary', 'html', 'lcov'],
      include: ['src/**/*.{ts,tsx}'],
      exclude: [
        ...coverageExcludePatterns,
        'node_modules/**',
        'dist/**',
        'coverage/**',
        'tmp/**',
        '**/*.d.ts',
        '**/*.js',
        '**/*.cjs',
        '**/*.mjs',
        '**/vite.config.ts',
        '**/vitest.config.ts',
        '**/*.stories.{ts,tsx,js,jsx}',
        '**/*.story.{ts,tsx,js,jsx}',
      ],
      thresholds: {
        lines: 75,
        functions: 75,
        branches: 75,
        statements: 75,
      },
    },
  },
});
```

Notes for each decision:

- `globals: true` matches the `vitest/globals` entry in `tsconfig.base.json`, so
  `describe`, `it` and `expect` type-check without imports.
- `environment: 'jsdom'` is for React component tests. Switch to `node` only if
  the project has no DOM code.
- `include` and the coverage `include` use a generic `src/` path. Adjust them to
  the project's real source folder at implementation time. Do not add
  per-package paths.
- Coverage thresholds are 75% for all four metrics. The run fails below that.
- Do not add `setupFiles`, `alias` or plugin entries unless the project needs
  them. When it does, add them at implementation time.

## 4. Scripts

Add to the root `package.json`:

```json
{
  "scripts": {
    "test": "vitest run",
    "test:coverage": "vitest run --coverage"
  }
}
```

## 5. Pitfalls found in the reference workspace (do NOT replicate)

1. The root config listed a single sub-project in `test.projects`, so coverage
   silently ignored every other project. This prompt keeps `projects` out
   entirely.
2. The coverage `include` was hard-coded to `packages/*/src/**`, which excluded
   apps. Use a neutral `src/**` pattern and adjust it per project.
3. Exclude patterns were copied into each config instead of imported. Always
   import `coverageExcludePatterns` from `.config/vitest.shared.ts`.

## 6. Definition of done

- Only `.config/vitest.shared.ts`, `vitest.config.ts` and the two scripts in
  `package.json` were created or changed.
- `vitest.config.ts` imports `coverageExcludePatterns` from
  `./.config/vitest.shared` and contains no `projects` or `workspace` key.
- No path in the config refers to a package or app folder.
- `yarn test` runs. With no test files it should report that none were found,
  not a configuration error.
- Report any deviation from this prompt. Do not hide failures.
