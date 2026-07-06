# Maintainer Notes

This file documents how to update the clean double-blind code release without leaking private paths, author information, paper drafts, logs, or keys.

## Update Workflow

1. Make changes in a temporary working branch or staging directory.
2. Copy only method-relevant code into this clean release.
3. Keep all text in English.
4. Do not copy generated experiment outputs, paper files, private logs, cached API responses, datasets, or embeddings.
5. Do not include absolute local paths, usernames, hostnames, API keys, or access tokens.
6. Run the local checks below before committing.

## Local Checks

```bash
python examples/toy_demo.py
python -m pytest -q
python scripts/check_release.py
```

If `pytest` is not installed, at least run the toy demo and the release checker.

## Files Expected in This Release

Core files:

- `gpkmeans/optimizer.py`
- `gpkmeans/constraints.py`
- `gpkmeans/llm_query.py`
- `prompts/pairwise_constraint_prompt.txt`
- `scripts/run_gpkmeans.py`
- `scripts/generate_constraints.py`
- `examples/toy_demo.py`
- `tests/test_optimizer.py`
- `README.md`
- `requirements.txt`
- `pyproject.toml`
- `LICENSE`

## Do Not Add

- Paper source, reviews, review-response text, or author metadata.
- Private data, local absolute paths, raw LLM logs, or generated results.
- Files containing non-English comments or documentation.
- Any file with credentials or environment-specific configuration.
