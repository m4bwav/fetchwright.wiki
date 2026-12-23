`yt.py` turns a YouTube video into text you can cite. It has two commands, and each takes its own route to the video.

```sh
python yt.py --help
```

```text
usage: yt.py [-h] COMMAND ...

yt.py: a YouTube video as a citable document: title, description links,
chapters and a timestamped transcript.

positional arguments:
  COMMAND
    read      print the title, the description's links, the chapters and a
              transcript with a time link on every paragraph
    clip      ask Gemini about a span of up to two minutes; it reads the
              screen as well as the speech

options:
  -h, --help  show this help message and exit
```

## read: a transcript with time links

```sh
python yt.py read "https://www.youtube.com/watch?v=abcDEF123_-" --route ytdlp
```

```markdown
# A made-up tutorial

Example Channel · 20260101 · 3:20 · https://www.youtube.com/watch?v=abcDEF123_-

## Links in the description

- https://example.org/model

## [0:00](https://www.youtube.com/watch?v=abcDEF123_-&t=0s) Intro

[0:00](https://www.youtube.com/watch?v=abcDEF123_-&t=0s) Today we set up tiled upscaling. You need the model file from the first link.

## [1:00](https://www.youtube.com/watch?v=abcDEF123_-&t=60s) Settings

[1:01](https://www.youtube.com/watch?v=abcDEF123_-&t=61s) Open the node settings. Set the tile size to 512 and the overlap to 64.

## [2:00](https://www.youtube.com/watch?v=abcDEF123_-&t=120s) Result

[2:05](https://www.youtube.com/watch?v=abcDEF123_-&t=125s) The render took ninety seconds.

_Automatic captions: names and jargon may be misheard; check against the video before quoting._
```

This is what the script prints for a made-up video. Every paragraph starts with a link to the second it was said.

`read` uses [yt-dlp](https://github.com/yt-dlp/yt-dlp), from your PATH or through `uvx`. YouTube's terms do not allow automated downloads, so the script never takes this route by itself. You opt in with `--route ytdlp`, or for good with `FETCHWRIGHT_YT_ROUTE=ytdlp`. Without either it stops and says why.

| option | what it does |
|---|---|
| `--route ytdlp` | Opt in to yt-dlp for this call. |
| `--lang de` | The caption language, default `en`. |
| `--json` | The same as JSON. |

Automatic captions mishear names and often round numbers. Check a figure against a written source before you use it.

## clip: ask about a short span

<!-- snippets: skip (live call to Google; not run by the verification) -->
```sh
python yt.py clip "https://www.youtube.com/watch?v=abcDEF123_-" 1:00-1:40 "Which settings are on the screen?"
```

Gemini watches the span, reads the screen as well as the speech, and answers. It needs a Gemini API key ([Getting started](Getting-Started#get-a-key)) and takes 2 to 4 minutes. Keep a span to two minutes: on 2026-11-17 one of eight minutes got no answer in 600 seconds. Find the span in the chapters that `read` prints.

## When it stops

A 429 from YouTube or from Gemini ends the run with advice. The script never retries: wait an hour, or use the other command.

## Environment variables

| variable | used for |
|---|---|
| `FETCHWRIGHT_YT_ROUTE` | `ytdlp` makes yt-dlp the default route of `read` |
| `FETCHWRIGHT_YT_MODEL` | the model `clip` asks, default `gemini-3.8-flash` |
| `GEMINI_API_KEY` | the key for `clip` |
