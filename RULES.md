<p align="center"><a href="REGRAS.md">Português (BR)</a> · <b>English</b></p>

# 📜 Official Rules — CLI Dungeon

**CLI Dungeon** is a challenge focused on AI-assisted software engineering under constraints: build a simple terminal RPG using **exclusively the cheapest/lightest AI model available, set to minimum effort**.

---

## 1. The AI Rule

### General Rule
You must use **the lightest/fastest model available on the platform you use, without advanced reasoning mode**, configured with **minimum reasoning effort** allowed by your tool.

This constraint is the core of the challenge: frontier reasoning models can one-shot a small game scope. Taming a fast, constrained model forces you to **design clean architecture, break work into smaller tasks, and actually review the code**.

### Criteria for Paid Plans, Free Tiers, and Local Models
Since participants use different platforms and plans, follow these equivalents:

- **Paid plans / commercial APIs:** pick the entry-level (cheapest tier) model with reasoning effort disabled or set to minimum (e.g., **mini**, **flash**, **flash-lite**, **haiku**, **nano**, or equivalent models).
- **Free plans:** use the default lightest/fastest model available on your platform's free tier, **without enabling "Thinking", "Deep Research", "Pro", or extended reasoning modes**.
- **Local models (Ollama, llama.cpp, LM Studio, etc.):** use small/lightweight models (e.g., up to ~7B–9B parameters with thinking mode disabled).

### What is NOT allowed
- Temporarily switching to a frontier or heavy-reasoning model to "architect the project" or "get unstuck on a tough bug".
- Running autonomous agents backed by frontier models under the hood.
- Generating the core game with a strong model and only polishing docs with a lightweight one.

> **Manual coding:** you can (and should!) manually review, edit, and write code to guide the architecture and fix details — the restriction applies to the **AI tier** you use.

---

## 2. Mandatory Minimum Scope (4 Pillars)

To keep the challenge focused with a complete game loop, your terminal RPG must implement at least:

1. **Start**
   - Clear entry flow (e.g., title screen, menu, intro, or basic character setup) leading into gameplay.
2. **Battle**
   - Playable terminal combat (turn-based or real-time) against enemies with meaningful player choices (e.g., attack, defend, use item, skill, flee) and rewards on victory (e.g., gold, XP, items).
3. **Shop**
   - A shop or merchant menu where players spend earned resources on items, potions, gear, or upgrades that impact combat.
4. **End (Win & Loss)**
   - **Loss (*Game Over*):** when the player runs out of HP or fails the run, displaying a clear end-of-game state (with option to restart or quit).
   - **Victory (mandatory):** in addition to *Game Over*, the game **must have a clear, reachable victory condition** (e.g., defeating a final boss, clearing X floors/battles, reaching a defined objective) so the game has a genuinely closed loop.

---

## 3. Tech Stack & Timeline

- **End Date (Timeline):** **currently undetermined (TBD)** — submissions remain open until an official closing date is announced.
- **Language:** any language (Python, Go, Rust, TypeScript/Node.js, C, C++, Ruby, Bash, etc.).
- **Terminal UI (TUI/CLI):** anything goes! Plain `stdin`/`stdout` text or rich TUI libraries such as *Textual*, *Rich*, *Bubbletea*, *Ratatui*, *Ink*, *ncurses*, etc.
- **Extras:** additional mechanics (maps, inventory, ASCII art/animations, save/load, enemy variety) are welcome as long as the 4 core pillars are solidly delivered.

---

## 4. Submission Requirements

Because participants may use any programming language, submissions are designed so anyone can review and enjoy your game without installing 10 different compilers.

Your game's repository must include:

1. **Full source code** for the terminal RPG.
2. **A simple, clear `README.md`** explaining:
   - how to install dependencies (if any) and **how to run the game** in the terminal;
   - which **AI model, platform, and effort level** you used during development.
3. **A short video or GIF (up to 30 seconds)** showing the game running in practice (demonstrating start, battle, shop, and end/victory flow).

### How to submit to this repository
1. **Fork** this repository.
2. Add a new row to the table in **[SUBMISSIONS.md](SUBMISSIONS.md)** with your game details and a link to your 30s video/GIF.
3. Open a **Pull Request** using the [submission template](.github/pull_request_template.md).
