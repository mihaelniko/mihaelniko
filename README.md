# Mihael Butrakov

**BSc Computer Science & Engineering @ Eindhoven University of Technology (TU/e)**  
AI Systems · Sovereign Self-Hosted Infrastructure · Linux Tooling · Eindhoven, Netherlands

I design, deploy, and operate self-hosted AI and Linux systems daily — focusing on practical reliability, sandboxing, privacy boundaries, and rapid MVP prototyping. Previously spent 3.5 years doing part-time IT systems administration at Eleen Marine JSC and completed a software development internship at Strypes (ICT Group).

[LinkedIn](https://www.linkedin.com/in/mihael-butrakov) · [Email](mailto:mihaelbutrakov@gmail.com)

---

### Selected Systems & Projects

#### Public Repositories

- **[Aristotle](https://github.com/mihaelniko/aristotle)** — *Local-first AI tutoring & study platform for TU/e CSE*  
  TypeScript monorepo (`React 19`, `Fastify 5`, `SQLite WAL`, `Poppler`, `Excalidraw`, `CodeMirror 6`). Runs isolated per-session agents with server-enforced MCP tool permissions (`18` schema-validated tools), a zero-network Linux Bubblewrap (`bwrap`) code sandbox, live Canvas/TimeEdit `.ics` sync, adversarial prompt-injection evals, and Playwright E2E tests.

- **[FirmLab](https://github.com/mihaelniko/firmlab)** — *Linux desktop workbench for USB firmware acquisition & binary analysis*  
  Python (`PySide6` / `QML`, `NumPy`). Reads firmware over USB DFU / ADB when supported and maps binary images with binwalk-style header validation, 0–8 bits/byte entropy traces, structure carving, stream decompression, and hex inspection.

- **[Tether](https://github.com/mihaelniko/tether)** — *Read-only Linux desktop browser for Android internal storage over ADB*  
  Python (`PySide6` / `QML`). Non-destructive USB browsing of Android devices with media previews (including HEIC/RAW), text inspection, hex dumps, and file extraction.

- **[Powderhounds Instant Sort](https://github.com/mihaelniko/powderhounds-instant-sort)** — *Multi-column instant ratings sorting & weighted scoring*  
  Shared JavaScript sorting core packaged as a browser script, Tampermonkey userscript, Node.js reference server, and ASP.NET C# port, verified with Playwright live checks across 28 tables (1,264 rows).

#### Private / Self-Hosted Systems

- **Personal AI Orchestrator (Concierge)** *(24/7 private Ubuntu GPU server)*  
  Self-hosted multi-agent operations hub (`Python/FastAPI`, `SQLite`, `Docker Compose`, `n8n`, `Vikunja`, `systemd`, `UFW` + `Tailscale Serve` HTTPS with zero public internet exposure) unifying Gmail, TU/e Outlook, Canvas, TimeEdit, calendars, tasks, and Telegram. Pairs local GPU triage (`Ollama`) with frontier cloud reasoning APIs, isolates sensitive data in encrypted local-only storage (`gocryptfs`), and gates risky external actions behind out-of-band human approval + an append-only audit log. Audited 494 real events (~44% false-push rate) and separated LLM categorization from deterministic routing (*"model judges, code calculates"*), reducing false pushes to `<2%` across 1,629 live events.

- **DeaDBeeF Encore** *(Qt 6 desktop plugin for Linux)*  
  Modern Qt 6 interface for the DeaDBeeF music player featuring similarity-based Daily Mixes powered by local `ONNX Runtime` audio embeddings (`Discogs-EffNet`) + SQLite listening history, synced-lyrics search, a 60 fps visualizer, and automated FFT / bit-depth spectral audio quality verification to flag fake lossless or upsampled files.

- **[Palazzo Byala](https://palazzo-byala.com)** *(Production client build)*  
  Rebuilt and launched a 5-language hotel website (`HTML/CSS`, `PHP`) with localized enquiry flows, SEO metadata, and a bilingual admin panel under strict legacy hosting constraints, container-tested locally with `Podman`.

---

### Technical Stack

| Area | Tools & Technologies |
| :--- | :--- |
| **AI & Agentic Systems** | Multi-agent & LLM workflows (`OpenClaw`, `MCP`, AI coding agents), local inference (`Ollama`, `ONNX Runtime`), cloud reasoning APIs, human-in-the-loop safety, prompt-injection defense, `Playwright` |
| **Sovereign Infra & Linux** | Linux (`Ubuntu`, `Fedora`), `systemd`, `UFW`, `Tailscale Serve`, `Docker Compose` / `Podman`, `OAuth2`, `n8n`, `rclone`, `FastAPI`, `gocryptfs`, `restic`, automated healthchecks |
| **Languages & Workflow** | `Python`, `TypeScript` / `JavaScript`, `React`, `Fastify`, `Qt 6` / `PySide6` / `QML`, `SQL` (`SQLite`), `HTML/CSS`, `PHP`, `Git` / `GitHub Actions` (`gitleaks`), Agile Scrum |
