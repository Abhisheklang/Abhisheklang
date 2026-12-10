# Hi, I build things from scratch.

Full-Stack Developer. I built a search engine from scratch: own crawler, inverted index, BM25 ranking, ~5 ms searches over 3,917 indexed pages. I also fine-tuned a language model with LoRA and took its exact-match planning accuracy from 17% to 93% on phrasings it never trained on. I also ship cross-platform desktop apps for Linux, Windows and macOS.
Stack: TypeScript, React, Next.js, AngularJS, Node.js, Python, FastAPI, Django, PostgreSQL, PyTorch, Rust.

## What I've shipped

**Quarry** - a working search engine for developer documentation, written from scratch in TypeScript, zero dependencies. Own robots-aware crawler, positional inverted index, BM25 ranking, snippet generation. 3,917 pages indexed (MDN, React, TypeScript, Node.js), 33,646 terms, ~5 ms searches, 77/77 tests passing.
-> https://github.com/Abhisheklang/quarry

**Pulse Analytics** - self-hosted, privacy-first web analytics. Core Web Vitals tracking, A/B testing, custom dashboards, revenue tracking, uptime checks, GDPR toolkit, warehouse export, plus **Ask Pulse**, an AI analytics assistant I built into it: ask a plain-English question and it answers from the site's own data using validated, allow-listed query plans (optional LLM parsing, built-in parser included). Published to npm as `@pulselytics/api-client` and `@pulselytics/mcp`. Docker image published to GHCR. CI green.
-> https://github.com/Abhisheklang/pulse-analytics

**PointGoblin** - real-time planning poker, built as a backend portfolio project. FastAPI, WebSockets, Redis pub/sub, PostgreSQL, JWT auth, React frontend, Docker. Load tested with 300 concurrent clients in one room: one vote reached all 300 in 192 ms, 300 simultaneous votes converged in 2.23 s, zero errors.
-> https://github.com/Abhisheklang/pointgoblin

**DeskDora** - a local-first desktop agent for Linux (Ubuntu/GNOME) that controls the entire PC: accessibility-tree grounding, Ollama-powered planning that runs fully offline, optional cloud planners via your own API key, a phone companion on your local network, a mandatory-confirmation safety layer, and a complete audit log of every action. Released as v3.7.3 with a .deb package.
-> https://github.com/Abhisheklang/deskdora

**LoRA the Explorer** - a LoRA fine-tune of Qwen2.5-1.5B-Instruct that turns plain instructions into structured JSON action plans. I built the dataset myself (2,139 training examples, 324 held out, split by phrasing family so the test set asks in ways the model never trained on) and measured the base model against the tuned one on the same test set: exact-match plans went from 17.0% to 93.2%, schema-valid output from 44.1% to 99.4%.
-> https://github.com/Abhisheklang/LoRA-the-Explorer

**UndoScope** - local-first file history in Rust. It watches folders, stores every version in a content-addressed store, and narrates changes as named semantic events instead of line diffs. Chunk-level dedup, whole-machine mode, folder rewind, history search, and an optional encrypted store, with builds for Linux, Windows and macOS. 105 tests passing, v2.1.0.
-> https://github.com/Abhisheklang/UndoScope

**PageGlean** - a tool that turns web pages into clean markdown and structured data for LLM use. Scrape API and a web playground: fetch a page, strip it to its content, and get markdown back with a quality score and a token count. Measured on five public pages, the markdown used 52.6% to 95.0% fewer tokens than the raw HTML (74.8% on Wikipedia, 94.3% on MDN). The fetcher connects only to addresses it has validated first, so a page cannot redirect it to an internal address. TypeScript, Node.js, Express, Playwright, packaged with Docker.
-> https://github.com/Abhisheklang/PageGlean

## Stack I can defend in an interview

TypeScript - JavaScript - React - Next.js - AngularJS - Node.js - Python - FastAPI - Django - PostgreSQL - SQL - REST APIs - WebSockets - JWT / OAuth - Docker - Git / GitHub - CI/CD - Tailwind CSS - HTML5 / CSS3 - PyTorch - Hugging Face - Rust - Linux - Windows - macOS
