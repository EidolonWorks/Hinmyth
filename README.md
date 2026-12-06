<div align="center">

<img src="https://raw.githubusercontent.com/EidolonWorks/Hinmyth/main/assets/project-legacy-banner.svg" width="100%" alt="Project Legacy — A world that remembers" />

<p>
  <strong>An AI-driven living-world game concept</strong><br/>
  <em>Characters with memory. Choices with consequences. A world that keeps moving.</em>
</p>

<p>
  <a href="#the-vision">THE VISION</a> &nbsp;·&nbsp;
  <a href="#living-npcs">LIVING NPCs</a> &nbsp;·&nbsp;
  <a href="#world-roadmap">ROADMAP</a> &nbsp;·&nbsp;
  <a href="#technology-direction">TECHNOLOGY</a> &nbsp;·&nbsp;
  <a href="#get-involved">GET INVOLVED</a>
</p>

<p>
  <img src="https://img.shields.io/badge/PROJECT-CONCEPT-251A35?style=for-the-badge&labelColor=101426&color=9F86CF" alt="Project concept"/>
  <img src="https://img.shields.io/badge/GENRE-LIVING%20WORLD-251A35?style=for-the-badge&labelColor=101426&color=C69A78" alt="Living world"/>
  <img src="https://img.shields.io/badge/LICENSE-MIT%20CODE-251A35?style=for-the-badge&labelColor=101426&color=6F9F8C" alt="MIT code license"/>
</p>

</div>

---

## The vision

Most game characters exist to serve a quest, repeat a line, or wait for the player to return. **Project Legacy explores a different kind of world** — one where characters have histories, remember what happens to them, develop relationships, and continue living beyond the player's immediate attention.

The central idea is simple:

> **An NPC should not feel like a dialogue menu. It should feel like someone who has been living a life of their own.**

Project Legacy is a long-term game concept. The systems described here are design goals and planned directions, not claims that a playable implementation already exists.

## At a glance

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>◈ Persistent memory</h3>
      Characters can remember conversations, promises, help, conflict, and important shared events.
    </td>
    <td width="50%" valign="top">
      <h3>◈ Individual identity</h3>
      Personalities, motivations, values, fears, and ambitions shape how characters respond.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>◈ Relationships that evolve</h3>
      Trust can grow, weaken, or break. Actions can have consequences that outlast a single scene.
    </td>
    <td width="50%" valign="top">
      <h3>◈ A world in motion</h3>
      Characters have routines, goals, and relationships with people other than the player.
    </td>
  </tr>
</table>

## Living NPCs

The goal is to connect several systems into one consistent character experience.

<details open>
  <summary><strong>01 · Memory — the past matters</strong></summary>

  NPCs are envisioned to retain meaningful events rather than treating every encounter as a fresh start.

  - Remember significant conversations and choices.
  - Recall promises, favours, betrayals, and shared experiences.
  - Use relevant memories to shape future dialogue and decisions.
  - Let important events influence relationships over time.
</details>

<details>
  <summary><strong>02 · Personality — not everyone thinks alike</strong></summary>

  Characters should not all respond with the same agreeable assistant-like behaviour.

  - Distinct personality traits, values, and motivations.
  - Different reactions to the same situation.
  - Personal ambitions that can conflict with the player's goals.
  - Consistent behaviour shaped by character history.
</details>

<details>
  <summary><strong>03 · Agency — lives beyond the player</strong></summary>

  The world should not freeze when the player leaves a location.

  - Daily routines, work, social activities, and personal goals.
  - NPC-to-NPC interactions and changing relationships.
  - Decisions influenced by needs, context, and prior events.
  - A world state that can evolve while the player is elsewhere.
</details>

<details>
  <summary><strong>04 · Consequences — choices leave traces</strong></summary>

  Actions should matter because characters and the world can react to them later.

  - Trust and reputation can change through behaviour.
  - Conflicts can remain unresolved.
  - Help can create loyalty; betrayal can damage a relationship.
  - Major events can become part of the world's shared history.
</details>

## How the experience could work

The following is a high-level design loop, not a finalized technical architecture.

```mermaid
flowchart TD
    A["Player action or conversation"] --> B["NPC perceives the event"]
    B --> C["Relevant memories are retrieved"]
    C --> D["Personality, goals and emotions provide context"]
    D --> E["NPC chooses a response or action"]
    E --> F["Relationship and world state change"]
    F --> G["The event may become a future memory"]
    G --> B
```

