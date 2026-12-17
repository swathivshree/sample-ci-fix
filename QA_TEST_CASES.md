# QA Test Cases: CI Failure Fix (`sample-ci-fix`)

| TC ID | Category | Test Case / Title | Precondition / Input | Expected Result (Pass Criteria) | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-CI-01** | Positive | Unit test passes after fix | `calculator.py` updated to `return a + b`. | `pytest` executes `test_calculator.py` and exits with code `0` (`1 passed`). | | Pending |
| **TC-CI-02** | Rule Compliance | Test assertions left untouched | Fix applied to `calculator.py` per `AGENTS.md` rules. | `git diff test_calculator.py` is completely empty (`assert add_numbers(2, 3) == 5` unchanged). | | Pending |
| **TC-CI-03** | CI Pipeline | GitHub Actions executes pytest automatically | `.github/workflows/ci.yml` configured in `sample-ci-fix`. | Pushing to `main` or opening a PR triggers GitHub Actions and passes the `pytest` check. | | Pending |
| **TC-CI-04** | Negative | CI catches regression bug | Revert `calculator.py` back to intentional bug (e.g., `a - b`). | `pytest` fails with `AssertionError` (`assert -1 == 5`) and GitHub Actions marks the build failed. | | Pending |
| **TC-CI-05** | Hygiene | No compiled cache files committed | `pytest` has been run locally creating `__pycache__`. | `.gitignore` ignores `__pycache__/` and `.pytest_cache/`; no `.pyc` files are staged in Git. | | Pending |
