## 0.4.1 (2026-12-23)

Tag `v0.4.1`, [release notes](https://github.com/m4bwav/fetchwright/releases/tag/v0.4.1).

- `fetchwright.py --version`, the `fetchwright` field of the JSON record and the User-Agent say the plugin's version. They had fallen behind: 0.3.1, 0.3.2 and 0.4.0 all said 0.2.3, so a check on that field sees a jump.
- `yt.py --help` explains its two commands, and every option has a text.

## 0.4.0 (2026-12-23)

- New script `pagedata.py`: reads the JSON a page carries in its HTML. See [Page data](Page-Data).

## 0.3.0 to 0.3.2 (2026-11-17 to 2026-12-05)

- New script `yt.py`: a YouTube video as text with time links. See [YouTube videos](YouTube-Videos).
- Shorter skill descriptions, which every session loads.

## 0.2.1 and 0.2.2 (2026-10-31 to 2026-11-15)

- `--json` with `--max-chars` always parses. The text fields are shortened inside the record, which then carries `"truncated": true` and `chars_before_truncation`. Before, the output was cut in the middle.

Nothing to do when you upgrade from 0.2.0, unless a program of yours looks for the old line `[cut at N characters of M`.

## 0.2.0 (2026-10-16)

Tag `v0.2.0`, [release notes](https://github.com/m4bwav/fetchwright/releases/tag/v0.2.0).

- A 429 that names one model's own quota (the free tier gives `gemini-3.8-flash` 20 requests a day) moves to the next model, which is then used for the rest of the run. The run stops with exit 3 only when every model's quota is spent, or at any other 429.
- Nothing else changed: same commands, same JSON record, same exit codes.

Upgrading: update the plugin (`claude plugin update fetchwright@<marketplace>`). If you put the slower model first to save the other's quota, keep doing so with `--models` or `FETCHWRIGHT_MODELS`.

## 0.1.0 (2026-10-15)

The first release. Tag `v0.1.0`, [release notes](https://github.com/m4bwav/fetchwright/releases/tag/v0.1.0), [CHANGELOG](https://github.com/m4bwav/fetchwright/blob/main/CHANGELOG.md).

There is nothing to upgrade from. Later releases will list here what changed in the commands, the JSON record and the exit codes, with the steps to move across.

## Things likely to change

These depend on Google, not on fetchwright, and were true on 2026-10-15:

- **The default models.** `gemini-3.8-flash` and `gemini-3.5-flash-lite`. Set your own with `--models` or `FETCHWRIGHT_MODELS` without waiting for a release. The paid price of `gemini-3.8-flash` doubles on 2027-01-01, per Google's pricing page.
- **The response shape.** The Interactions API's steps (`url_context_call`, `url_context_result`, `model_output`) and the `usage` fields. A change there shows as pages "not read" with an unparsed answer, or as missing token counts.
- **Retrieval statuses.** Anything new is listed under `new_statuses`.
