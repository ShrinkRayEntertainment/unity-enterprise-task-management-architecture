# Native Object Linking: Binding the Roadmap to the Asset

A web ticket is a dead text string. It describes a piece of your game, but it has absolutely no physical connection to the engine.

Every time a developer reads a Jira ticket that says "Fix the combat animator," they pay a cognitive search penalty. They must alt-tab out of the browser, open the Unity Editor, navigate the project hierarchy, and hunt for the specific asset. Over a two-year production cycle, this friction costs hundreds of hours of lost momentum.

**Mighty Tasks** eradicates the search penalty through Native Object Linking.

## The Fragility of File Paths

Attempting to link external web tickets to internal engine files usually relies on string-based file paths. This is structurally fragile.

Game development requires constant refactoring. The moment you move `CombatAnimator.controller` to a new folder to clean up your project, a string-based path breaks. The web ticket becomes a dead link. Enterprise architecture demands permanence.

## The ID Serialization Architecture

Unity tracks every asset via a Global Unique Identifier (GUID) and tracks scene objects via unique IDs. Because Mighty Tasks operates as a native engine extension utilizing local JSON storage, it bypasses fragile text strings entirely. It serializes the physical ID directly into the task metadata.

The work order and the engine asset are permanently fused. This structural binding transforms the task manager from a passive reading interface into an active execution engine.

## Telemetry and Execution

Mighty Tasks does not rely on hidden double-click gestures. Execution is explicit, driven by the Task Editor and the Scene View Overlay.

* **The Task Editor (Locator Button):** Every linked task features a dedicated 📍 execution button in the inspector.
* **For Scene GameObjects:** Clicking 📍 sets `Selection.activeGameObject` and immediately fires `SceneView.FrameSelected()`, snapping your viewport directly to the problem.
* **For Project Assets & Prefabs:** Clicking 📍 triggers `EditorGUIUtility.PingObject()`, instantly highlighting the file in the Project window.


* **The Scene View Command Overlay:** When you select a task scoped to a GameObject, Mighty Tasks summons a contextual toolbar directly inside the Scene View. This exposes explicit execution commands:
* **PerfectF-Style Framing:** Frame the object in the camera view seamlessly without overriding your current Hierarchy selection.
* **Hierarchy Selection:** Force the linked GameObject to become the active `Selection.activeGameObject`.


* **World Space Telemetry:** Task context lives in the environment. Selecting a task renders spatial markers over linked GameObjects. These use `PickingMode.Ignore` to prevent blocking your workflow. Hovering these markers in screen space reveals the task title and completion status, providing environmental context without intercepting your mouse clicks.

Stop hunting for your work. Stop relying on dead text strings in a browser tab. Link the asset directly to the architecture, execute the task, and close the ticket.
