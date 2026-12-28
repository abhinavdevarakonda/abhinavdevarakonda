# Hi, I'm Abhinav

I'm a backend/infra engineer in Bengaluru. I write mostly Go and Python, and I like
building tools that are fun and provide some pain control.

These days I've been working on `cadr`, a terminal tool that shows what
your code does while it runs (helpful for agents too!). If you're into devtools, TUIs, or
anything that runs locally instead of in someone's cloud, I'd like to hear what
you're working on.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/3-stats.svg">
    <img src="./profile-summary-card-output/github/3-stats.svg" alt="Total stars, commits, pull requests, issues and repositories contributed to" width="340">
  </picture>
</p>

## cadr

Your codebase, while it runs. Tree-sitter builds a graph of your files,
functions and endpoints. Small runtime probes stream real function calls back
over a Unix socket. A terminal UI paints live traffic on top of that graph, so a
request you fire off shows up as a hot path through your own code. There's a CLI
and an MCP server as well, so an agent can ask the same questions. Nothing
leaves your machine.

<p align="center">
  <img src="https://raw.githubusercontent.com/abhinavdevarakonda/cadr/main/assets/cadr-demo.gif" alt="cadr tracing a running application in the terminal" width="850">
</p>

It's at v0.5.1, so there are still rough edges. If you try it and something
breaks, I'd genuinely like to know.

[repo](https://github.com/abhinavdevarakonda/cadr) / [releases](https://github.com/abhinavdevarakonda/cadr/releases) / [docs](https://github.com/abhinavdevarakonda/cadr/tree/main/docs) / [open an issue](https://github.com/abhinavdevarakonda/cadr/issues)

## Other things I've built

| Project | What it is |
|---|---|
| [yicio (wip)](https://github.com/abhinavdevarakonda/yicio) | A personal front end for Lidarr. Artist portraits and biographies, producer and feature credits that connect one artist to another, playlists you can style yourself, a release calendar, and pages that still work when the network is down. Python and FastAPI behind a Svelte front end. |
| [dotfiles](https://github.com/abhinavdevarakonda/dotfiles) | My daily setup, kept portable across machines. Neovim in Lua, zsh, tmux, sketchybar and aerospace |

## Languages

Go and Python are most of what I write, with Svelte and TypeScript whenever
there's a front end to build. The rest show up now and then.

- **Go** for cadr, crossed, and most small CLIs
- **Python** for the yicio backend, tracing probes, and general tooling
- **TypeScript and Svelte** for the yicio front end
- **C** for small tools written from scratch, and K&R exercises
- **Lua and Shell** for my dotfiles and pain control

## What I work with

Go, Python with FastAPI, SQLite and Postgres, Svelte and TypeScript, Bubbletea,
Tree-sitter, Docker, Linux, Neovim.

## Work

I'm a software engineer at SimplyFi. The short version of what I've shipped
there:

1. A payments and digital worker POC we demoed to a US bank, including a rework
   of the SWIFT code validation path.
2. A hardcoded validation layer that I turned into a generic rule registry. It
   now serves several products instead of one.
3. NLP to SQL and SQL to graph modules, written once and reused across three
   projects.
4. Two AI generated codebases rebuilt into working shape, each with over 100
   passing tests. I'm adding this because everyone knows that's a pain (but cadr helps ;) )

Most of that is internal or client work, so it stays private.

## Contact me

I'm interested in devtools, workflows, and anything music related. Reach out to me if you want to have a chat!

- Email: [absvalla@gmail.com](mailto:absvalla@gmail.com)
