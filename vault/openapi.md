# OpenAPI export: openapi.py

Create `openapi.py` for a card vault service: a script that writes the vault API's OpenAPI document to a committed YAML file. See `README.md` in this prompt set for shared conventions. Follow this project's conventions for layout, naming, docstrings and tests. Place it in the vault package, for example `vault/openapi.py`.

Build `app.md` (and everything it needs) first. This module needs PyYAML.

## 1. The module

Module docstring: the document is built from the app itself, so it cannot disagree with the code. A test fails if the committed file is out of date. Regenerate it with a make target (add `openapi: python -m <package>.vault.openapi` to the Makefile, or the project's task runner).

Imports: `sys`, `Path`, `yaml`, and from the vault package `create_app`, `FakeKMS`, `VaultService`, `Store`.

- `SPEC_PATH = Path(__file__).resolve().parents[N] / "docs" / "vault-api.openapi.yaml"` (choose `N` so it lands at the project root, and any docs folder you prefer) with docstring "Where the committed document lives."
- `build_spec() -> dict`: `app = create_app(VaultService(FakeKMS(), Store(), b"\0" * 32))` then `return app.openapi()`. The app is created on an empty vault: documenting the routes needs no tenants and no database.
- `render(spec: dict) -> str`: `yaml.safe_dump(spec, sort_keys=False, allow_unicode=True, width=100)`. Keeps the order the app produced, ends with a newline.
- `main(argv: list[str] | None = None) -> int`: `args = sys.argv[1:] if argv is None else argv`; target is `Path(args[0])` if given, else `SPEC_PATH`. Create the parent directory, write `render(build_spec())` as UTF-8, print `wrote <target>`, return `0`.
- `if __name__ == "__main__": raise SystemExit(main())`.

Requirements:

- The fixed `b"\0" * 32` fingerprint secret is only for documentation, never for real data. Say so in a comment.
- Google-style, Sphinx-friendly docstrings; full type hints.

## 2. Tests

`unittest.TestCase`:

- `build_spec()` returns a dict with `openapi`, `info`, and all eight routes under `paths`.
- `render(build_spec())` ends with a newline and parses back with `yaml.safe_load` to an equal dict.
- `main([str(tmp_path)])` writes the file, returns `0`; use `tempfile` for the path.
- **Drift test:** the committed file at `SPEC_PATH` equals `render(build_spec())`. If it differs, fail with a message telling the developer to run the make target.
- The rendered document contains no card number (scan for 13 to 19 digit runs).

After writing the module, run the make target once and commit the generated file so the drift test passes.

## Done when

- The module, the make target, the generated document and the tests exist and follow the project's lint and format config.
- The test suite passes, and you've run it to confirm.
- Summarize the files you created.
