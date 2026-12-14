Karva documentation pilot
=========================

Run ``uv run --group=dev python -m karva_docs`` from the repository root to check the existing Sybil examples with Karva.
The command generates temporary native test modules and removes them after the run.
It shares the parser configuration exported by ``conftest.py``.

The existing pytest suite remains required, including its coverage and runtime type checks.
The Karva command currently validates documentation examples only.
Karva reports each example separately.
Examples run in source order and can use names defined earlier in the same document.
Karva reports locations in the generated Python modules.
