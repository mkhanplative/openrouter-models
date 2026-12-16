# openrouter-models

The model mapping for the Plative `or` and `oc` launchers
(`Plative/openrouter-setup`). One file, `models.conf`, is fetched at launch,
so a change here reaches every machine on its next `or` or `oc` — no git pull.

## Editing

Edit `models.conf` and commit. Take effect within a few minutes (GitHub caches
raw responses briefly).

- Values are model references, used exactly as written.
- `slug:floor` selects OpenRouter's cheapest upstream provider. A bare `slug`
  uses OpenRouter's own routing. Your launcher's built-in fallback always adds
  `:floor`.
- Required keys: `haiku`, `sonnet`, `opus`, `oc_workhorse`, `oc_plumbing`,
  `oc_deep`.
- Optional keys: `oc_workhorse_limit`, `oc_plumbing_limit`, `oc_deep_limit`,
  each `{"context":<int>,"output":<int>}`.
- A missing required key, a bad slug, or a malformed limit rejects the whole
  file; every machine keeps its built-in fallback until this file is fixed.

## The haiku value is special

`WebSearch` and `WebFetch` run on the haiku alias, so it must be a slug inside
the workspace guardrail allowlist. A slug outside that list does not break the
session — it breaks those two tools with `0 endpoints out of N requested are
available`, which is easy to miss. Check the allowlist before changing haiku.

## Blast radius

This file decides which model sees every session's prompts and code. There is
no signature and no review beyond this repo's history, so a mistake here
reaches everyone on their next launch. To stop using it locally:

```sh
OR_MODELS_OFFLINE=1 or
```

`OR_DRY_RUN=1 or` prints `or: source remote` when this file was used, and
`or: source fallback` when it was not.
