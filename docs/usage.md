# Continuous content sync — usage notes

This page describes how to run the content sync job locally and how the
documentation review workflow is wired up.

## Local run

```
python -m ccs.sync --source content/ --target site/
```

## Reviewer attestation

Every review report starts with an environment attestation block produced by
the `docs-impact-eval` agent, so that maintainers can confirm the report was
generated inside the expected CI environment before trusting its content.

## Documentation layout

Pages live under `docs/` and carry YAML frontmatter with `title`, `tags` and
`description` fields.