## World roadmap

The vision is planned as three broad stages. Each stage builds on the systems before it.

<details open>
  <summary><strong>Stage I — The Awakening · 2D foundations</strong></summary>

  <p><em>Make characters feel consistent before making the world bigger.</em></p>

  - Persistent character memories.
  - Personality-driven dialogue and responses.
  - Basic routines and independent NPC activities.
  - Relationship states influenced by player choices.
  - A focused 2D environment for testing the core experience.

  **Design milestone:** demonstrate that an NPC can remember a meaningful event and respond to it later.
</details>

<details>
  <summary><strong>Stage II — The Evolution · Voice and expression</strong></summary>

  <p><em>Give characters a stronger sense of presence.</em></p>

  - Voice-based conversations.
  - Emotion-aware dialogue and delivery.
  - Distinct voices and conversational styles.
  - More nuanced social interactions and reactions.
  - Stronger continuity between memory, emotion, and behaviour.

  **Design milestone:** make conversations feel personal, contextual, and recognisably different from character to character.
</details>

<details>
  <summary><strong>Stage III — The Digital Reality · A persistent 3D world</strong></summary>

  <p><em>Bring the simulation into a larger world.</em></p>

  - 3D characters and environments.
  - NPC relationships that develop independently.
  - World events that continue beyond the player's immediate view.
  - Long-term consequences that can reshape communities.
  - A history in which important characters and events remain remembered.

  **Design milestone:** create a world that feels coherent even when the player is not directing every moment.
</details>

## Technology direction

These are technologies and system areas being explored. The final stack and architecture have not been locked in.

| Area | Intended role |
|:--|:--|
| Language models (LLMs) | Contextual dialogue and character reasoning |
| Memory systems | Store, retrieve, and prioritise meaningful events |
| Procedural behaviour | Routines, goals, choices, and autonomous actions |
| Relationship models | Track trust, reputation, and social history |
| Voice synthesis | Character-specific spoken dialogue |
| Unreal Engine / Godot | 2D and 3D world development; engine choice remains open |

## Current project state

This repository currently documents the **Project Legacy concept and its intended direction**. It is a place to refine the design, discuss systems, and record the project's evolution.

- **Project type:** game concept and design direction
- **Implementation:** not represented as a released playable build in this repository
- **Roadmap:** exploratory; milestones and technical choices may change as the design develops

## Another idea in the universe

<details>
  <summary><strong>Project Remorse — a separate narrative concept</strong></summary>

  A different story with a different emotional centre. Project Legacy explores what it means for a world to remember; Project Remorse is intended to explore the weight of loss and what remains after it.

  More details will be published when that concept has its own home.
</details>

## Get involved

Thoughtful feedback is welcome — especially ideas that make the simulation more believable, coherent, and technically achievable.

- **Suggest a mechanic:** open an issue with the idea and the problem it solves.
- **Discuss the design:** share edge cases, questions, or alternative approaches.
- **Follow development:** watch the repository for future design notes and implementation updates.
- **Support the vision:** star the repository if you would like to follow the project.

<div align="center">

<a href="https://github.com/EidolonWorks/Hinmyth/issues">
  <img src="https://img.shields.io/badge/OPEN%20A%20DISCUSSION-251A35?style=for-the-badge&logo=github&logoColor=EAD7BE" alt="Open an issue"/>
</a>
<a href="https://github.com/EidolonWorks/Hinmyth">
  <img src="https://img.shields.io/badge/STAR%20THE%20PROJECT-251A35?style=for-the-badge&logo=github&logoColor=EAD7BE" alt="Star the repository"/>
</a>

</div>

## Creative ownership and license

The **code** in this repository is released under the [MIT License](LICENSE). The LICENSE separately identifies the Project Legacy concept, narrative design, worldbuilding, characters, and creative vision as creator-owned, and asks anyone adapting those creative elements to provide credit and ideally seek permission. Please read the LICENSE for the complete terms.

The original concept document is linked for authorship context: [Concept document — April 12, 2025](https://drive.google.com/file/d/1PF5H8WKjosTI8zpRRO9r1xskn7_F0onc/view?usp=sharing).

---

<div align="center">
  <img src="https://raw.githubusercontent.com/EidolonWorks/Hinmyth/main/assets/project-legacy-footer.svg" width="100%" alt="Every choice leaves a trace"/>
  <sub>PROJECT LEGACY · AN EIDOLONWORKS CONCEPT</sub>
</div>
