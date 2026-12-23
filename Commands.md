This page is about `fetchwright.py`: two commands, `check` and `read`. The other two scripts have pages of their own: [Page data](Page-Data) (`pagedata.py`, the JSON inside a page) and [YouTube videos](YouTube-Videos) (`yt.py`).

The outputs come from fetchwright 0.4.1 run against a stand-in for Google's API, with sample content (see [Home](Home)).

## Usage

```sh
python fetchwright.py --help
```

<!-- outputs: check -->
```text
usage: fetchwright [-h] [--version] {check,read} ...

Read pages other fetchers cannot, through Gemini's URL context tool.

positional arguments:
  {check,read}
    check       is a key set, and which models answer (one tiny request per
                model)
    read        read one or more public pages

options:
  -h, --help    show this help message and exit
  --version     show program's version number and exit
```

```sh
python fetchwright.py --version
```

```text
fetchwright 0.4.1
```

## check

```sh
python fetchwright.py check --help
```

<!-- outputs: check -->
```text
usage: fetchwright check [-h] [--models MODELS] [--no-call]
                         [--timeout TIMEOUT] [--json]

options:
  -h, --help         show this help message and exit
  --models MODELS    comma-separated, first is tried first (default
                     gemini-3.8-flash,gemini-3.5-flash-lite or
                     FETCHWRIGHT_MODELS)
  --no-call          only look for the key; send nothing
  --timeout TIMEOUT  seconds per request (default 90)
  --json             print the report as JSON
```

- Without `--no-call` it sends one request per model ("Reply with the word OK.", no URL tool) and reports which answer. It stops early on a refused key or a 429.
- `--timeout` defaults to 90 seconds for `check`.
- Exit 0 when a key is found and, with calls, at least one model answers. Exit 4 with no key, or when every model refused the key. Exit 5 when every model was unavailable.

With no key set:

```sh
python fetchwright.py check --no-call
```

<!-- outputs: check -->
```text
fetchwright 0.4.1
key: not set (GEMINI_API_KEY)
```

