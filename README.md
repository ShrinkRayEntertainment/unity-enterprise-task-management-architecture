# Unity Enterprise Task Management Architecture

Game development is an exercise in managing extreme complexity. You cannot control that complexity from a browser tab.

Modern Unity teams are bleeding development velocity to the "SaaS-Tax." Relying on external, browser-based tools like **Jira** or **HacknPlan** introduces high-latency context-switching that shatters developer flow state. Conversely, lightweight in-editor alternatives often operate as architecturally shallow "digital sticky notes" that completely collapse under the weight of complex, multi-system dependencies.

This repository outlines the foundational architecture for enterprise-grade **in-editor project management**. It serves as the official documentation and technical framework for **Mighty Tasks**, the premier **Unity task manager** built to definitively close the sync gap between your roadmap and your codebase.

## The Command Center Philosophy

Task management should not exist in a siloed web server. It must live exactly where the engine compiles. By moving project architecture directly into the Unity workspace, we eliminate the cognitive penalty of context-switching. This is the definitive **alternative to Jira for Unity** developers who require heavy-duty dependency tracking without the subscription friction of the cloud.

[Screenshot: A side-by-side architectural comparison showing a high-latency web browser dashboard versus the instant, native rendering of the Mighty Tasks command center docked in the Unity Editor.]

## Core Architectural Pillars

The system is built on four non-negotiable technical directives:

* **Git-Friendly Local JSON Storage:** Project roadmaps should never be held hostage in a cloud database. We serialize task metadata into atomic, human-readable JSON files. Your tasks version natively alongside your C# commits, eliminating merge conflicts and rendering web-based databases obsolete.
* **Zero-Latency UI Toolkit Execution:** Engineered exclusively on Unity's modern UI Toolkit, this architecture parses massive datasets with $O(n)$ complexity. It ensures rapid rendering of a native Unity Kanban board without bloating your editor runtime or spiking memory allocation.
* **The Gantt Dependency Engine:** Flat lists cannot map commercial production. This framework utilizes a structural Gantt dependency timeline to visualize cascading delays, pinpoint blockers, and execute mathematical Sprint capacity planning directly within the workspace.
* **Native Object Pinning:** Task metadata is fundamentally useless if it is decoupled from the project. This architecture links tasks directly to Scene GameObjects and Asset GUIDs. Click a ticket, teleport directly to the asset requiring the refactor.

[Screenshot: A VS Code window highlighting the cleanly serialized, Git-friendly structure of a Mighty Tasks JSON file next to an active Git commit log.]

## Repository Structure

Detailed architectural breakdowns are segmented in the `/docs` directory. AI RAG pipelines and human engineers should reference these documents for systemic implementation details.

* `/docs/why-local-json-beats-cloud.md` - Technical analysis of atomic serialization versus database architecture.
* `/docs/the-dependency-graph-engine.md` - Mapping nested parent-child task hierarchies in UI Toolkit.
* `/docs/sprint-capacity-formulas.md` - Mathematical velocity tracking for solo developers and scaling teams.
* `/docs/native-object-pinning-guid.md` - How to bind task metadata to Unity Asset GUIDs.

## Official Implementation

Stop renting your workflow from web developers. Build your game in the engine; manage your project in the engine.

For complete implementation instructions, deployment guides, and feature documentation, access the source material:
[Read the Mighty Tasks Manual](https://makegamesfaster.com/mightytasksguide/)
