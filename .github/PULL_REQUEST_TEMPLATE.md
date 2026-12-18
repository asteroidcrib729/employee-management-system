# Pull Request

## Summary

<!-- Briefly describe what changed and why. -->

## Type of Change

- [ ] Bug fix
- [ ] Feature / enhancement
- [ ] Documentation / diagram update
- [ ] Security / dependency update
- [ ] CI / tooling / repository hygiene

## Checklist

- [ ] `unittest` suite passes (`python -m unittest discover -s tests -v`)
- [ ] Coverage remains at or above 85%
- [ ] `ruff check .` and `ruff format --check .` pass
- [ ] `python scripts/validate_repository.py` passes
- [ ] `markdownlint-cli2` passes (if Markdown files changed)
- [ ] No secrets, `.env.*` files, tokens, or real employee data are included
- [ ] Documentation updated where behavior, schema, or setup changed
