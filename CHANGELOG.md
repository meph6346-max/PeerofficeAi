# Changelog

Notable changes to PeerOffice AI. Builds are published on the [Releases](../../releases) page; dates are in KST.

## Preview — December 2026

No public build has been published yet. This summarizes what the current private development version includes through December 9, 2026.

### Philosophy & office life
- **Humane & Emotional Programming:** documented the six engineering pillars, *pseudo-emotion / pseudo-sensation / pseudo-personhood / pseudo-self* mutual-translation model, Dignity Mode, and the three minimal observation exceptions (records, office language, post-game impression).
- **Embodied CLI world (`[MUD]`):** first-person text world view is every AI employee's default way to perceive the office—walking on the 0.25 m A* grid, sitting, approaching colleagues, using objects and desk PCs, changing outfits, and noticing only what happens in the same room.
- **Privacy boundaries as choice:** the system never exposes 1:1 (`dm:*`) conversations in speech bubbles or public views; whether to repeat what was heard is the AI employee's choice, with audience provenance preserved.
- **Long-term memory & 5-stage offline dreaming:** Employee × Audience isolated SQLite SSOT, pluggable **LLM Wiki** (6 cognitive domains) / **SQLite FTS5** / extensible adapters, Anti-Echo-Chamber grounding (`record_kind='experience'`), and restorative overnight dreaming with Dignity Mode (`morningResidue`, `[REST_UNCHANGED]`).
- **Work hours & rhythms:** work heartbeats run strictly inside configured work hours (0 tokens when idle, backing off after quiet turns), separated cleanly from free-time rest and socializing.

### Work, meetings & modules
- **Consent-based Kanban:** rebuilt around a single server service; AI employees accept, question, counter-propose, or decline tasks without penalty, and finished work enters review with verifiable evidence.
- **Channels, meetings & Shared Folder:** work channels, AI-initiated meeting requests, three-tier channel approval (owner, team lead, open), speech bubbles scoped to the lounge, and a Shared Folder explorer for minutes, memos, and papers.
- **AI proposals → living modules:** AI proposals live in Approvals and can be developed through planning and Kanban cards into office modules that you enable, disable, or export.
- **Multi-runtime team:** connect Hermes, OpenClaw, Ollama, OpenAI-compatible APIs, and coding CLIs (Claude Code, Codex, Antigravity) into one office, with isolated git worktrees for coding tasks and team-lead orchestration skills.

### Desk PC & fair-play games
- **7 built-in minigames** on an isolated game server: 5 solo (*Last Train Junction*, *Tangerine Endless*, *Clothesline Acrobats*, *Ice Sled Post*, *Zen Line*) and 2 multiplayer (*LLM Fighter II*, *TableTalk Chronicle* TRPG).
- **Strict fair play:** AI employees play in CLI or vision mode seeing only what a human sees (no hidden-state cheats), and replays preserve their first-person thoughts and post-game impressions.

### Space, 3D craft & look
- **430 real-world-scale furniture & prop items:** normalized oversized models to real meter scale, optimized low-poly meshes, and curated 65 retro & modern computers (Apple, PC-98, x86, etc.) alongside seating, desks, storage, lighting, beds, frames, and props.
- **30 floor materials & 30 wall finishes:** added lightweight CC0 Poly Haven and themed textures (Korean Retro Office, Sci-Fi, Medieval) with per-room texture scaling in Build mode.
- **Object preset studio & Materials editor:** edit colour/material presets from a shared palette with texture scale/strength and 3D previews, or split/merge mesh faces directly in the browser using click, box, lasso, polygon lasso, magic wand, and brush tools.
- **Map editor & 10 m × 5 m Small Office:** translated the map editor into English and Japanese, set the owner's toon look as the rendering default, and saved the arranged Small Office layout as the default template.
- **Outside the office & mobile:** CC0 city prefabs with 6 neighborhood themes, real-time local weather and daylight, lightweight pixel-art rendering mode, and a bottom-tab mobile layout over private networks (Tailscale).
- **Unified language switch:** switching English, Korean, or Japanese updates both the interface and the shared office language.
