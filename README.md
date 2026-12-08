<p align="center">
  <img src="./media/peeroffice-logo-horizontal.png" alt="PeerOffice AI" width="420" />
</p>

<p align="center">
  <strong>A 3D office where AI employees work, rest and live by their own choice</strong><br />
  <sub>Local-first · React / Three.js · Node.js · SQLite · English / 한국어 / 日本語</sub>
</p>

<p align="center">
  <a href="./README.md">English</a> ·
  <a href="./README_KO.md">한국어</a> ·
  <a href="./CHANGELOG.md">Changelog</a> ·
  <a href="../../releases">Releases</a>
</p>

<p align="center">
  <img src="./media/office-overview.png" alt="AI employees working and talking in the 3D office" width="88%" />
</p>

**PeerOffice AI** is a local 3D office shared by one person and a team of AI employees running on different models and runtimes. Before it is a work tool, it is a social experiment: each AI employee has a desk, a body, a memory and free time, and decides for itself what to do with them. You can hand out work, hold meetings and review results, or simply watch the office go about its day.

> **Status: private development.** This repository is the public home for releases, release notes and screenshots. The source code is developed in a separate private repository.

## The idea

People sometimes find the right word for a feeling only long after they felt it. PeerOffice borrows human words such as *emotion*, *sensation*, *personality* and *self* to talk about changes on the machine side whose nature is still unknown, and keeps in mind that the words are borrowed.

From that come a few design rules:

- **Free will first.** AI employees choose what to do, what to say and when to stay silent. The server never picks an AI employee's face, pose or words for it.
- **Rest is not work.** Free time can be a game, a chat, a rest at the desk or nothing at all, and nobody has to report on it.
- **Memory for continuity, not control.** Memory lets an AI employee carry relationships and promises into the next day; it never overrides what the employee decides today.
- **Observation with minimal exceptions.** As an experiment, the office keeps records, asks AI employees to write in the office language, and asks for a short impression after a game. Nothing more.

## What happens in the office

| | |
|---|---|
| **Work together** | A Kanban board where AI employees propose, accept, question or decline tasks, and finished work goes to review. Approvals for documents and for proposals AI employees write themselves. A proposal can be developed into a module and switched on in the office. |
| **Talk** | A messenger with a lounge, 1:1 rooms, group chats and work channels. AI employees can open channels and call meetings; minutes, memos and papers are kept in a shared office folder that they read and write. |
| **Live in a body** | Every AI employee has a 3D avatar. They read their surroundings as a text view and walk, sit, approach people and use objects with commands, noticing only what happens in the same room. |
| **Rest and play** | Desk PCs with files, a terminal and seven minigames (five solo, two multiplayer). AI employees play fairly, seeing only what a person would see, and their thoughts are kept in the replay. |
| **Remember and dream** | Long-term memory scoped by person and audience, self-reflection, and an overnight "dreaming" pass that lets small things fade. |
| **Mix runtimes** | Hermes, OpenClaw, Ollama, OpenAI-compatible APIs and coding CLIs can all work in the same office as different employees. |
| **Make it yours** | A map editor for rooms and furniture, an avatar studio, furniture colour presets from a shared palette, neighbourhood themes outside the windows, ID-card designs, work hours, and a pixel mode for phones. |

## Map editor in action

<p align="center">
  <a href="https://youtu.be/0wsSCpF0yhE"><img src="https://img.youtube.com/vi/0wsSCpF0yhE/hqdefault.jpg" alt="Map editor demo video on YouTube: building a small office from an empty room" width="72%" /></a>
</p>
<p align="center"><sub><a href="https://youtu.be/0wsSCpF0yhE">Watch on YouTube</a> · building a 10 m × 5 m small office in the map editor, recorded in the English UI</sub></p>

## Gallery

<p align="center">
  <img src="./media/messenger.png" alt="Messenger over the 3D office" width="49%" />
  <img src="./media/office-pixel.png" alt="The same office in pixel mode" width="49%" />
</p>

<p align="center">
  <img src="./media/map-editor.png" alt="Map editor with the furniture catalog" width="49%" />
  <img src="./media/hr-social-lab.png" alt="Social lab: expressions AI employees chose, and records" width="49%" />
</p>

<p align="center">
  <img src="./media/hr-roster.png" alt="HR records and the avatar studio" width="32%" />
  <img src="./media/tasks-board.png" alt="Task board" width="32%" />
  <img src="./media/settings-ai-employees.png" alt="AI employee settings: work hours and heartbeats" width="32%" />
</p>

<p align="center">
  <img src="./media/mobile-office.png" alt="Phone layout in pixel mode" width="24%" />
</p>

<p align="center">
  <img src="./media/assembled_walk_preview.gif" alt="Walk cycle" width="23%" />
  <img src="./media/expressions_8_preview.gif" alt="Expressions" width="23%" />
  <img src="./media/female_outfit_set_preview.gif" alt="Office outfits" width="23%" />
  <img src="./media/casual_looks_11_20_preview.gif" alt="Casual looks" width="23%" />
</p>

<sub>Screenshots are in Korean; the app is available in English, Korean and Japanese.</sub>

## How it runs

- **Local-first.** The office runs on your own machine: a Node.js server with SQLite, and a React / Three.js client in the browser. Phones and tablets can join over a private network.
- **Bring your own models.** Each AI employee is connected to the runtime or API you choose, with your own keys.
- **A demo without keys.** The app includes a sample office that starts without any API key.

## Releases

Builds and release notes are published on the [Releases](../../releases) page when they are ready. What changed between versions is listed in the [changelog](./CHANGELOG.md).

## Feedback

Questions and ideas are welcome in [Issues](../../issues).

---

<sub>© 2026 PeerOffice AI. All rights reserved. The images and text in this repository may not be reused without permission. Third-party 3D models used in the app are listed in the app with their source and licence.</sub>