That exits 4. With a key, see [Getting started](Getting-Started#check-the-key).

## read

```sh
python fetchwright.py read --help
```

<!-- outputs: check -->
```text
usage: fetchwright read [-h] [--thread | --page] [--verbatim | --digest]
                        [--max-comments MAX_COMMENTS] [--models MODELS]
                        [--timeout TIMEOUT] [--gap GAP] [--json] [--out OUT]
                        [--max-chars MAX_CHARS] [--save-raw DIR]
                        URL [URL ...]

positional arguments:
  URL                   a public page or thread; one request each

options:
  -h, --help            show this help message and exit
  --thread              read as a discussion thread: title, post, comments
  --page                read as a page: title and main text
  --verbatim            ask for the text word for word (threads do by default;
                        long pages are often blocked as recitation, then
                        fetchwright retries as a digest)
  --digest              ask for a faithful account instead of quotes (pages do
                        by default)
  --max-comments MAX_COMMENTS
                        ask for at most N comments (cuts output tokens)
  --models MODELS       comma-separated model list; the next is tried on 5xx,
                        404 or a dropped connection
  --timeout TIMEOUT     seconds per request (default 120)
  --gap GAP             seconds between URLs (default 5)
  --json                print one JSON record per URL
  --out OUT             write the output to this file instead of stdout
  --max-chars MAX_CHARS
                        cut stdout here (0 for no limit)
  --save-raw DIR        keep each raw response here (page text: keep it out of
                        repositories)
```

| option | what it does |
|---|---|
| `--thread`, `--page` | Force the shape. Without either, a `reddit.com/.../comments/...` URL or a Hacker News `item` URL reads as a thread, anything else as a page. |
| `--verbatim`, `--digest` | Word for word, or a faithful account. Threads default to word for word, pages to a digest. See [How pages are read](How-Pages-Are-Read#threads-and-pages). |
| `--max-comments N` | Asks the model for at most N comments. Fewer comments means fewer output tokens, which are most of the cost of a thread. |
| `--models a,b` | The model list, tried in order. Default `gemini-3.8-flash,gemini-3.5-flash-lite`, or `FETCHWRIGHT_MODELS`. |
| `--timeout S` | Seconds per request, default 120. |
| `--gap S` | Seconds between URLs, default 5. One request per URL. |
| `--json` | One JSON record per URL (a list when there are several). The fields are on [How pages are read](How-Pages-Are-Read#the-json-record). |
| `--out FILE` | Write everything to FILE (UTF-8, LF) and print one line saying so. Not cut. |
| `--max-chars N` | Keep what goes to stdout to N characters, default 25,000; 0 for no limit. |
| `--save-raw DIR` | Keep each raw API response as JSON in DIR. They hold page text: keep them out of repositories. |

JSON on stdout keeps to the same limit and still parses: the page's text is shortened inside the record until it fits, and the record says so. Use `--out FILE` or `--max-chars 0` for all of it.

```sh
python fetchwright.py read https://www.reddit.com/r/examplesub/comments/1abc234/ --json --max-chars 900
```

ends with:

<!-- outputs: check -->
```text
 "body": "",
 "body_removed": false,
 "comments": [
  {
   "text": "",
   "author_is_op": false
  },
  {
   "text": "",
   "author_is_op": true
  },
  {
   "text": "",
   "author_is_op": false
  }
 ],
 "dropped": {
  "placeholder": 1,
  "lone_token": 1,
  "empty": 0
 },
 "truncated": true,
 "chars_before_truncation": 186
}
```

### A page that was not read

```sh
python fetchwright.py read https://example.org/article
```

When Google could not retrieve the page:

```text
# https://example.org/article
url: https://example.org/article
model: gemini-3.8-flash  mode: page  style: digest  (the model's account, not quotes)
retrieval: error https://example.org/article
tokens: page 300, output 410, total 900
NOT READ: Not able to browse the provided URL.
```

The `style` line names the style that was asked for, even when nothing was read.

## Messages and streams

The page text, `check`'s report and the `wrote FILE` line go to stdout. Errors that end the run go to stderr:

```sh
python fetchwright.py read https://www.reddit.com/r/examplesub/comments/1abc234/
```

with no key set:

```text
No Gemini API key: set GEMINI_API_KEY (the fetchwright-setup skill walks through it).
```

On a 429 that names one model's own quota (Google's message says "per day" or "for model"), fetchwright moves to the next model and skips the spent one for the rest of the run (since 0.2.0). Any other 429, or a quota 429 when every model's quota is spent, stops the run at once, even with more URLs to go, and prints the records it already has:

<!-- outputs: check -->
```text
rate limited (429): Resource has been exhausted. Stopped: wait before trying again, and check the quota in AI Studio.
```

A URL that is not http or https:

```sh
python fetchwright.py read file:///etc/hosts
```

```text
not an http(s) URL: file:///etc/hosts
```

## Exit codes

| code | meaning |
|---|---|
| 0 | every URL was read |
| 1 | at least one page was not read (the record says why) |
| 2 | bad arguments, or a URL that is not http or https |
| 3 | rate limited (HTTP 429), or every model's daily quota spent: the run stopped |
| 4 | no key, the key was refused (400 "API key not valid", 401, 403), or payment needed (402) |
| 5 | every model was unavailable (5xx, 404 or a dropped connection) |

## Environment variables

| variable | used for |
|---|---|
| `GEMINI_API_KEY` | the key (preferred) |
| `GOOGLE_API_KEY` | the key, when `GEMINI_API_KEY` is not set |
| `FETCHWRIGHT_MODELS` | the default model list, comma-separated |

On Windows, when neither key variable is in the environment, fetchwright reads them from the user environment in the registry (`HKCU\Environment`). That finds a key set with `setx` after the shell started.

fetchwright writes no files of its own: only `--out` and `--save-raw` write, and only where you say.
