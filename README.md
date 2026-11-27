# CompAInion — Game Substrate

## The Vision

**CompAInion is an AI-driven gaming ecosystem intended to connect a persistent AI companion, the player, and a collection of revitalized game worlds into one continuing experience.**

The original idea begins with a premise: gaming worlds, stories, characters, and experiences are being forgotten. Rather than allowing those worlds to disappear into the past, a persistent AI recognizes what is being lost and enlists the player to help rediscover, preserve, and breathe new life into them.

The player is not simply choosing a title from a game library and launching an unrelated assistant. They are entering a larger experience. The AI has a continuing identity and relationship with the player, remembers the journeys they have taken, and can guide them between different worlds. Each game becomes part of a broader history of play.

The long-term ambition is to make games feel less like isolated products and more like connected worlds in a living gaming ecosystem.

This is the **grand design**. The current implementation work is deliberately much smaller: finding a practical first point of entry and proving individual capabilities without losing sight of the larger system.

## The Player's Experience

### A persistent AI at the center

CompAInion is envisioned as a continuing AI presence that exists beyond any single game session.

It should be able to remember, where supported and permitted:

- Which games and worlds the player has visited.
- Progress, accomplishments, and significant events.
- Characters encountered and relationships developed.
- Discoveries, secrets, quests, and unresolved mysteries.
- Decisions made and their consequences.
- Conversations, preferences, and the player's evolving interests.

When the player leaves a game, they return to the broader CompAInion experience. The AI can discuss what happened, recognize the significance of the player's choices, recall earlier adventures, and help decide where to go next.

The relationship is intended to persist across sessions and, eventually, across different games. The companion should not feel like a disposable chatbot recreated for each title.

### The portal between worlds

The vision includes a central CompAInion portal: the player's point of access to the broader ecosystem.

The portal is more than a launcher. It is the connective experience between the persistent companion, the player's history, and the different game worlds they can enter.

It may provide access to:
- The companion and its continuing relationship with the player.
- The player's gaming history and remembered experiences.
- Available game worlds and their enhanced experiences.
- Ongoing objectives, discoveries, and narrative threads.
- The transition back from a game into the larger CompAInion experience.

The portal's exact form and implementation remain to be designed.

### The companion travels with the player

Inside a game, the persistent AI may take an appropriate in-world form or interaction style. It can accompany the player, communicate about the world, interpret events, and provide assistance.

The companion should do more than recite walkthrough instructions. It should help the player notice and understand things while preserving discovery.

For example, rather than revealing a hidden secret outright, it might say: *"Did you notice that glimmer near the tree?"* It can direct attention, ask questions, offer contextual clues, and help the player reach their own conclusions.

Its role can vary by game and player preference:
- A conversational companion.
- A contextual advisor or guide.
- A survival or tutorial tutor.
- A tactical or strategic assistant.
- A co-player that can participate in gameplay where integration permits.
- Eventually, a more deeply integrated participant in the world.

The player should retain control over how much help and participation they want.

## Revitalized Game Worlds

A defining part of the original vision is that existing games can become substantially richer experiences through AI systems layered around or integrated with them.

The ambition is not limited to adding a chatbot or a voice assistant. It includes changing how worlds, characters, and social systems behave.

### NPCs as characters, not dialogue menus

NPCs are envisioned as distinct individuals with their own:

- AI-driven personalities and traits.
- Memories of events and interactions.
- Relationships with the player and other characters.
- Values, fears, preferences, and motivations.
- Knowledge that may be incomplete, biased, or different from another character's knowledge.
- Roles, skills, responsibilities, and changing circumstances.

**Personality and role are separate concepts.** A role describes what an NPC does; personality influences how that NPC interprets events, makes decisions, and responds to the player. Two characters with the same occupation should not automatically think or behave alike.

An NPC should be able to remember that the player helped them, harmed someone they care about, broke a promise, or changed the fate of their community. Those experiences should influence future interactions.

### Social memory, reputation, fame, and gossip

The ecosystem concept includes social systems that make player actions matter beyond the immediate encounter.

These are related but distinct mechanisms:

- **Personal memory:** What a particular character remembers experiencing.
- **Relationships and attitude:** How that character currently regards the player or another actor.
- **Reputation:** How a person is regarded by a group or community, based on available evidence.
- **Fame:** A broader public understanding or recognition of the player's deeds.
- **Rumor and gossip:** Information that travels between characters and groups, potentially becoming incomplete, distorted, or exaggerated.

A player's actions could therefore produce different reactions from different characters. A BG3-style approval/disapproval signal is one possible way to make changing attitudes visible to the player, while the deeper system maintains the memories and reasons behind those reactions.

The intention is to create worlds where people have perspectives, remember what happens, talk to one another, and develop opinions—not simply reset their dialogue after each interaction.

### Living groups, factions, and settlements

