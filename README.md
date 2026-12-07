# birchcast

Publish and manage podcasts on a [Birchcast](https://birchcast.app) server from your Mac's
command line. Write your show notes in a Markdown file, point it at your audio, and `birchcast`
creates the episode, uploads the files, and publishes it (or schedules it, or leaves it as a draft
for you to check first).

It also runs as an MCP server, so an AI agent can do all of the same things with your login.

## Install

```sh
brew install mattbirchler/tap/birchcast
```

Works on Apple silicon and Intel Macs.

## Sign in

```sh
birchcast login --url https://birchcast.app
```

That opens your browser to approve a short code. Your token is saved in `~/.config/birchcast`, so
you only do this once per computer. For scripts, set `BIRCHCAST_URL` and `BIRCHCAST_TOKEN` instead
(make a token under API tokens in the admin).

## Publish an episode

A notes file is Markdown with front matter at the top:

```md
---
title: Episode title
audio: episode.mp3
---
Show notes in Markdown.
```

Then:

```sh
birchcast publish notes.md --dry-run    # see what would happen
birchcast publish notes.md              # upload and stop at a draft
birchcast publish notes.md --now        # upload and publish
birchcast publish notes.md --at 2026-12-10T09:00:00-06:00   # schedule it
```

Paths in the front matter are relative to the notes file. Running `publish` again on the same file
updates that episode instead of making a new one.

A few things worth knowing:

- Chapters embedded in your audio file are used as-is, including each chapter's link and image.
  Birchcast never edits the chapters inside your file.
- Add `transcript: episode.vtt` (SRT or VTT) to include a transcript. Leave it out and, if your
  server has a transcription worker, run `birchcast episodes process <episode>` to have one made.
- `--post`, `--post-mastodon` and `--post-bluesky` set the text of the social posts that go out
  when the episode is live.
- If you belong to more than one show, pass `--show <slug>` or add `show:` to the front matter.

## Everything else

```sh
birchcast whoami                 # who you're signed in as, and your shows
birchcast episodes list          # a show's episodes
birchcast episodes publish <id>  # publish a draft
birchcast stats                  # downloads by day, episode, app and country
birchcast validate               # check the live feed
birchcast export myshow          # download a full archive of a show
birchcast --help                 # every command
```

Add `--json` to any command for machine-readable output.

## Use it from an AI agent

`birchcast mcp` runs an MCP server over stdio, signed in as you. Add it to your agent's config as
a command:

```json
{
  "mcpServers": {
    "birchcast": { "command": "birchcast", "args": ["mcp"] }
  }
}
```

## About this repository

This repository hosts releases of the `birchcast` binary. The full API and MCP docs are on your
server at `/docs` (for example https://birchcast.app/docs).
