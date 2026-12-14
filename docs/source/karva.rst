Karva documentation pilot
=========================

Run ``uv run --group=dev python -m karva_docs`` from the repository root to check the existing Sybil examples with Karva.
The command generates temporary native test modules and removes them after the run.
It shares the parser configuration exported by ``conftest.py``.

The existing pytest suite remains required, including its coverage and runtime type checks.
The Karva command currently validates documentation examples only.
Each example has a separate result, and examples within a document run in source order with a shared namespace.
Karva reports locations in the generated Python modules.
