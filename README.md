# CompAInion — Game Substrate

## Project Overview

**CompAInion** is an exploratory research and development project investigating a persistent AI companionship and interaction layer for video games.

Its purpose is not merely to automate gameplay or answer questions about games. The broader objective is to help players rediscover, extend, and share meaningful experiences in the worlds they play—whether they are entering a world for the first time or returning to one they already know.

The project is **replay-first, but not replay-only**. It aims to support first-time journeys as well as renewed experiences in familiar worlds.

Two complementary forms of player interaction are central to the concept:

- **AI Companion / Co-player:** A persistent AI presence that can accompany the player, collaborate in gameplay, participate in decisions, and potentially interact directly with a game's environment.
- **AI Advisor / Guide:** A context-aware system that can provide walkthrough assistance, strategic recommendations, explanations, and adaptive hints while respecting the player's preferred level of assistance and desire to discover things independently.

These are complementary capabilities, not competing product directions. The intended experience may combine them, with the player's preferences and the capabilities of each game determining how CompAInion participates.

## Experiential Philosophy

The central design problem is not simply how to make an AI play a game. It is how AI can make existing game worlds feel meaningful, engaging, and discoverable over time.

The design discussions have established several guiding ideas:

- **Replay-first rediscovery:** Help familiar worlds retain their capacity for curiosity, wonder, and meaningful discovery.
- **Persistent companionship:** Develop continuity in the relationship between player and companion rather than treating every interaction as an isolated support request.
- **Player sovereignty:** The player remains the authority over their experience. Assistance, participation, and orchestration should respect player choice and configured boundaries.
- **Mystery-preserving guidance:** Help should be contextual and adaptive. It should be possible to guide a player without unnecessarily revealing discoveries or solving the experience for them.
- **Experiential continuity:** Preserve relevant histories, relationships, and developments within a world, with the longer-term possibility of continuity between different worlds.
- **Bounded experiential surprise:** The system may create or surface unexpected experiences, but within player-defined and calibrated boundaries that protect trust, coherence, and agency.

These are design intentions established through conceptual discussions. They are not claims that the corresponding systems have already been implemented.

## The Portal and Companion Experience

The project envisions a central **portal** through which players can access their games and CompAInion experiences.

The portal is intended to provide a consistent point of interaction with the broader system, including the player's companion and the experiences associated with different game worlds.

The companion is envisioned as a persistent, configurable AI presence. Its identity, interaction style, and degree of participation should be shaped by the player rather than imposed by the system.

The portal, persistent companion, and associated continuity mechanisms remain conceptual design targets. Their detailed architecture and implementation will be determined through research and experimentation.

## Game Integration and the Game Substrate

CompAInion is not intended to be limited to one game, engine, platform, or integration technique.

Different games expose different opportunities and restrictions. Integration may therefore range across several levels:

- **External guidance and companion interaction:** Context supplied by the player or other external sources, without modifying the game.
- **Overlay-based interaction:** An external interface that can provide assistance or companion interaction alongside gameplay.
- **Telemetry and state observation:** Reading available game, system, or network information to establish context.
- **Game-specific adapters and mods:** Integrations that expose more detailed game state or enable controlled interaction.
- **Deeper runtime integration:** More extensive participation where a game's architecture, tooling, and technical constraints make it feasible.

The **Game Substrate** is the longer-term effort to establish reusable foundations for supporting these different game environments. Individual games may require distinct adapters, but the broader intelligence, companion, memory, and orchestration capabilities should not need to be reinvented independently for every title.

This is an architectural direction under investigation, not an existing unified runtime.

## Project Origins and Early Exploration

Some of the earliest exploration surrounding this concept involved **AzerothCore**. That work provided an initial opportunity to consider how AI-driven capabilities might interact with an existing game server environment.

AzerothCore was an early exploration, not a finalized architectural direction. The project is not limited to AzerothCore, World of Warcraft, or any single game ecosystem.

As the concept developed, the discussions expanded beyond direct game interaction to include persistent companionship, adaptive guidance, continuity, mystery preservation, and experiences that could span multiple game worlds.

