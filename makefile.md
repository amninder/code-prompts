# Makefile targets

Add these targets to the project `Makefile`. Replace `<package>` with the top-level source package and `<requirements>` with the dev requirements path. Keep a `## description` comment on each target so `make help` can list it.

```make
.PHONY: help init clean clean-pyc clean-test lint test coverage
.DEFAULT_GOAL := help

help: ## show this help
	@grep -E '^[a-zA-Z0-9_-]+:.*?## ' $(MAKEFILE_LIST) | awk -F':.*?## ' '{printf "  %-14s %s\n", $$1, $$2}'

init: ## install dev requirements into the active virtualenv
	pip install -r <requirements>

test: ## run tests with the active Python
	pytest

coverage: ## run tests and report code coverage
	pytest --cov=<package> --cov-report=term-missing

lint: ## check style with ruff
	ruff check .

clean: clean-pyc clean-test ## remove Python and test artifacts

clean-pyc: ## remove Python file artifacts
	find . -name '*.pyc' -not -path './.git/*' -exec rm -f {} +
	find . -name '__pycache__' -not -path './.git/*' -exec rm -fr {} +

clean-test: ## remove test and coverage artifacts
	rm -fr .pytest_cache .ruff_cache htmlcov/
	rm -f .coverage coverage.xml
```

Rules:

- `make test` is the single entry point for running the suite. Use it, not ad-hoc `pytest` calls, when reporting results.
- Run `make lint` and `make test` before finishing any change.
- Makefile recipes must be indented with tabs, not spaces.
- Add project-specific checks (a secrets scan, doc build, schema generation) as extra targets with `##` comments.
