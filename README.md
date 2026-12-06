<div align="center">

<img src="https://raw.githubusercontent.com/EidolonWorks/Hinmyth/main/assets/project-legacy-banner.svg" width="100%" alt="Project Legacy — A world that remembers" />

<p>
  <strong>An AI-driven living-world game concept</strong><br/>
  <em>Characters with memory. Choices with consequences. A world that keeps moving.</em>
</p>

<p>
  <a href="#the-world">THE WORLD</a> &nbsp;·&nbsp;
  <a href="#living-npcs">LIVING NPCs</a> &nbsp;·&nbsp;
  <a href="#scenario-room">SCENARIO ROOM</a> &nbsp;·&nbsp;
  <a href="#the-roadmap">ROADMAP</a> &nbsp;·&nbsp;
  <a href="#join-the-world">JOIN THE WORLD</a>
</p>

<p>
  <a href="https://github.com/EidolonWorks/Hinmyth/stargazers"><img src="https://img.shields.io/github/stars/EidolonWorks/Hinmyth?style=for-the-badge&logo=github&label=STARS&color=C49BDF&labelColor=101426" alt="GitHub stars" /></a>
  <a href="https://github.com/EidolonWorks/Hinmyth/issues"><img src="https://img.shields.io/github/issues/EidolonWorks/Hinmyth?style=for-the-badge&logo=github&label=OPEN%20ISSUES&color=D8B08B&labelColor=101426" alt="Open issues" /></a>
  <img src="https://img.shields.io/badge/STATUS-CONCEPT%20DESIGN-101426?style=for-the-badge&color=8FCBB5" alt="Concept design" />
</p>

</div>

---

## Start exploring

<details open>
  <summary><strong>What is Project Legacy?</strong> <sub>Click to collapse</sub></summary>

  Project Legacy is a long-term game concept about a world populated by characters who have their own memories, motivations, routines, and relationships. Rather than existing only to deliver quests or repeat scripted dialogue, NPCs are envisioned as participants in a world that continues to change.

  **The central design question:** what would make a character feel like they have a life beyond the player?
</details>

<details>
  <summary><strong>What is this repository right now?</strong> <sub>Project status</sub></summary>

  This repository documents the concept, its design direction, and the systems being explored. It is **not currently presented as a released playable game**. Roadmap items are ambitions to investigate, not completed features or delivery guarantees.
</details>

## The world

Most game characters exist to serve a quest, repeat a line, or wait for the player to return. **Project Legacy explores a different kind of world** — one where conversations can matter later, relationships can change, and characters can pursue goals outside the player's immediate view.

> *An NPC should not feel like a dialogue menu. It should feel like someone who has been living a life of their own.*

<img src="https://raw.githubusercontent.com/EidolonWorks/Hinmyth/main/assets/legacy-systems.svg" width="100%" alt="The four connected pillars of Project Legacy: memory, identity, agency, and consequence" />

## Living NPCs

### Four systems. One living character.

<details>
  <summary><strong>01 · Memory — the past matters</strong></summary>

  Characters are envisioned to retain meaningful events rather than treating every encounter as a fresh start.

  - Recall significant conversations, promises, favours, and betrayals.
  - Prioritise memories that matter to a character's goals and relationships.
  - Bring relevant context into future conversations and decisions.
  - Allow old events to influence how new events are interpreted.
</details>

<details>
  <summary><strong>02 · Identity — not everyone thinks alike</strong></summary>

  Characters should have consistent traits and motivations, not interchangeable personalities.

  - Individual values, ambitions, fears, and preferences.
  - Different reactions to the same event.
  - Goals that may align or conflict with the player's goals.
  - Behaviour shaped by both personality and personal history.
</details>

<details>
  <summary><strong>03 · Agency — lives beyond the player</strong></summary>

  The world should not feel paused just because the player is somewhere else.

  - Routines, work, social activity, and personal objectives.
  - NPC-to-NPC relationships and conversations.
  - Decisions influenced by needs, context, and previous events.
  - A simulation that can advance beyond the player's immediate attention.
</details>

<details>
  <summary><strong>04 · Consequence — choices leave traces</strong></summary>

  Actions should matter because characters and the world can react to them later.

  - Trust and reputation can rise or fall.
  - Conflicts can remain unresolved instead of resetting after a scene.
  - Help can strengthen loyalty; betrayal can damage a relationship.
  - Important events can become part of a shared world history.
</details>

## Scenario room

*These are illustrative design scenarios — not implemented gameplay or promises of specific in-game outcomes.* Open a situation to explore how memory, personality, and agency might work together.

<details>
  <summary><strong>◇ Scenario A — You kept your promise</strong></summary>

  **Earlier:** You promised to return with medicine for a character's family member.

  **Later:** You arrive as promised. The NPC recognises the follow-through, remembers the stressful wait, and may treat you as more dependable in future situations.

  **Design question:** should trust increase because of the promise itself, the action, or the time and risk involved?
</details>

<details>
  <summary><strong>◇ Scenario B — You broke someone's trust</strong></summary>

  **Earlier:** You shared information that an NPC had asked you to keep private.

  **Later:** The NPC learns what happened. Their response depends on their personality, the importance of the secret, and the history between you. An apology may help, but it should not automatically erase the event.

  **Design question:** what makes forgiveness believable rather than a simple relationship-meter reset?
</details>

<details>
  <summary><strong>◇ Scenario C — The world moved on without you</strong></summary>

  **Earlier:** Two NPCs disagree about how to handle a local problem.

  **Later:** While the player is away, they consult others, form alliances, or make a decision. Returning to the area reveals a changed situation and characters who remember why it happened.

  **Design question:** how can autonomous activity create meaningful change without making the simulation unpredictable or unfair?
</details>