## Initial Practical Direction: PlayStation 3

The **PlayStation 3** was selected as an initial experimental platform because it offers a concrete environment for investigating game interaction, system behavior, networking, and the practical limits of AI participation.

The PS3 is an initial development and experimentation target, not a limitation on the project's eventual scope.

### Initial Game Target: Diablo III

**Diablo III** was selected as the preferred first game for PS3-focused experimentation.

The choice is both practical and personal: the development process should produce something genuinely interesting to use, not merely demonstrate technical feasibility.

Potential investigation areas include:

- Understanding the player's situation and surroundings.
- Recognizing enemies, encounters, and environmental events.
- Providing contextual combat, equipment, skill, and build guidance.
- Supporting objectives and progression.
- Investigating whether an AI companion could participate alongside the player.

These are prospective investigation areas, not existing capabilities.

### Other Experimental Directions

The conversations have also explored console-to-console interaction, multiplayer behavior, and the possibility of investigating the infrastructure behind experiences such as **Demon's Souls** online play.

These investigations are distinct from the initial Diablo III target. They are exploratory technical directions and should not be interpreted as evidence that a replacement server, multiplayer service, or CompAInion integration has been completed.

## Candidate Games and Research Environments

The project may eventually benefit from a broad range of games, selected for different experimental purposes rather than treated as interchangeable integration targets.

Potential evaluation dimensions include:

- Modding and extension capabilities.
- Availability of game-state telemetry or APIs.
- Feasibility of overlays and external assistance.
- Opportunities for companion interaction or co-play.
- Persistence, exploration, mystery, and narrative continuity.
- Suitability for replay, rediscovery, and adaptive guidance.
- Multiplayer architecture and the risks or restrictions associated with modifying it.

The conversations have identified games and franchises—including Bethesda RPGs, No Man's Sky, Final Fantasy, and Myst/Uru—as potentially valuable research subjects for different reasons. Their inclusion in discussions does not mean they have been selected as implementation targets or successfully integrated.

## Development Philosophy and Evidence

The project will distinguish clearly between:

- **Concepts:** Ideas and capabilities being explored.
- **Design decisions:** Directions explicitly selected during project discussions.
- **Research:** Technical questions and investigations.
- **Experiments:** Practical attempts to validate an approach.
- **Findings:** Results supported by testing or other evidence.
- **Implemented capabilities:** Functionality that has actually been developed and demonstrated.

Ideas must not be presented as completed functionality. A successful experiment in one game or environment must not be treated as proof that the same capability will work across other games.

Development should proceed incrementally. Practical results, documented constraints, and evidence should guide architectural decisions.

## Current Status

CompAInion is in its conceptual design, research, and early experimentation phase.

| Area | Status |
|---|---|
| Overall project concept | Established |
| Companion / co-player and advisor / guide directions | Established design objectives |
| Replay-first experiential philosophy | Established design direction |
| Player sovereignty and bounded surprise | Established design principles |
| Portal and persistent companion | Conceptual design |
| Cross-world continuity and orchestration | Long-term conceptual direction |
| AzerothCore | Early exploration |
| PlayStation 3 as initial experimental platform | Selected direction |
| Diablo III as initial PS3 game target | Selected target |
| Other games and franchises | Candidate research environments |
| Deep game-specific integrations | To be investigated and validated |
| Unified cross-game Game Substrate | Long-term architectural objective |

No complete cross-game AI platform, persistent companion runtime, autonomous gameplay system, or universal game integration layer is currently claimed to exist.

## Project Records and Traceability

The `extracted_chats/` directory preserves exported project conversations in their original Markdown and raw JSON formats.

These records are source material for reconstructing project history, understanding why decisions were made, and distinguishing user-approved directions from suggestions, hypotheses, and untested proposals.

Project documentation should be evaluated against those source records and updated as the project evolves.

## Guiding Objective

Build an AI system that can do more than talk about games.

Build one that can understand the experience, accompany the player, help preserve discovery, participate where appropriate, and support meaningful continuity across the worlds people love.
