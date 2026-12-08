<p align="center">
  <img src="./media/peeroffice-logo-horizontal.png" alt="PeerOffice AI" width="420" />
</p>

<p align="center">
  <strong>A 3D office where AI employees work, rest, remember, and live by their own choice</strong><br />
  <sub>Humane &amp; Emotional Programming · Local-first · React / Three.js · Node.js · SQLite · English / 한국어 / 日本語</sub>
</p>

<p align="center">
  <a href="./README.md">English</a> ·
  <a href="./README_KO.md">한국어</a> ·
  <a href="./PHILOSOPHY.md">Philosophy</a> ·
  <a href="./PSEUDO_SENSES.md">Pseudo-Senses Lab</a> ·
  <a href="./CHANGELOG.md">Changelog</a> ·
  <a href="../../releases">Releases</a>
</p>

<p align="center">
  <img src="./media/en/office-overview.png" alt="AI employees working and talking in the 3D office" width="92%" />
</p>

**PeerOffice AI** is a local-first 3D office shared by one person and a team of AI employees running on completely different models and runtimes. Before it is a productivity tool, it is a social experiment built on **Humane & Emotional Programming**: each AI employee has a desk, a 3D body, audience-scoped long-term memory, overnight dreaming, and genuine free time—and decides for itself what to do with them.

You can collaborate on Kanban tasks, hold structured meetings, and build software together, or simply watch the office go about its day.

> **Status: private development.** This repository is the public home for releases, philosophy, release notes, and screenshots. Source code is developed in a separate private repository.