## How a character might think

The following diagram is a conceptual feedback loop, not a final technical architecture.


```mermaid
flowchart TD
    A[Player action or world event] --> B[Character perceives the event]
    B --> C[Retrieve relevant memories]
    C --> D[Combine context with identity and goals]
    D --> E[Choose a response or independent action]
    E --> F[Update relationships and world state]
    F --> G[Store a meaningful new memory]
    G --> C
```

<details>
  <summary><strong>Why a feedback loop?</strong></summary>

  A character should not simply retrieve a memory and repeat it. Context, personality, current goals, and the state of a relationship all matter. A remembered event can change the interpretation of a new event, and that new event can in turn change what the character remembers.
</details>

## The roadmap

<img src="https://raw.githubusercontent.com/EidolonWorks/Hinmyth/main/assets/legacy-roadmap.svg" width="100%" alt="Project Legacy roadmap: The Awakening, The Evolution, and Digital Reality" />

<details>
  <summary><strong>Stage I — The Awakening · 2D foundations</strong></summary>

  *Focus: prove the core character loop before expanding the world.*

  - Persistent character memory.
  - Personality-influenced dialogue.
  - Basic routines and independent NPC activities.
  - Relationships influenced by player choices.
  - A focused 2D environment for testing and iteration.

  **Design milestone:** show a character remembering a meaningful event and responding to it later in a coherent way.
</details>

<details>
  <summary><strong>Stage II — The Evolution · voice and expression</strong></summary>

  *Focus: make character interactions feel more personal and expressive.*

  - Voice-based conversations.
  - Emotion-aware dialogue and delivery.
  - Distinct voices and conversational styles.
  - More nuanced social interactions.
  - Stronger continuity between memory, emotion, and behaviour.

  **Design milestone:** conversations that feel contextual and recognisably different from character to character.
</details>

<details>
  <summary><strong>Stage III — Digital Reality · a persistent 3D world</strong></summary>

  *Focus: expand the simulation into a larger world.*

  - 3D characters and environments.
  - NPC relationships that develop independently.
  - World events that continue beyond the player's immediate view.
  - Long-term consequences that can reshape communities.
  - Shared history that gives important events lasting context.

  **Design milestone:** a world that remains coherent even when the player is not directing every moment.
</details>

## Technology direction

The final stack is **not locked in**. These are areas being explored, not a list of technologies already implemented.

| Area | Possible role |
|:--|:--|
| Language models | Contextual dialogue and character reasoning |
| Memory architecture | Store, retrieve, and prioritise meaningful events |
| Behaviour systems | Routines, goals, decisions, and autonomous actions |
| Relationship models | Track trust, reputation, and social history |
| Voice synthesis | Character-specific spoken dialogue |
| Unreal Engine / Godot | Possible 2D and 3D development environments |

<details>
  <summary><strong>Open design questions</strong></summary>

  - How much should an NPC remember, and what should fade over time?
  - How can memory retrieval stay relevant without making characters omniscient?
  - How can autonomous characters remain interesting without overwhelming the player?
  - Which decisions should be deterministic, simulated, or generated dynamically?
  - How can the world remain performant as the number of simulated characters grows?
</details>

## Join the world

Good feedback is more useful than hype. Help explore the difficult parts: memory consistency, believable behaviour, simulation cost, and meaningful consequences.

<div align="center">

<a href="https://github.com/EidolonWorks/Hinmyth/issues/new?title=%5BIDEA%5D%20">
  <img src="https://img.shields.io/badge/SUGGEST%20A%20MECHANIC-201A32?style=for-the-badge&logo=github&logoColor=EAD7BE" alt="Suggest a mechanic" />
</a>
<a href="https://github.com/EidolonWorks/Hinmyth/issues/new?title=%5BDESIGN%20QUESTION%5D%20">
  <img src="https://img.shields.io/badge/ASK%20A%20DESIGN%20QUESTION-201A32?style=for-the-badge&logo=github&logoColor=EAD7BE" alt="Ask a design question" />
</a>
<a href="https://github.com/EidolonWorks/Hinmyth/stargazers">
  <img src="https://img.shields.io/badge/FOLLOW%20THE%20PROJECT-201A32?style=for-the-badge&logo=github&logoColor=EAD7BE" alt="Follow the project" />
</a>

</div>

### Before you open an issue

<details>
  <summary><strong>What makes a useful contribution?</strong></summary>

  1. Describe the character or world problem you are trying to solve.
  2. Explain a concrete example or edge case.
  3. Suggest one or more ways the system could respond.
  4. Note trade-offs, exploits, or performance concerns where relevant.

  Design critiques and alternative approaches are welcome.
</details>

## Project Remorse

<details>
  <summary><strong>A separate narrative concept</strong></summary>

  Project Remorse is a distinct idea with a different emotional centre. Where Project Legacy explores what it means for a world to remember, Project Remorse is intended to explore loss and what remains afterwards. More details will be published if it receives its own repository.
</details>

## Creative ownership & license

The **code** in this repository is released under the [MIT License](LICENSE). The repository's LICENSE separately describes the creator's ownership position for Project Legacy's concept, narrative design, worldbuilding, characters, and creative vision. Please read the LICENSE for the complete terms before reusing or adapting materials.

For authorship context: [Project Legacy concept document — December 06, 2026](https://drive.google.com/file/d/11ytInVQAoZLE7Gy-K98TfkLfZnt_9NXs/view?usp=drive_link).

---

<div align="center">
  <img src="https://raw.githubusercontent.com/EidolonWorks/Hinmyth/main/assets/project-legacy-footer.svg" width="100%" alt="Every choice leaves a trace" />
  <sub>PROJECT LEGACY · AN EIDOLONWORKS CONCEPT</sub>
</div>
