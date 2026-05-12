# Sprint Capacity Formulas: Engineering Deterministic Velocity

Story points are an abstraction layer designed by Agile consultants to sell books. When you are funding your own studio, abstraction is financial suicide.

If you manage a commercial game using arbitrary "points," you cannot calculate a runway. You cannot predict a release date. You are operating on vibes and hope. Enterprise architecture requires deterministic math.

**Mighty Tasks** strips the bullshit out of Agile. We replaced speculative point systems with the **Multi-Breakdown System (MBS)** and rigid capacity formulas.

## The Velocity Delusion

A standard Jira setup encourages developers to estimate a feature at "8 points." What does an 8 mean? Nothing. It is a relative unit of effort decoupled from the physical reality of the clock.

When you operate inside Unity, time is physical. Shader compilation takes time. Lightmap baking takes time. Context-switching between C# and Photoshop destroys cognitive flow, which costs time.

To ship, you must calculate Net Capacity ($C_{net}$), not Gross Hours.

$$C_{net} = (H_{total} \times U) - T_{switch}$$

* **$H_{total}$**: Total hours allocated to the sprint.
* **$U$**: Utilization metric (Industry standard for Unity development is $0.7$, accounting for engine overhead, compile times, and import loops).
* **$T_{switch}$**: The SaaS-Tax. The cognitive penalty paid every time a developer leaves the engine to update a web ticket.

When you use a browser-based task manager, $T_{switch}$ bleeds your sprint dry. **Mighty Tasks** reduces $T_{switch}$ to zero by keeping the UI natively docked in the Unity Editor.

## The Multi-Breakdown System (MBS)

You cannot accurately estimate a monolithic epic like "Build Combat System." The human brain cannot calculate the hidden complexities of a massive architectural shift.

Estimates are only accurate at the atomic level.

The Mighty Tasks MBS enforces this reality. You break the epic down until you reach the leaf nodes—tasks so small their execution time is an undeniable fact.

The engine then handles the rollup mathematically.

$$E_{epic} = \sum_{i=1}^{n} E_{atomic\_node_i}$$

The parent epic does not have a manual estimate. Its duration is strictly the sum of its nested atomic nodes. If you add a sub-task to fix an animation state, the engine automatically recalculates the parent epic, updates the sprint capacity, and shifts the Gantt timeline.

## Solo Capacity Constraints

The solo developer is the most mathematically constrained entity in the industry. You do not have parallel execution. You are a single-threaded processor.

If you over-allocate a sprint by guessing your capacity, you will burn out and the studio will die.

Mighty Tasks enforces ruthless capacity limits. By binding atomic task estimates to the Gantt Dependency Engine, the system calculates your true velocity. If your mathematical capacity for a two-week sprint is 60 hours, and you drag 80 hours of tasks into the Active Sprint board, the UI physically flags the structural failure.

Stop guessing. Track your atomic execution. Calculate your runway. Ship the game.
