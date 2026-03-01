# Frequently Asked Questions

---

### Will this affect my shipped game?

No. Gridline Blueprints is an Editor-only module (type `UncookedOnly`). It is completely excluded from packaged builds and has zero effect on runtime performance or behavior. The `.uplugin` file lists only Win64, Mac, and Linux under `PlatformAllowList`, all of which refer to editor host platforms only. Nothing from this plugin is ever compiled into a cooked game.

---

### My wires look the same after installing. What's wrong?

Check the following in order:

1. Go to **Edit → Plugins**, search for *Gridline Blueprints*, and confirm the **Enabled** checkbox is checked.
2. Go to **Edit → Project Settings → Plugins → Gridline Blueprints** and confirm **Enable Plugin** is `true`.
3. Perform a **full editor restart** — simply enabling the plugin without restarting will not activate it.
4. Verify you installed the plugin version that matches your engine version (5.6 vs 5.7). A version mismatch will prevent the plugin from loading.

---

### Does this work with Animation Blueprints?

Yes. Animation Blueprint graphs using `UAnimationGraphSchema` are explicitly supported. You can enable or disable orthogonal routing in Animation graphs independently from regular Blueprint graphs using the **Enable for Animation Graphs** toggle in General settings. This covers AnimGraph, state machine transition graphs, and blend graphs within an Animation Blueprint.

---

### Does this work with Blueprint Assist?

Yes, both plugins can be used together. Blueprint Assist handles *node layout* (repositioning and aligning nodes), while Gridline Blueprints handles *wire rendering* (drawing connections between pins). These are separate systems with no API conflicts.

In practice, after Blueprint Assist reformats a graph you may occasionally see wire spacing appear misaligned until the graph redraws on the next interaction. There are no known hard conflicts or crashes between the two plugins.

---

### Wires are still overlapping even with Wire Spacing enabled.

Wire Spacing only applies to segments that are both parallel and spatially overlapping. A few situations can cause apparent overlap:

- **Short wires** (below the Short Wire Threshold) bypass the full routing pipeline and are not spaced.
- **Wires sharing the same destination pin** are intentionally excluded from spacing relative to each other — they converge by design.
- **Zoom level** — at very low zoom, pixel density can make spaced wires appear to overlap. Zoom in to confirm.
- Try **increasing the Wire Spacing value** to 20–24 px if 16 px is insufficient for your wire thickness setting.

---

### Node avoidance is causing wires to take very long or strange paths.

This can happen when many obstacles are stacked and the avoidance pass inserts multiple detour segments. Try the following:

- Switch **Node Avoidance Style** from `Complex` to `Simple` — Simple shifts segments sideways without inserting extra geometry, which is less aggressive.
- Reduce **Node Avoidance Padding** from 16 px to 8 px or lower to tighten clearance.
- Reorganise the graph so that fewer nodes lie between connected pairs — avoidance is a complement to good graph layout, not a substitute for it.
- Disable node avoidance entirely and rely on wire spacing alone if avoidance paths are creating more clutter than they resolve.

---

### How do I access hidden reroute nodes to move or delete them?

When **Hide Reroute Nodes** is enabled, a Reroute node is hidden only while its wire is not being hovered. To reveal it:

1. Hover your mouse cursor over the wire that passes through the node's position.
2. The node will become visible and fully interactive.
3. Click to select it, drag to reposition it, or press **Delete** to remove it.

Moving your cursor away from the wire will hide the node again.

---

### Does flow animation impact editor performance?

For most graphs, the impact is negligible. The **Dot** style adds one `FSlateDrawElement::MakeBox` call per visible dot per wire, which is very lightweight. The **Pulse** style generates custom vertex geometry (a quad strip per pulse segment) every frame, which is more expensive at scale.

In very large graphs with many animated wires, consider:
- Restricting animation to `Selected Node Wires Only` or `Execution Wires Only`
- Reducing `Animation Spacing` to lower the element count per wire
- Disabling flow animation entirely when not needed

Flow animation is **disabled by default**.

---

### I deleted a Declaration and now my Usage nodes are broken. What do I do?

Deleting a Declaration orphans all its Usage nodes — they will display a black title bar and the label **"Invalid Named Reroute"**. You have three recovery options:

1. **Undo** (`Ctrl+Z`) the deletion to restore the Declaration and all its connections.
2. **Right-click** each orphaned Usage node and choose **Convert to Reroute** to replace it individually with a standard Reroute node that preserves its downstream connections.
3. **Delete** the orphaned Usage nodes if you no longer need those wire paths.

> **Note:** Orphaned Usage nodes that remain in the graph will produce a **compile error** when the Blueprint is compiled.

---

### Can a Named Reroute Declaration be referenced from a different Blueprint?

No. Named Reroutes are scoped to a single Blueprint asset. Declarations and Usages are identified by a GUID that is unique per Blueprint, and the Usage's action filter explicitly checks that a matching Declaration exists in the same Blueprint before showing the action in the context menu.

For sharing values between different Blueprint assets, use Blueprint Interfaces, event dispatchers, or standard function calls.

---

### Can I use Named Reroutes across function graphs and the event graph in the same Blueprint?

Yes. Both the Declaration search and the Usage action filter call `Blueprint->GetAllGraphs()`, which returns every graph within the Blueprint — the event graph, all function graphs, macro graphs, and so on. A Declaration placed in a function graph can have Usage nodes in the event graph, and vice versa.

Note that at compile time each graph compiles in its own context, so the Declaration's input must ultimately trace to a pin that is reachable from the same compilation context as its Usages.