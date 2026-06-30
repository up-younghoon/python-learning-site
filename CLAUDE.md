# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

An interactive Python learning site (w3schools-style: read explanation → edit and run code in place → take a quiz). The entire app is a **single self-contained HTML file** — no build step, no server, no dependencies to install. Python runs **in the browser** via [Pyodide](https://pyodide.org) (WebAssembly), loaded from a CDN at runtime. Code never leaves the browser; progress is stored only in `localStorage`.

## Running / developing

- **Run**: open the HTML file directly in a browser (double-click, or `start index.html`). There is no dev server, bundler, package manager, or test suite.
- **First load is slow**: Pyodide (~several MB) downloads from the jsDelivr CDN on first open. The status dot turns green (`.dot.ready`) and Run buttons enable only after `loadPyodide()` resolves — an internet connection is required.
- **Deploy**: push to GitHub and enable GitHub Pages (Settings → Pages → Source = `main`). Live demo: https://up-younghoon.github.io/python-learning-site/

## Project context & layout

This is a **teaching project**: a student who knows only Python is learning to build a web service. The teacher delivered a baseline; the student iterates on top of it.

- `learning-site-v2.html` (repo root) — **the active file the student is developing.** An English "13-week curriculum" version (W1–W13). `localStorage` key `w3_python_curriculum_progress`; verbose function names (`runCodeExecution`, `buildQuizSections`, `saveProgressTracking`). This is what new work targets.
- `original-content/` — the **teacher's baseline** delivered to the student. Treat as read-only reference, not something to edit:
  - `index.html` — original Korean MVP, 3 lessons (변수/조건문/반복문), `localStorage` key `coding-hanip-progress`.
  - `핸드북.md` — Korean step-by-step "build this from scratch" handbook (explains the Pyodide / stdout-capture / localStorage / deploy reasoning).
  - `README.md` — Korean project overview + live-demo link.

The v2 file shares the baseline's architecture and CSS palette but its JS is a **standalone rewrite** — there is no shared code with `original-content/index.html`.

## Architecture (applies to both files)

Everything lives in one file: `<style>` (CSS-variable dark theme), static lesson `<section>`s in the markup, then one `<script>`. Key pieces:

- **Lessons** are hardcoded HTML `<section class="lesson" data-lesson="N">` blocks in the sidebar `<nav>` + main area. The active lesson is toggled via the `.active` class; `data-lesson` indices wire nav links ↔ sections ↔ quizzes together. Adding a lesson means adding the nav link, the section (with its `<textarea class="code">` and `<div class="quiz">`), and a matching `QUIZZES` entry.
- **`QUIZZES`** — a JS object keyed by lesson index; each entry is an array of `{ q, code?, options[], answer, explain }` where `answer` is the 0-based index of the correct option. Quizzes are rendered into the empty `.quiz` containers at startup. Completing all questions in a lesson marks it done and updates the progress bar.
- **Code execution** — `runCode`/`runCodeExecution` redirects Python `sys.stdout`/`sys.stderr` to an `io.StringIO` buffer, runs the user's textarea code with `pyodide.runPythonAsync`, then reads the buffer back to render output (or the last line of the traceback on error). stdout is restored in a `finally`.
- **Progress** — a `Set` of completed lesson indices, persisted to `localStorage` as a JSON array. Drives the sidebar progress bar and per-lesson checkmarks.
- **`escapeHtml`** is used everywhere user/Python output or quiz text is injected via `innerHTML` — keep using it for any new dynamically-inserted content.

When editing lessons/quizzes, the `data-lesson` indices and the `QUIZZES` keys must stay in sync (the baseline `index.html` also has a `TOTAL_LESSONS` constant).

## Conventions

UI text is English in `learning-site-v2.html`; the baseline `original-content/` files are Korean — match the surrounding file's language. The Pyodide CDN version (`v0.26.2`) is pinned in the `<script src>`.
