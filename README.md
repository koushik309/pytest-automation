# Pytest Automation — completed learning exercises

**Status: completed learning scope.** Examples of Python test automation and behavior-driven development, not an application test framework for a production system.

## Topics

- Basic assertions, type checks, arithmetic, strings and exception assertions.
- Fixtures for reusable test data.
- Smoke and sanity markers for selective test execution.
- pytest-bdd scenarios and Gherkin scenario outlines using Given/When/Then steps and example tables.
- Strict expected failures (`xfail`) preserve intentional incorrect assertions as teaching examples. An unexpected pass fails the run.

## Run locally

```bash
git clone https://github.com/koushik309/pytest-automation.git
cd pytest-automation
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
python -m pytest -ra
python -m pytest -m smoke
python -m pytest Pytest_topics/bddpytest -v
```

On Windows activate with `.venv\Scripts\Activate.ps1`. The pytest importlib mode avoids conflicts between identically named test modules.

## Automated validation

GitHub Actions installs pinned dependencies and runs the full suite on pushes, pull requests and manual dispatch. JUnit XML is uploaded as an artifact. Consult the actual run for the test outcome. This closes the educational scope; it is not a claim of application coverage or enterprise readiness.