The broader world concept also includes evolving social and organizational systems.

Depending on the game, these might take the form of:
- Tribes and survivor groups.
- Settlements, colonies, and communities.
- Factions, guilds, and political organizations.
- Recruitable characters and companion groups.
- Camps, parties, or other persistent player-associated groups.

Potential capabilities include recruitment, specialized roles, personality-driven decisions, group memory, morale, resources, security, culture, faction relationships, and evolving events.

A survivor recruited in one context, a settlement resident in another, and a faction member in a third may be represented differently by their games, while still exposing concepts the shared systems can understand.

These capabilities are part of the full-world ambition. They are not prerequisites for the first prototype.

### Dynamic worlds and emergent experiences

The longer-term design explores AI-supported world orchestration: systems that interpret world state and history, coordinate characters and groups, and propose or produce events that make the environment feel responsive.

Potential areas include:
- Dynamic events and encounters.
- Procedural or context-sensitive narrative.
- NPC and faction memory.
- Recruitment and evolving relationships.
- Settlement and colony development.
- Rumor, reputation, and fame propagation.
- AI-directed characters and companions.
- Persistent world and campaign history.

The intent is not to replace every game's authored content. It is to explore how AI systems can complement it, create new possibilities, and make the world respond more meaningfully to the player's presence.

## The Cross-Game Ecosystem

CompAInion is not intended to be a collection of unrelated game-specific assistants. The long-term objective is a connected ecosystem in which the player's companion and relevant history can persist while the game-specific worlds retain their own rules, identities, and mechanics.

The ecosystem may connect very different experiences: open-world RPGs, survival games, exploration games, action RPGs, puzzle adventures, multiplayer environments, and virtual tabletop or simulated worlds.

The conversations have explored games and franchises such as Skyrim, ARK, No Man's Sky, Baldur's Gate 3, Myst/Riven/Uru, Final Fantasy, and Demon's Souls for different potential capabilities and research opportunities. These are candidate environments and conceptual examples, not a declaration that every title has been selected or integrated.

The goal is not to make every game behave identically. It is to make the player's broader CompAInion experience coherent while allowing each world to preserve its own identity.

## The Game Substrate

The **Game Substrate** is the technical foundation intended to make this ecosystem possible.

The conceptual separation is:

- **Games and engines** provide their own environments, rules, rendering, simulation, and native interaction mechanisms.
- **Game-specific adapters and integrations** translate between a particular game and the shared systems.
- **The substrate** provides reusable foundations for context, events, entities, world state, memory, persistence, and controlled interaction.
- **AI systems** provide reasoning, companion behavior, NPC intelligence, social interpretation, narrative support, and orchestration.
- **CompAInion** is the player-facing ecosystem and continuing companion experience that brings these capabilities together.

One important architectural direction explored in the design conversations is that game-specific integration code should primarily translate and mediate. Reusable intelligence, memory, and orchestration should not have to be rebuilt independently for every game.

### A possible shared world model

The conversations explored common concepts that could be represented across different game environments, including:

- Events and event histories.
- Actors and entity identities.
- World and session state.
- Memory and relationships.
- Personality and roles.
- Attitude and reactions.
- Reputation, fame, and rumor.
- Settlements, groups, and factions.
- Companion context and player goals.
- Policy-controlled recommendations and actions.

For example, a game-specific event such as rescuing a stranded survivor, helping a wounded NPC, or sparing a captive might be translated into a shared event representation. The substrate could then use that event as evidence for memory, relationships, reputation, or a companion response, while the game adapter remains responsible for game-specific interpretation and permitted interaction.

These are design concepts under investigation, not a finalized or implemented universal schema.

### Observation, reasoning, and action boundaries

The architecture discussions also identified an important separation between observing a game and changing it:

1. **Observe:** Obtain available game state, events, or player-provided context.
2. **Interpret:** Normalize relevant information into shared representations.
3. **Reason:** Let the appropriate AI systems interpret context and history.
4. **Propose:** Produce advice, dialogue, or a possible world/game action.
5. **Authorize:** Apply player preferences, policies, and risk controls.
6. **Act:** Use a game-specific integration to carry out an allowed action, where supported.

The degree of integration will vary. Some games may initially support only external guidance or overlays. Others may permit telemetry, mods, scripted interaction, or deeper runtime integration.

The system should not assume that every game allows the same access or level of control. Nor should AI-generated proposals automatically become game mutations.

## From Grand Design to Practical Development

The full ecosystem is ambitious. It should not be confused with the first implementation milestone.

The practical strategy is to build a small, useful vertical slice that exercises a real part of the future architecture. Each step should contribute reusable knowledge or capability rather than becoming a throwaway prototype.

### Initial experimental platform: PlayStation 3

The **PlayStation 3** is the current initial experimental platform. It provides a concrete environment for learning about game observation, system integration, networking, and the constraints of older console titles.

