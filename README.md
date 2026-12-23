# Hi, I'm Pinku 👋

I like turning small ideas into working programs — one commit at a time.

Right now I'm learning **C**, **Flutter** and **Python**, building
command-line tools to understand how software works under the hood,
mobile apps for Android and iPhone from one codebase, and web apps —
including my own open-source AI agent.

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

[![X](https://img.shields.io/badge/X-@PinkuMeher_-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/PinkuMeher_)

## 🚀 Featured projects

### [📎 Openclippy — your own autonomous AI agent](https://github.com/PinkuMeher/openclippy)

*It looks like you're trying to get things done. Let me do them.*

An open-source, self-hostable AI agent web app: give it a task in plain
language and it plans, searches and browses the web, runs code, creates
downloadable files, and delivers a final answer with citations — with a
live execution timeline and an animated paperclip assistant named Clip.
Bring your own key (OpenAI, Claude, Gemini, Ollama, or any
OpenAI-compatible model); your keys stay on your server, encrypted.
v0.2 adds a Telegram channel, an MCP client, and a skills system.

**What it shows:** a real plan → tool → observe agent loop with a
planner and self-review critic, Next.js + FastAPI full-stack design,
encrypted BYOK credentials, SSE streaming, sub-agent delegation,
scheduled tasks, and 48 backend tests.

### [🎬 YT Playlist Downloader](https://github.com/PinkuMeher/yt-playlist-downloader)

Paste a playlist link, see every video, and download them one by one —
or the whole playlist as a ZIP. Flask + yt-dlp web app, and it can also
run free from GitHub Actions, straight from a phone.

**What it shows:** Flask routes and JSON APIs, background jobs with
progress polling, streaming ZIP downloads, and input validation.

### [🌱 Focus Garden — grow a plant, grow your focus](https://github.com/PinkuMeher/focus-garden)

A study timer where your plant grows while you focus and wilts when
you leave the app. Face-down phone = deep focus mode. Streaks, stats
and a garden of every plant you've grown — Android and iPhone.

**What it shows:** app lifecycle detection, accelerometer-based
behaviour tracking, on-device persistence, procedural drawing.

### [✅ TaskFlow — a tiny task manager in C](https://github.com/PinkuMeher/taskflow-c)

A fast, dependency-free terminal task manager with priorities, due
dates, search, and stats — plus safe file saving so your tasks never
get corrupted.

**What it shows:** structs and dynamic memory, file handling, string
parsing, sorting with `qsort`, a Makefile, and end-to-end tests.

```sh
./taskflow add "Finish C homework" --priority high --due 2026-12-31
./taskflow list
```

### [🔍 dupfind — find duplicate files, safely](https://github.com/PinkuMeher/dupfind-c)

A tiny C tool that scans a folder and shows which files are identical
copies — and how much space the extras take. It only reports and never
deletes, so it's safe to run anywhere.

**What it shows:** recursive directory traversal, hashing files in
chunks, grouping by size before hashing for speed, and designing a
tool that's safe by default.

```sh
./dupfind ~/Downloads
./dupfind . --min-size 1MB
```

## 🌱 What I'm learning

- Pointers and manual memory management in C
- Flutter & Dart for Android + iPhone apps from one codebase
- Python web apps with Flask and FastAPI, and Next.js frontends
- How AI agents work: tool calling, planning, MCP, and skills
- Data structures: arrays, linked lists, stacks, and queues
- Writing clean READMEs and tests for every project

## 🎯 Goals

- Build one solid project at a time and finish what I start
- Write code that someone else can read, build, and run
- Keep showing up — consistency beats intensity

---

*Thanks for stopping by. Feel free to look around my repositories and
see what I'm building next.*
