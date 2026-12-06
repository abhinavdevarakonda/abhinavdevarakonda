# Abhinav Devarakonda

Backend and systems engineer in Bengaluru. I build tools that make a codebase
readable — execution flow, endpoints, dependencies — mostly in Go and Python.

Currently a software engineer at SimplyFi. `cadr` is what I maintain on my own
time, and it is the work I would want judged first.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/0-profile-details.svg">
    <img src="./profile-summary-card-output/github/0-profile-details.svg" alt="Profile summary" width="100%">
  </picture>
</p>

| | |
|:--:|:--:|
| <picture><source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/3-stats.svg"><img src="./profile-summary-card-output/github/3-stats.svg" alt="Commit and contribution stats" width="100%"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/4-productive-time.svg"><img src="./profile-summary-card-output/github/4-productive-time.svg" alt="Commits by hour" width="100%"></picture> |

---

## Selected work

### cadr — the cadastre for your codebase

A terminal workspace that maps what your code actually does. Tree-sitter builds
a static graph of files, functions and endpoints; zero-dependency runtime probes
stream real function entries and exits over a Unix socket; a TUI overlays live
traffic on that static tree. Ships a trace CLI and an MCP server so agents can
query the same graph. 100% local, no cloud, no agent to install. Crashes are
attributed to the function that owns the failing line.

`Go` · `Tree-sitter` · `Bubbletea` · `MCP` · v0.5.0 · 107 commits

[repo](https://github.com/abhinavdevarakonda/cadr) · [releases](https://github.com/abhinavdevarakonda/cadr/releases) · [docs](https://github.com/abhinavdevarakonda/cadr/tree/main/docs)

| Project | Stack | What it is |
|---|---|---|
| [yicio](https://github.com/abhinavdevarakonda/yicio) | Python, FastAPI, Svelte 5, SQLite | A personal front-end over Lidarr. Artist portraits, a biography, MusicBrainz producer and feature credits that connect one artist to another, authored playlists, a release calendar, and pages that still render with the network unplugged. |
| [dotfiles](https://github.com/abhinavdevarakonda/dotfiles) | Lua, Shell, GLSL | The daily driver, kept portable: Neovim in Lua, zsh, tmux, sketchybar and aerospace, and a Ghostty shader. |

## Languages

Measured by bytes across the repositories I actively maintain, so it reflects
what I write rather than years of coursework sitting in old repos.

| Language | Share | Where it shows up |
|---|---|---|
| Go | 37% | cadr, crossed, small CLIs |
| Python | 35% | yicio backend, tracing probes, tooling |
| TypeScript / Svelte | 10% | yicio frontend |
| HTML / CSS / JavaScript | 14% | crossed client, yicio, sketches |
| Lua / Shell | 2% | dotfiles |
| C | 1% | K&R exercises, small tools from scratch |

## Toolbox

Go, Python (FastAPI), SQLite and Postgres, Svelte and TypeScript, Bubbletea,
Tree-sitter, Docker, Linux, Neovim.

## Work

At SimplyFi, shipped into POC or sign-off:

1. A payments and digital-worker POC demoed to a US bank, with the SWIFT code
   validation path reworked.
2. Converted a hardcoded validation layer into a generic rule registry that now
   serves several products instead of one.
3. NLP-to-SQL and SQL-to-graph modules, built once and reused across three
   projects.
4. Careersuite POC: avatar module, mentor-mentee graphs, OCR and RAG for tutors,
   taken to sign-off alongside the client's frontend team.
5. Two AI-generated codebases rebuilt to a working state, each with 100+ passing
   test cases.

Most of this is internal or client work and stays private.

---

GitHub is the main place I write in public.