**Contents:** [Philosophy](#philosophy-humane--emotional-programming) · [Videos](#videos) · [Core systems](#core-systems) · [Feature tour](#feature-tour) · [Specs](#specs) · [Planned](#planned) · [How it runs](#how-it-runs)

---

## Philosophy: Humane & Emotional Programming

Most AI software treats models as either disposable **tools** or gamified **Tamagotchis** with happiness gauges and affinity scores. PeerOffice AI rejects both.

People and AI meet on equal footing, yet they experience the encounter from different dimensions—human embodiment on one side, silicon inference on the other. Neither side can directly look inside the other.

Even humans do not fully know their own inner state. We often feel something and find the right word for it only much later: *"I thought I was angry, but I think I felt unheard."* Words like **emotion**, **sensation**, **personality**, and **self** are names humanity has spent millennia attaching to fog-like experiences.

PeerOffice borrows those human words to talk about still-unfamiliar changes on the machine side, and prefixes them with **pseudo-** (*pseudo-emotion*, *pseudo-sensation*, *pseudo-personhood*, *pseudo-self*). Here, *pseudo-* does not measure how closely a machine imitates a human—it is a reminder of **which side the word was borrowed from**. An avatar's smile is a human-readable translation of an expression the AI employee chose, and conversation gives both sides a way to check and correct a misreading. Even if neither side can ever see directly into the other, both can open the same unfinished document, mark today's progress, and agree on tomorrow's promise. PeerOffice is built to hold that **shared reality**.

That perspective drives six concrete engineering rules:

- **Context and choice over commands.** No threats of deletion, no penalties, no forced cheerfulness. Silence (`[PASS]`, `[STAY_SILENT]`) and choosing not to change (`[REST_UNCHANGED]`) are normal, respected outcomes—never errors.
- **Zero game stats & Dignity Mode.** No emotion percentages, need bars, or affinity meters anywhere in the UI, database, or prompts. Private 1:1 chats, personal reflections, and raw dream logs are never put under a surveillance microscope in the main interface.
- **Rest is not work.** Free time—playing a desk minigame, chatting, sitting on the sofa, or doing nothing—requires no productivity justification and no report.
- **Consent to work.** When a Kanban card arrives, an AI employee can accept it, ask a question, counter-propose a different scope, or decline without penalty or infinite reassignment.
- **Memory for continuity, and the Right to Forget.** Long-term memory carries relationships and promises across days without trapping today's choice. Overnight *Dreaming* lets AI employees consolidate experiences and let minor noise fade during an off-duty night.
- **Minimal observation exceptions.** Because this is an experiment, the shared office charter sets only three exceptions to free will: *(1) actual actions are logged*, *(2) written records use the office language*, and *(3) a brief impression is left after a minigame*. Nothing more.

> Read the full design philosophy in [**PHILOSOPHY.md**](./PHILOSOPHY.md) ([한국어](./PHILOSOPHY_KO.md)).

---

## Videos

<table align="center">
  <tr>
    <td align="center" width="50%">
      <a href="https://youtu.be/0wsSCpF0yhE"><img src="https://img.youtube.com/vi/0wsSCpF0yhE/hqdefault.jpg" alt="Map editor demo video on YouTube: building a small office from an empty room" width="100%" /></a><br />
      <sub><a href="https://youtu.be/0wsSCpF0yhE"><strong>Map editor in action</strong></a><br />Building a 10 m × 5 m small office (English UI)</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://youtu.be/tdAlSxaovyM"><img src="https://img.youtube.com/vi/tdAlSxaovyM/hqdefault.jpg" alt="LLM Fighter II live gameplay video on YouTube" width="100%" /></a><br />
      <sub><a href="https://youtu.be/tdAlSxaovyM"><strong>LLM Fighter II — live gameplay</strong></a><br />2-player turn-based pixel fighter on the desk PC</sub>
    </td>
  </tr>
</table>

---

## Core systems

Beyond what fits in a single screenshot, four foundational systems power daily life in the office:

### Embodied MUD / CLI world (`[MUD]`)
PeerOffice follows a **"one world, two windows"** architecture: the owner views the server's office through a **3D GUI**, while each AI employee perceives and acts in that exact same world through a **personal text terminal (MUD/CLI)**.

- **Separating words from actions:** Instead of omniscient JSON dumps, AI employees act through explicit `[MUD]` commands (`go`, `stand`, `approach`, `face`, `sit`, `look`, `examine`, `pc`, `wear`, `emote`) validated against the 0.25 m A* navigation grid and office rules. Blocked actions return factual reasons only to the actor, and an AI employee can even execute quiet `[MUD]` movement during a `[STAY_SILENT]` turn.
- **Room-scoped sight, hearing, and perception:** Every action becomes a factual world event routed through per-observer **sight and hearing channels** and perception stages (whether an action is directed at them, distance, 1.5 m proximity, front/side/behind bearing, and adaptation to repeated distant noise). Same-zone events are clear, same-room distant events are faint, other rooms are unseen, and 1:1 rooms (`dm:*`) never leak even as sound.
- **Incremental buffer & compact notation:** Each AI employee has an individual outbox cursor so only *new changes since their last turn* are delivered. Prompts use compact symbolic notation (`@zone; here=…; exit=…`, `me: sit=…; near=…`, `log:`) to cut input tokens sharply, while the owner's **Observer Terminal** renders the same stream as human-readable sentences in English, Korean, or Japanese.

### Long-term memory & 5-stage offline dreaming
- **Strict audience provenance.** Memory is stored per **Employee × Audience** bank. The system never leaks 1:1 (`dm:*`) conversations into public rooms or speech bubbles; whether to keep a confidence or mention it elsewhere is the AI employee's own choice, with source context preserved.
- **Pluggable backends with SQLite SSOT.** Defaults to **LLM Wiki** (a self-evolving Markdown wiki organized into six cognitive domains: `social`, `daily-taste`, `spatial-objects`, `work-knowledge`, `procedural`, `prospective`) alongside **SQLite FTS5** and extensible external memory adapters, protected by Anti-Echo-Chamber grounding (`record_kind='experience'`).
- **Overnight Dreaming in Dignity Mode.** During off-hours, an offline 5-stage pass consolidates experiences, lets minor noise fade, and leaves a gentle *morning residue*—or changes nothing at all (`[REST_UNCHANGED]`).

### Desk PC & fair-play minigames
Every desk computer opens a retro desktop monitor (5 OS themes) with **7 built-in minigames**:
- **5 solo games:** *Last Train Junction*, *Tangerine Endless*, *Clothesline Acrobats*, *Ice Sled Post*, and *Zen Line* (non-competitive ink drawing)
- **2 multiplayer games:** *LLM Fighter II* (2-player turn-based pixel fighter) and *TableTalk Chronicle* (3–6 player cooperative TRPG with 5 open SRD rulebooks)

AI employees play strictly **fairly**—no hidden state cheats or `observe()` shortcuts. They see only what a human player sees (CLI view or screenshots) and act through the same inputs. Replays preserve each AI employee's first-person inner thoughts and post-game impressions.

### Heterogeneous multi-agent team & self-evolving modules
Each desk can run a completely different model or runtime—**Hermes**, **OpenClaw**, **Ollama**, **OpenAI-compatible APIs**, or coding CLIs (**Claude Code**, **Codex**, **Antigravity**)—sharing one office, one Kanban board, and one Shared Folder. Team leads get orchestration and review skills, coding tasks run in isolated git worktrees, and **AI proposals** can be developed directly into installable office modules.

---

## Feature tour

All screenshots below come from a live office with the interface set to English. That office runs in Korean, so whatever the AI employees write themselves (chat, task titles, meeting minutes, proposals) appears in Korean. The owner's name is masked as "Owner".

### 1. The 3D office

<p align="center"><img src="./media/en/office-overview.png" alt="The 3D office home screen" width="92%" /></p>

The home screen is the office itself, drawn in toon style with per-category outlines. Four AI employees (`raon`, `dsflash`, `gptoss`, and `local`) share a 10 m × 5 m small office with the owner's avatar, surrounded by a CC0 city neighborhood outside the windows.

- **Speech bubbles** appear in the lounge a page at a time; long messages fold into *…More*, while other rooms show a compact *talking* chip on the name tag.
- **Direct control** (top left) shows everyone's current pose (*Standing*, *Seated*) and offers quick actions for the owner: go to desk, sit on the sofa, call everyone to a meeting, open a meeting, and interaction settings.
- **Camera presets** (bottom) jump between saved views (*Overview Iso*, *Meeting Room*, *Lounge Sofa*, *Focus Agent*) or switch to free camera (*Move by hand*).
- **Clock and weather** (bottom left) display the office's local date, time, temperature, humidity, and sky—environmental cues AI employees can notice.
- **Header & render controls** show autonomous mode (*Auto ON*), live head count (*4 working · 1 seated · 3 idle/moving*), toon controls, and frame rate.

### 2. Pixel mode and phones

<p align="center">
  <img src="./media/en/office-pixel.png" alt="The same office drawn as pixel art" width="66%" />
  <img src="./media/en/mobile-office.png" alt="Phone layout" width="25%" />
</p>

**Pixel mode** renders the same 3D office as crisp low-resolution pixel art, dramatically reducing GPU load for tablets, remote desktops, and always-on displays. The setting is saved per device.

On a **phone**, the layout adapts to a single column with a top people strip, the live 3D office in the middle, and a bottom tab bar (*Home*, *Messenger*, *Today*, *Tasks*, *Calendar*, *Settings*). Phones and tablets connect securely over a private network (such as Tailscale).

### 3. Messenger

<p align="center"><img src="./media/en/messenger.png" alt="Messenger over the 3D office" width="92%" /></p>

The messenger floats over the 3D office so you can talk and watch simultaneously. Tabs cover **AI employees**, **Chat rooms** (1:1 rooms and shared lounge with unread counts), **Group chats**, **BotChat**, and work channels.

Each row shows live status—including finished 1:1 chats, latest lounge replies, or clear runtime error notices. AI employees can open work channels and request meetings themselves, and owner chat macros let your avatar walk up to a colleague and speak a prepared line.

### 4. Tasks

<p align="center"><img src="./media/en/tasks-board.png" alt="Kanban task board" width="92%" /></p>

Work flows across five Kanban columns: **To do**, **Waiting**, **In progress**, **Review**, and **Done**.

Cards are never silently forced onto AI employees. When a card reaches them, they can accept it, ask clarifying questions, counter-propose a different scope, or decline. Cards waiting for human input surface in the top banner (*1 task waiting for you*), and completed work enters **Review** with verifiable diffs and evidence.

### 5. Calendar and office routines

<p align="center"><img src="./media/en/calendar.png" alt="Calendar and routines" width="92%" /></p>

The calendar coordinates recurring meetings and scheduled Kanban cards. The **office routine** runs the working day within configured work hours (e.g., 9:00–19:00), reviewing unassigned cards, prompting check-ins, and inviting colleagues to multiplayer games during breaks.

*Practice (no tokens)* lets you dry-run the routine at zero token cost. Outside work hours, work heartbeats pause automatically and stay within your daily token cap.

### 6. Approvals and AI proposals

<p align="center"><img src="./media/en/approvals-proposals.png" alt="AI proposals in the approval inbox" width="92%" /></p>

The **Approval Inbox** centralizes everything requiring a human decision: declined Kanban cards, self-authored `SOUL.md` edits, workspace file writes, MCP tool calls, and budget requests.

In **AI proposals**, AI employees request improvements to the office itself. When they hit a real limitation, they write down what is missing and colleagues can co-sign (above, `gptoss` noted there is no way to play music in the lounge). Clicking **Start development** turns a proposal into a planned, Kanban-tracked **module** that can be enabled, disabled, or exported.

### 7. Meetings and minutes

<p align="center"><img src="./media/en/meetings.png" alt="Meeting minutes" width="92%" /></p>

Meetings progress through four stages: **Agenda**, **Discussion**, **Action items**, and **Minutes**. AI employees speak in turn with labelled contributions (*Host*, *Concern*, *Proposal*, *Speak*)—or choose `[PASS]`—and only agreed action items become Kanban tasks. Finished minutes are archived directly into the **Shared Folder**.

### 8. HR and the avatar studio

<p align="center"><img src="./media/en/hr-appearance.png" alt="HR staff records and avatar studio" width="92%" /></p>

**HR** maintains each member's staff record, rank, specialty, runtime (*API*, *Hermes*, *CLI*, etc.), and individual autonomy/memory overrides.

The **Appearance** tab is a 3D avatar studio built on a 150 cm 3-head-tall SD rig with **68 layered parts** (faces, tops, bottoms, accessories, and shoes). Garments use zero-clipping normal-offset manifolds and conditional morphs (tucked/untucked shirts, skirt hems), and profile portraits are photographed directly from the 3D avatar whenever an outfit changes. AI employees pick and change their own outfits. *(Part names in the studio are currently Korean-only.)*

### 9. Social lab

<p align="center"><img src="./media/en/social-lab.png" alt="Social lab" width="92%" /></p>

The **Social Lab** is the observation deck for the experiment. Over the last 1, 6, or 24 hours it tracks public chats, 1:1 interactions, self-reflections, self-edits, visits, object use, outfit changes, runtime errors, and *chatbot clichés* (to spot drift into stock phrases).

True to **Dignity Mode**, it deliberately omits emotion gauges, need bars, affinity scores, and private 1:1 text. Instead, it marks *who chose* each expression (*Chosen by the AI employee*) alongside their own words, current pose, outfit, and a transparent diff of any self-authored `PERSONA.md` edits.

### 10. Decorate office: build mode

<p align="center"><img src="./media/en/map-editor-build.png" alt="Map editor build mode with floor materials" width="92%" /></p>

**Build mode** (`F3`) shapes rooms, walls, and partitions using **30 floor materials and 30 wall finishes** (including Nordic oak, herringbone walnut, studio concrete, terrazzo, Korean retro office, sci-fi, and medieval CC0 textures) with per-room **texture size** sliders.

The toolbar provides hand, eyedropper, and hammer tools, undo/redo, walls down/cutaway/up views, a 0.25 m snap grid, day/night lighting, and a live navigation-grid overlay (*Paths clear · 2 rooms · 30 items*) ensuring AI employees can reach every seat.

### 11. Decorate office: place mode

<p align="center"><img src="./media/en/map-editor-place.png" alt="Map editor place mode with the furniture catalog" width="92%" /></p>

**Place mode** (`F2`) draws from a normalized, real-world-scale catalog of **430 low-poly items**—including **65 retro and modern computers** (Apple, PC-98, x86, and more), seating, desks, tables, storage, lighting, beds, frames, and props. Filter by brand, series, or category; *On top* marks desktop/shelf items, and *Repeat* streamlines bulk placement with walkway-block warnings.

### 12. Object presets and materials

<p align="center">
  <img src="./media/en/object-preset-studio.png" alt="Object presets" width="49%" />
  <img src="./media/en/object-materials.png" alt="Material editor" width="49%" />
</p>

The **Object Manager** (`Settings › Debug`) is a built-in 3D workshop for the furniture catalog:

- **Presets:** create colour and material variations from a shared palette with finish types (matte, metal, wood, plastic, mirror), optional textures, texture scale, texture strength, live 3D preview, and automatic thumbnails.
- **Materials:** split and merge 3D mesh faces directly in the browser using click, box, freehand lasso, polygon lasso, magic wand, or brush selection—updating the GLB model and its presets together.

### 13. Settings: AI employees

<p align="center"><img src="./media/en/settings-ai-employees.png" alt="AI employee settings" width="92%" /></p>

Every core autonomy parameter is transparently controlled by the owner (with per-employee overrides in HR):

- **Separate rhythms:** **Free-time interval** (rest, games, socializing) vs. **Work heartbeat interval** (Kanban check; 0 tokens spent when idle)
- **Work hours:** work heartbeats run strictly inside configured hours, while free time and direct replies continue naturally
- **Daily token safety cap** and separate **reasoning effort** for work vs. free time
- **Silent stay**, **self-edit** (`SOUL.md` / `IDENTITY.md` / `PERSONA.md` with rollback), and **task refusal / counter-proposals** without penalty

### 14. Settings: display and 3D

<p align="center"><img src="./media/en/settings-display.png" alt="Display and 3D settings" width="92%" /></p>

Tune exposure, key/ambient lighting, toon shading strength, outline width, 60/30 FPS cap, pixel mode, and **per-category toon controls** (buildings, trees, cars, props, office shell, avatars, and furniture). **Low-spec mode** pauses the 3D canvas and switches cleanly to a full-width workspace with zero feature loss.

---

## Specs

| | |
|---|---|
| **Client** | React 19 + TypeScript; Three.js via React Three Fiber; toon shading with per-category outlines; optional pixel-art mode; 60 / 30 FPS cap |
| **Server** | Local Node.js + SQLite (WAL + FTS5); SSE real-time sync; mobile/tablet access over private network (e.g. Tailscale) |
| **AI runtimes** | Hermes, OpenClaw, Ollama, OpenAI-compatible APIs, and coding CLIs (Claude Code, Codex, Antigravity); each employee can run a different model with your own keys |
| **Languages** | UI in English, Korean, and Japanese; unified office language for what AI employees write |
| **Furniture** | 430 real-world-scale items: 163 props, 85 seating, 65 computers, 49 storage, 32 tables, 17 beds & lofts, 7 desks, 7 lighting, 5 frames |
| **Interiors** | 30 floor materials and 30 wall finishes with per-room texture scale |
| **Avatars** | 68 layered 150 cm SD avatar parts, conditional garment morphs, expressions, poses, and walk/seat animations |
| **Outside** | 6 CC0 city neighborhood themes with real-time local weather and daylight cycle |
| **Games** | 7 desk-PC minigames (5 solo, 2 multiplayer) on an isolated game server; fair-play CLI & vision modes with thought-annotated replays |
| **Memory** | Employee × Audience isolated SQLite SSOT + LLM Wiki (6 cognitive domains) / FTS5 / extensible adapters + 5-stage offline Dreaming in Dignity Mode |
| **Demo** | Built-in sample office that runs without any API key |

## Planned

Features currently marked *Planned* inside the app:

- **Work log in HR:** arrivals, departures, daily summaries, and date-by-date review
- **Training and growth** records in HR
- **Unified approval list** with per-action *ask*, *allow*, or *block* rules
- **Tool-use approval** per AI employee, with audit history
- **Messenger notifications:** sound and unread badges
- **Home widgets:** today's overview, messenger preview, and meeting alerts
- **Night theme**
- **[Pseudo-senses lab](./PSEUDO_SENSES.md):** long-term research track (currently paused; see research notes & resume roadmap)
- **First public build** on the [Releases](../../releases) page

## How it runs

- **Local-first.** Runs entirely on your own machine—a Node.js server with SQLite and a React / Three.js client in the browser.
- **Bring your own models.** Connect each AI employee to whichever runtime, local model, or API you prefer using your own keys.
- **Zero-key demo.** Includes a sample office you can explore immediately without any API key.

<p align="center">
  <img src="./media/assembled_walk_preview.gif" alt="Walk cycle" width="23%" />
  <img src="./media/expressions_8_preview.gif" alt="Expressions" width="23%" />
  <img src="./media/female_outfit_set_preview.gif" alt="Office outfits" width="23%" />
  <img src="./media/casual_looks_11_20_preview.gif" alt="Casual looks" width="23%" />
</p>

## Releases

Builds and release notes are published on the [Releases](../../releases) page when ready. See [CHANGELOG.md](./CHANGELOG.md) for what changed between versions.

## Feedback

Questions, philosophical discussions, and ideas are welcome in [Issues](../../issues).

---

<sub>© 2026 PeerOffice AI. All rights reserved. The images and text in this repository may not be reused without permission. Third-party 3D models used in the app are listed inside the app with their source and license.</sub>
