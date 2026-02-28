# FAQ

Common questions and troubleshooting steps.

---

### Will this affect my shipped game?

No. Gridline Blueprints is an Editor-only module. It is completely excluded from packaged builds and has zero effect on runtime performance or behavior.

---

### Does this work with Animation Blueprints?

Yes. Gridline Blueprints hooks into the base AnimGraph drawing policy. The **Enable for Blueprint Graphs** toggle covers both Blueprint event/function graphs and AnimGraph editors.

---

### Does this work with [some other plugin]?

See [Compatibility — Other Editor Plugins](Compatibility#other-editor-plugins). Plugins that replace the Blueprint drawing policy may conflict. Plugins that only modify node appearance or add new node types are generally fully compatible.

---

### My wires look the same after installing. What's wrong?

Ensure the plugin is enabled in Edit → Plugins → Gridline Blueprints and that Enable Plugin is checked in Project Settings. A full editor restart after enabling is recommended.

---

### Wires are still overlapping even with Wire Spacing enabled.

Wire spacing operates on segments that are detected as parallel. If wires share the same path through complex U-turn geometry, spacing detection may not classify them as parallel. Try increasing Node Avoidance Padding to spread segments further apart before the spacing pass runs.

---

### Node avoidance is causing wires to take very long or strange paths.

Switch Avoidance Style from Complex to Simple. If that still produces unwanted results, temporarily disable node avoidance to confirm it's the source of the issue, then adjust Avoidance Padding.

---

### How do I access hidden reroute nodes to move or delete them?

Hover your mouse cursor over the wire near where the reroute node is placed. The node will appear and become selectable. You can also disable Hide Reroute Nodes temporarily to see all reroute nodes in the graph at once.

---

### Does flow animation impact editor performance?

Flow animation forces a redraw on every tick for animated wires. In very large graphs, using SelectedOnly as the Animated Wire Types setting limits this to wires near the currently selected node, which substantially reduces overhead.

---

### What are junctions and what styles are available?

Junctions are visual indicators shown where two unrelated wires cross each other. There are four styles: Break (gap in the crossing wire), Jump (arc over the crossing), Ring (circle outline at the crossing), and Disc (filled circle). You can adjust the Junction Size (8–32px) to match your preference.

---

### I deleted a Declaration and now my Usage nodes are broken. What do I do?

Deleting a Declaration orphans all its Usage nodes — they will display a black title bar and the label "Invalid Named Reroute." You can either undo the deletion to restore the Declaration, right-click each Usage and choose Convert to Reroute to replace them individually with standard Reroute nodes, or simply delete the orphaned Usage nodes.

### Can a Named Reroute Declaration be referenced from a different Blueprint?

No. Named Reroutes are scoped to a single Blueprint asset. The GUID resolution searches only the graphs belonging to the Blueprint that owns the Usage node. To share a value between Blueprints, use a standard Blueprint interface, function call, or variable.

### Can I use Named Reroutes across function graphs and the event graph in the same Blueprint?

Yes. Usage nodes search all graphs in the owning Blueprint when resolving their Declaration. A Declaration in the event graph can be referenced by a Usage in a function graph and vice versa.

*Have a question not answered here? Please open an issue on the [GitHub repository](../../issues).*