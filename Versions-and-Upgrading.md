## 0.1.0 (2026-10-15)

The first release. Tag `v0.1.0`, [release notes](https://github.com/m4bwav/fetchwright/releases/tag/v0.1.0), [CHANGELOG](https://github.com/m4bwav/fetchwright/blob/main/CHANGELOG.md).

There is nothing to upgrade from. Later releases will list here what changed in the commands, the JSON record and the exit codes, with the steps to move across.

## Things likely to change

These depend on Google, not on fetchwright, and were true on 2026-10-15:

- **The default models.** `gemini-3.8-flash` and `gemini-3.5-flash-lite`. Set your own with `--models` or `FETCHWRIGHT_MODELS` without waiting for a release. The paid price of `gemini-3.8-flash` doubles on 2027-01-01, per Google's pricing page.
- **The response shape.** The Interactions API's steps (`url_context_call`, `url_context_result`, `model_output`) and the `usage` fields. A change there shows as pages "not read" with an unparsed answer, or as missing token counts.
- **Retrieval statuses.** Anything new is listed under `new_statuses`.