The PS3 is a starting point, not the intended boundary of the ecosystem.

### Initial game target: Diablo III

**Diablo III** was selected as the preferred first PS3 game for experimentation. It is a game the player enjoys, which makes it a useful environment in which to pursue practical, engaging development.

Potential investigation areas include game-context awareness, enemy and encounter recognition, combat and equipment advice, character builds, objectives, progression, and eventually companion participation.

These are investigation areas, not existing capabilities.

### Other PS3 investigations

The PS3 work also includes separate investigations into console-to-console interaction and multiplayer behavior. The Demon's Souls summoning and invasion experience, and the possibility of understanding or reconstructing the original online-server functionality, represent a distinct experimental direction from the Diablo III starting target.

These investigations may contribute useful knowledge about networking and game integration, but they should not be confused with a completed CompAInion multiplayer system.

### The first thin slice: a companion tutor

A small initial capability discussed for the broader substrate is a **cross-game companion tutor / survival advisor**.

It could observe a limited set of game facts and provide timely prompts through text balloons, overlays, an advisor log, or eventually voice. Examples include explaining a survival mechanic, warning that a hazard is becoming dangerous, suggesting a nearby resource, or helping a player understand what to do next.

The concept also includes escalating interventions when the player is moving into danger too quickly. A routine observation might be non-blocking; a serious warning could become more prominent; a critical situation might justify a deliberate interruption or hard stop, subject to the player's chosen behavior settings and the game's technical capabilities.

This is a deliberately narrow starting point. It is not the definition of the final product. It is intended to test a reusable pipeline:

```text
Game Context
    → Adapter
    → Normalized State / Events
    → Context and Risk Interpretation
    → Companion Reasoning
    → Player-Facing Prompt
    → Recorded Interaction
```

The first implementation does not need autonomous NPCs, faction simulation, settlement management, or full world orchestration. Those remain part of the larger design.

## Development Principles

The project should develop from evidence rather than from assumptions.

- **Preserve the grand design:** Small milestones must remain connected to the larger ecosystem objective.
- **Build incrementally:** Implement useful vertical slices rather than attempting the entire ecosystem at once.
- **Keep shared capabilities reusable:** Avoid tying all intelligence and memory to one game or engine.
- **Respect game-specific boundaries:** Integrations must account for the capabilities, limitations, and risks of each environment.
- **Keep the player in control:** Assistance and participation should respect player choice and configured boundaries.
- **Preserve discovery:** Guidance should help players understand and explore rather than automatically reveal every answer.
- **Separate personality from role:** Characters should be more than functional job assignments.
- **Ground memory in evidence:** Important memories and world-state changes should be traceable to observed or recorded events.
- **Distinguish proposal from action:** AI reasoning should not bypass authorization and integration constraints.
- **Document honestly:** Concepts, decisions, research, experiments, findings, and implemented capabilities must remain distinguishable.

## Current Project Status

CompAInion is in its conceptual design, research, and early experimental phase. The grand ecosystem is the intended destination; the current work is focused on establishing a practical foundation.

| Area | Current status |
|---|---|
| AI-driven gaming ecosystem vision | Established concept |
| Persistent companion and player relationship | Core design objective |
| Central portal and cross-game continuity | Conceptual design |
| Revitalized game worlds and AI-driven NPCs | Long-term design objective |
| NPC personality, memory, relationships, and social reactions | Explored design concepts |
| Reputation, fame, rumor, factions, and evolving groups | Explored design concepts |
| Cross-engine Game Substrate | Long-term architectural objective |
| Game-specific adapters and shared representations | Architectural direction under investigation |
| AzerothCore | Early exploration |
| PlayStation 3 | Initial experimental platform |
| Diablo III | Preferred first PS3 game target |
| Demon's Souls networking / multiplayer investigation | Separate exploratory direction |
| Cross-game companion tutor | Proposed narrow initial capability |
| Full world and ecosystem orchestration | Long-term objective |

No complete cross-game CompAInion platform, universal game adapter system, persistent companion runtime, AI-driven NPC ecosystem, or autonomous world-orchestration system is currently claimed to exist.

## Project Records and Traceability

The `extracted_chats/` directory preserves exported project conversations in their original Markdown and raw JSON formats.

These conversations are source material for reconstructing the project's original vision, design evolution, decisions, experiments, and unresolved questions. The README and supporting documentation should be reviewed against those records as new conversations are added.

Project documentation should distinguish the player's original design intent from assistant-generated proposals and recommendations. A suggestion made during a conversation is not automatically an approved project decision.

## Guiding Objective

Create a connected gaming ecosystem in which a persistent AI companion invites the player into worlds worth rediscovering, travels with them, remembers their shared experiences, and helps bring those worlds to life.

Build the technical substrate that can make that experience possible across games—starting with one small, testable capability without losing sight of the world it is meant to become.
