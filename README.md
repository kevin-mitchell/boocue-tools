# boocue-tools: run your own Boo Cue server

Boo Cue gets every film from a server, and the server does not have to be ours. If a
film you want is not in the [catalog](https://www.boocue.com/films/), if our server is
ever offline, or if we ever stop adding films, you can serve films yourself and point the
app at your own address.

A server is a folder of static files on any HTTPS host. This repository has everything you
need to make one, apart from two tools you install yourself. Why you might want to, and how
the pieces fit together, is at [boocue.com/self-host](https://www.boocue.com/self-host/).

## What's here

| | |
|---|---|
| [`fingerprint.sh`](fingerprint.sh) | Turns a film's audio into the fingerprint file the app listens for. |
| [`example/`](example/v1/movies/index.html) | A working server with one made-up film, laid out exactly as it should be hosted. Copy it and replace its contents. |
| [`openapi.yaml`](openapi.yaml) | The API reference (OpenAPI 3.1): every request the app makes and every field it reads, including which ones are optional. |

**Read the API reference before writing your own files.** `openapi.yaml` opens offline in
any OpenAPI viewer, and the same spec is browsable at [boocue.com/api](https://www.boocue.com/api/).
This page only explains how to put the pieces together.

## What you need

- **A Mac.** Fingerprints are Apple ShazamKit catalogs, and only macOS can make them.
  Apple's `shazam` command comes with recent versions of macOS. Run `shazam --help` to
  check you have it.
- **[ffmpeg](https://ffmpeg.org)**, to get the soundtrack out of a video file. With
  [Homebrew](https://brew.sh): `brew install ffmpeg`.
- **Somewhere to host files over HTTPS.** iOS will not let the app use a plain `http://`
  address.

## 1. Get the audio

```
ffmpeg -i film.mkv -map 0:a:0 -vn -c:a aac -b:a 128k film.m4a
```

`0:a:0` is the file's first audio track. If it has several (`ffmpeg -i film.mkv` lists
them), pick the language people will watch in: an English fingerprint never matches a
French screening. Make one fingerprint per language if you want more than one.

**Do not trim anything off the start.** Every scare time is measured from the first
second of this file.

## 2. Fingerprint it

```
./fingerprint.sh film.m4a example_film_2026.shazamcatalog
```

This takes a few minutes for a feature film. A single ShazamKit fingerprint silently stops
matching after about 35 minutes, so the script fingerprints the audio in overlapping
15-minute pieces. It tags each piece with the second it starts at, in a property named
`ajsSegmentOffset`, which the app adds back. That property is the only part of the file
that is specific to Boo Cue. The script's comments explain the details.

When it finishes, it prints the `fingerprints` entry for step 3, with the file's SHA-256
hash and size already filled in.

## 3. Write down the scares

Copy [`example/`](example/v1/movies/index.html) and edit two files:

- **`v1/movies/<movie_id>/index.html`**: the film. Paste in the `fingerprints` entry from
  step 2, then list the scares. Each scare is the number of seconds from the start of
  `film.m4a`, and the fastest way to find them is to play that exact file and note the
  times. Rename the folder to your `movie_id`.
- **`v1/movies/index.html`**: the catalog, with one entry per film. Keep `scare_count` and
  `updated_at` in step with the film's file. The app re-downloads a film it has cached when
  that film's `updated_at` changes.

The [API reference](openapi.yaml) explains every field. Put the
`.shazamcatalog` from step 2 in `v1/catalogs/`, where the film's `path` says it is.

**Why the files are named `index.html` when they hold JSON:** the app requests
`/v1/movies` and also `/v1/movies/<movie_id>`, so `movies` has to be a folder. Static
hosts answer a request for a folder with its `index.html`. The app reads the contents as
JSON whatever the file is called.

## 4. Host it

Upload the folder's contents so that `v1/` sits at the root of your site. Any static host
that serves `index.html` for a folder works: GitHub Pages, Netlify, Cloudflare Pages, or
your own nginx.

To check it, open `https://your.host/v1/movies` in a browser. If you can read your
catalog, so can the app. No login or API key is needed: the app sends its key only to Boo
Cue's own server.

## 5. Point the app at it

In Boo Cue, open **Settings → Advanced → Catalog server** and type `https://your.host`,
without `/v1`. It saves as you type. Search for your film to try it: if your server does
not answer, the search says so and names your server. Clear the field to go back to ours.

## Going further

Everything optional in the contract makes a server nicer without being required. That
includes search, `ETag`/`If-None-Match` and changes-since queries. A static folder
ignores all of them, and the app copes; search then simply finds nothing that the catalog
did not already list. If you write a real server, the [API reference](openapi.yaml)
describes what each option should do.
