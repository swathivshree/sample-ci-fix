# AGENTS.md — CI Failure Fix

## Goal
Diagnose and fix the failing unit test in `test_calculator.py` so `pytest` passes cleanly.

## Rules
- Run `pytest` to verify the fix.
- Fix the implementation bug in `calculator.py`; do NOT delete or alter assertions in `test_calculator.py` to force a pass.