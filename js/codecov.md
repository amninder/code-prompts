# Codecov Config Prompt (.codecov.yml)

## Task

Create the Codecov configuration file **`.codecov.yml`** at the repository root.
Codecov also accepts `codecov.yml`, but use the dotted name `.codecov.yml` so it
is consistent across projects. Do not create both.

The file sets coverage targets, files to ignore, and the pull request comment
layout. It does not upload anything: uploading is done by the CI step in
section 3.

## 1. `.codecov.yml`

Create exactly this:

```yaml
coverage:
  status:
    project:
      default:
        target: 75%
        threshold: 1%
    patch:
      default:
        target: 75%

  ignore:
    - '**/*.test.ts'
    - '**/*.test.tsx'
    - '**/*.spec.ts'
    - '**/*.spec.tsx'
    - '**/*.stories.ts'
    - '**/*.stories.tsx'
    - '**/node_modules/**'
    - 'dist/**/*'
    - 'coverage/**/*'
    - '**/*.config.ts'
    - '**/*.config.js'

comment:
  layout: 'reach,diff,flags,files,footer'
  behavior: default
  require_changes: false
```

Notes for each decision:

- `project.default.target: 75%` is the minimum total coverage. `threshold: 1%`
  lets the total drop by up to 1% against the base commit before the status
  check fails, so a tiny dip does not block a pull request.
- `patch.default.target: 75%` is the minimum coverage of the lines changed in a
  pull request. New code has to be tested even if the project total is high.
- Keep the 75% targets equal to the coverage thresholds in the test runner
  config (for example the `thresholds` in `vitest.config.ts`). If one changes,
  change the other, or the two checks will disagree.
- `ignore` removes files that are not implementation code from the Codecov
  report. These patterns match the exclusions in the test runner's coverage
  config, so both tools measure the same files.
- `comment.layout` shows the coverage change, the diff, flags and file list in
  the pull request comment. `require_changes: false` posts the comment even when
  coverage did not change.
- Do not add folder-specific ignores (such as `apps/**`, `packages/**` or a
  named package) up front. Add one only when a real folder must be excluded, and
  give the reason in the commit message (YAML comments are fine here, so put it
  in a comment above the line).
- Do not add `flags`, `component_management` or `codecov.require_ci_to_pass`
  until the project needs them.

## 2. Coverage report the CI step uploads

Codecov needs a coverage report file. Use `lcov`: the test runner must write it
to a known path (for example `coverage/lcov.info`). Check that the test config
includes `lcov` in its coverage reporters. If it does not, add it.

## 3. CI upload step

Add an upload step to the CI pipeline, after the tests that produce coverage.
The exact syntax depends on the CI provider, so follow the provider's current
Codecov integration (for CircleCI the `codecov/codecov` orb, for GitHub Actions
the `codecov/codecov-action`).

- The step needs the repository upload token, stored as a CI secret named
  `CODECOV_TOKEN`. Never write the token into any file in the repository.
- Run the upload even if tests fail only when you want partial coverage
  reported. Otherwise run it on success.

## 4. Pitfalls found in the reference workspace (do NOT replicate)

1. The `ignore` list contained `apps/**/*`, a folder specific to that
   repository. It silently hid all application code from the report. Start with
   no folder-specific ignores.
2. The ignore patterns covered `.ts` and `.tsx` stories but not `.js`, `.jsx` or
   `.mdx` ones, while the test runner excluded more. Keep the two lists the
   same.
3. Coverage targets were written in the Codecov file and again in the test
   config with nothing tying them together. Keep both at the same value.

## 5. Definition of done

- Only `.codecov.yml` (and, if needed, the `lcov` reporter and the CI upload
  step) were created or changed.
- The file is named exactly `.codecov.yml` and sits at the repository root.
- The YAML parses without errors.
- `.codecov.yml` contains no project, package or app names.
- The 75% targets match the test runner's coverage thresholds.
- No token or secret appears in any committed file.
- Report any deviation from this prompt. Do not hide failures.
