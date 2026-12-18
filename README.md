<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png">
  <img alt="boris@bok1c4:~$ cat README.md · # Boris Nikolić · Software Engineer · systems, networking and backend" src="assets/header-light.png" width="100%">
</picture>

For systems, networking, C++ and Rust roles · also backend, full-stack and AI engineering  
Belgrade, Serbia · remote (CET) · open to relocation in Europe  
[bok1c4.com](https://bok1c4.com) · [CV](https://bok1c4.com/resume) · [LinkedIn](https://www.linkedin.com/in/boris-nikolic-a44a2126a/)

### ~/systems

<sub>Systems and networking · C, C++, Go</sub>

- **[HTTP-Proxy](https://github.com/bok1c4/HTTP-Proxy)** · HTTP through a chain of 1–5 proxy hops, with onion-style AES-256-GCM layers between them. `C++17` `OpenSSL`
- **[Password-Manager](https://github.com/bok1c4/Password-Manager)** · Terminal password manager: an AES-256 key per entry, sealed with GnuPG to each device allowed to read it. `C++20` `PostgreSQL`
- **[micro-http-server](https://github.com/bok1c4/micro-http-server)** · Small C programs for learning POSIX sockets, up to a chat server written with poll() and with select(). `C`
- **[Server-Client-Communication](https://github.com/bok1c4/Server-Client-Communication)** · A server and a client taking turns over one TCP socket. `C`
- **[MindLockr](https://github.com/bok1c4/MindLockr)** · Desktop app that keeps secrets encrypted with OpenPGP in a folder on your own disk. `Go` `Wails` `React`
- **[PGPKeyTypeDetector](https://github.com/bok1c4/PGPKeyTypeDetector)** · Tells whether a PEM-encoded key is RSA or ECC, public or private. `Go`

### ~/backend

<sub>Backend and infrastructure · Go, NestJS</sub>

- **[platform](https://github.com/bok1c4/portfolio-workspace/tree/main/platform)** · Shared infrastructure for the workspace: the deploy path, model access through one gateway, limits, telemetry. `build`
- **[Message-Queue](https://github.com/bok1c4/Message-Queue)** · Scheduled jobs on PostgreSQL that publish their events to RabbitMQ. `NestJS` `RabbitMQ`
- **[website-scraper](https://github.com/bok1c4/website-scraper)** · WebSocket service behind Insightify: headless Chrome screenshots a page as it scrolls. `Go` `chromedp`

### ~/web

<sub>Web · sites and apps</sub>

- **[prtf](https://github.com/bok1c4/prtf)** · Source of bok1c4.com: a terminal-style portfolio, exported as static files. `Next.js` `TypeScript` · [site](https://bok1c4.com)
- **[cross-shop](https://github.com/bok1c4/cross-shop)** · Cross-store product search through SearchApi, with my own eBay parser compared field by field. `Ruby` `Sinatra`
- **[fp-arena](https://github.com/bok1c4/fp-arena)** · Arena shooter on a small ECS engine in functional JavaScript, in one HTML file. `JavaScript` · [play](https://bok1c4.github.io/fp-arena/)
- **[rootkit](https://github.com/bok1c4/rootkit)** · Plant-shop UI prototype with a bilingual text agent. `React` `TypeScript` · [demo](https://bok1c4.github.io/rootkit/)
- **[toy_store](https://github.com/bok1c4/toy_store)** · Toy shop: Go API, Next.js, PostgreSQL and a Redis cache. University project. `Go` `Next.js`

### ~/ai

<sub>AI systems · Python, Go</sub>

- **[scout](https://github.com/bok1c4/scout)** · Local tool that picks which GitHub pull request to turn into the next AI-training task for micro1's Helix, with the reason for every verdict on screen. `Python` `SQLite`

The next two live in [portfolio-workspace](https://github.com/bok1c4/portfolio-workspace): seven projects built spec-first, with every brief, spec and decision public.

- **[ask-boris](https://github.com/bok1c4/portfolio-workspace/tree/main/ask-boris)** · A retrieval agent on bok1c4.com that answers questions about my work, with a citation for every claim. `build`
- **[evals](https://github.com/bok1c4/portfolio-workspace/tree/main/evals)** · Runs each project's eval set in CI, blocks a deploy on a failed run, and publishes the results. `build`

### ~/notes

[Books](https://github.com/bok1c4/Books) · [Reverse-Engineering](https://github.com/bok1c4/Reverse-Engineering) · [AlgoMap](https://github.com/bok1c4/AlgoMap) · [Advent-Of-Code-2024](https://github.com/bok1c4/Advent-Of-Code-2024) · [neetcode-coreskills](https://github.com/bok1c4/neetcode-coreskills)

### How I work

- **Model the domain before the endpoints.**
- **Design for failure:** acknowledgments, retries and idempotent steps.
- **Measure the database** before optimizing it.
- **AI writes, I answer for it:** agents work from written briefs; I read and verify every change.

---

<sub>C/C++ · Go · Python · Rust · SQL · TypeScript · Linux · PostgreSQL · Docker</sub>