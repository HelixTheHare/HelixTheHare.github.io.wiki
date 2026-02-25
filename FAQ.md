# FAQ

Common questions and troubleshooting steps.

---

## Installation & Setup

### My wires look the same after installing. What's wrong?

Check the following in order:

1. **Is the plugin enabled?** Go to **Edit → Plugins**, search for *Gridline Blueprints*, and confirm the checkbox is ticked. Restart the editor if you just enabled it.
2. **Is the master toggle on?** Go to **Edit → Project Settings → Plugins → Gridline Blueprints** and confirm **Enable Plugin** is checked.
3. **Is the graph type supported?** See [Compatibility](Compatibility#supported-graph-types). Material editors and other custom graph types are not affected.
4. **Is another plugin overriding the drawing policy?** If another plugin also registers a drawing policy factory for Blueprint graphs, it may take priority. See [Compatibility — Other Editor Plugins](Compatibility#other-editor-plugins).

---

### Will this affect my shipped game?

No. Gridline Blueprints is an Editor-only module. It is completely excluded from packaged builds and has zero effect on runtime performance or behavior.

---

### Can teammates use different settings?

Yes. Settings are stored per-user in `Config/DefaultEditorPerProjectUserSettings.ini`. Unless that file is committed to source control and shared, each team member has independent settings.

---

## Routing & Wire Paths

### Wires are still overlapping even with Wire Spacing enabled.

Wire spacing only separates segments that are detected as running in parallel. A few things to check:

- Increase **Spacing Distance** — the default 16px may not be enough for your graph density
- Increase **Node Avoidance Padding** — this gives wire spacing more room to work before segments converge
- If wires travel through U-turns, the spacing algorithm runs in a separate pass. Very complex U-turn geometry may not always be detected as parallel

---

### Node avoidance is causing wires to take very long or strange paths.

1. Switch **Avoidance Style** from `Complex` to `Simple` — the complex routing algorithm may be over-aggressively adding segments in tight spaces
2. Reduce **Avoidance Padding** — if the padding value is large relative to your node spacing, the system sees more collisions than exist visually
3. Temporarily **disable Node Avoidance** to confirm it is the source of the unexpected path, then re-enable and fine-tune

---

### What is a U-turn wire and why do my wires look odd?

A U-turn wire is a connection where the output pin is positioned to the **right** of the input pin — meaning the wire must travel backwards. Gridline Blueprints detects this and routes the wire up or down, around the back, and in from the correct side. The height of the U-turn is calculated to avoid overlapping nearby wires.

If U-turn wires look incorrectly routed, check that Node Avoidance and Wire Spacing are both enabled, as the three systems coordinate their passes.

---

### Can I control exactly where a wire bends?

Not directly through settings — the bend position is determined by the [Bend Position (WirePathBias)](Settings-Routing#bend-position-wirepathbias) setting, which applies globally. For precise manual control over wire paths, use **Reroute nodes** to add explicit waypoints. Consider enabling [Hide Reroute Nodes](Settings-Reroute-Nodes) to keep these waypoints invisible while still controlling routing.

---

## Reroute Nodes

### How do I find and edit a hidden reroute node?

Hover your cursor over the wire near where the reroute node is placed — it will appear and become selectable. Alternatively, temporarily disable **Hide Reroute Nodes** in settings to make all reroute nodes visible at once.

### Can I still box-select hidden reroute nodes?

Yes. Hidden reroute nodes are still present in the graph and will be included in a selection box if the box encompasses their position, even while they're invisible.

---

## Appearance

### My corners are sharp even though Corner Size is set above 0.

Corner Size is automatically clamped to never exceed [Pin Length](Settings-Routing#pin-length). If Pin Length is set lower than your desired Corner Size, increase Pin Length first.

---

## Junctions

### Which wire gets the Break/Jump treatment at a crossing?

The wire drawn **earlier** in the current frame is treated as the lower layer and receives the Break gap or Jump arc. The later-drawn wire is uninterrupted. This ordering is determined by Unreal's internal pin draw order and is not directly configurable.

---

## Performance

### The editor feels slower after enabling the plugin. What can I do?

In large graphs, the routing pipeline runs per wire per frame. To reduce overhead:

1. **Disable Flow Animation** if enabled, or switch **Animated Wire Types** to `SelectedOnly`
2. Switch **Node Avoidance Style** to `Simple` — Complex avoidance does more work per wire
3. Disable **Node Avoidance** entirely if your graph is well-organized and doesn't need it
4. Disable **Junctions** — intersection detection checks every wire pair per frame

---

## Named Reroutes

### I deleted a Declaration and now my Usage nodes show "Invalid Named Reroute."

Deleting a Declaration orphans all its Usage nodes. You can either **undo** the deletion to restore the pair, right-click each Usage and choose **Convert to Reroute** to replace them individually with standard Reroute nodes, or simply delete the orphaned Usage nodes.

### Why does my pasted Declaration have a different name?

Each pasted Declaration is treated as a brand-new independent node and assigned a fresh GUID. If the pasted name already exists in the Blueprint, a numeric suffix is appended automatically to keep all Declaration names unique. This is intentional — it prevents ambiguity when both the original and the pasted copy are present in the same Blueprint.

### Can a Named Reroute Declaration be referenced from a different Blueprint?

No. Named Reroutes are scoped to a single Blueprint asset. The GUID resolution searches only the graphs belonging to the Blueprint that owns the Usage node. To share a value between Blueprints, use a Blueprint interface, function call, or variable.

### The "Create Reroute Usage" context menu item is not appearing.

Context menu extensions are registered when the plugin loads. If the menu items are missing, verify the plugin is enabled and try restarting the editor. If the issue persists on a Declaration node, check that the node's Details panel shows a valid `VariableGuid` — a missing GUID indicates a serialization problem with the asset.

### Can I use Named Reroutes across function graphs and the event graph in the same Blueprint?

Yes. Usage nodes search all graphs in the owning Blueprint when resolving their Declaration. A Declaration in the event graph can be referenced by a Usage in a function graph and vice versa.

### Will Named Reroutes affect compiled Blueprint performance?

No. During compilation, Usage nodes are fully expanded away: the compiler traces upstream to the real source pin and reconnects all consumers directly. Named Reroutes leave no trace in compiled Blueprint bytecode and have zero runtime overhead.

### Does this work with Animation Blueprints?

Yes. Gridline Blueprints hooks into the base AnimGraph drawing policy. The **Enable for Blueprint Graphs** toggle covers both Blueprint event/function graphs and AnimGraph editors.

### Does this work with [some other plugin]?

See [Compatibility — Other Editor Plugins](Compatibility#other-editor-plugins). Plugins that replace the Blueprint drawing policy may conflict. Plugins that only modify node appearance or add new node types are generally fully compatible.

---

*Have a question not answered here? Please open an issue on the [GitHub repository](../../issues).*