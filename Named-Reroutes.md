# Named Reroutes

Named Reroutes are a two-node system for tagging a wire with a persistent name and color, then re-tapping that same value from anywhere in the Blueprint — including across different graphs. Where a standard Reroute node is an anonymous waypoint, a Named Reroute is a *named value tap*: one Declaration captures the value, and any number of Usage nodes read it back.

---

## The Two-Node Pattern

| Node | Pins | Role |
|---|---|---|
| **Declaration** | Input + Output | Captures the value and assigns it a name and color |
| **Usage** | Output only | Re-exposes the captured value at any other point in the graph |

```
[Source Node] ──► [Declaration: MyValue] ──► (continues as normal wire)
                         │
                         ▼ (via GUID)
              [Usage: MyValue] ──► [Destination A]
              [Usage: MyValue] ──► [Destination B]
              [Usage: MyValue] ──► [Destination C]  ← different graph
```

A **Declaration** node has both an input pin (where the source value enters) and an output pin. A **Usage** node exposes only an output pin — it reads the value captured by its paired Declaration and makes it available at that point in the graph. Each pair is linked by a stable GUID that survives renaming, copy/paste, undo, and Blueprint recompilation.

---

## Adding Named Reroutes

**1. Place a Declaration**
Right-click in any Blueprint graph and search for **"Add Named Reroute Declaration"**. The node is placed with a default name (`Name`) and a blue title color. Connect a wire to the input pin to capture the value.

**2. Rename it**
Double-click the node title to rename it inline, or open the **Details** panel and edit the **Name** property. Names are automatically validated to be unique within the Blueprint — a numeric suffix is appended if a conflict exists.

**3. Change the color**
In the **Details** panel, click the **Node Color** swatch. All Usage nodes sharing this Declaration update their title color immediately.

**4. Create a Usage**
Right-click the Declaration and choose **Create Reroute Usage**, or search for the Declaration's name in the action menu of any target graph. The Usage node appears with only an output pin — wire it to any input that needs the value.

---

## Context Menu Actions

Each node type adds entries to the graph editor's right-click context menu under **Node Actions**.

### On a Reroute (Knot) Node

| Action | Description |
|---|---|
| Convert to Named Reroute | Replaces the Knot node with a new Named Reroute Declaration, preserving all incoming and outgoing connections. If the Knot had outgoing links, a matching Usage node is placed immediately to the right and wired up. The Knot's pin type is resolved and applied to the new Declaration automatically. |

### On a Named Reroute Declaration

| Action | Description |
|---|---|
| Select Named Reroute Usages | Opens the Blueprint's Find Results panel and searches for all Usage nodes that reference this Declaration by name. Results are scoped to the current Blueprint only. |
| Create Reroute Usage | Spawns a new Usage node immediately to the right of the Declaration (offset by 144 units), already linked and typed. |
| Convert to Reroute | Replaces this Declaration *and all its Usage nodes across all graphs* with a single standard Reroute (Knot) node placed at the Declaration's position. All incoming and outgoing connections from both the Declaration and every Usage are transferred to the new Knot. |

### On a Named Reroute Usage

| Action | Description |
|---|---|
| Select Named Reroute Declaration | Navigates to the graph containing the paired Declaration, clears the current selection, selects the Declaration node, and zooms to fit it in view. Opens the correct graph tab automatically. |
| Convert to Reroute | Same as the Declaration's "Convert to Reroute" if the Declaration still exists. If the Usage is orphaned (its Declaration was deleted), replaces only this Usage with a standard Reroute node, preserving its outgoing connections. |

---

## Jump to Definition

Both node types support Unreal Engine's standard **Jump to Definition** action (right-click menu or keyboard shortcut). The behavior is intentionally asymmetric:

| Node | Behavior |
|---|---|
| Declaration | Opens the Find Results panel and searches for all Usage nodes referencing this Declaration by name — effectively "find all usages." Only available if at least one Usage node exists. |
| Usage | Navigates directly to the Declaration node in whichever graph it lives in: opens the graph tab, selects the Declaration, and zooms to fit. Only available if the Declaration is valid. |

---

## Type System

Named Reroutes use Unreal's wildcard pin system. The pin type is resolved when a wire is connected to the Declaration's input or any Usage's output.

**Type propagation** works as follows:

1. When the Declaration's input pin receives a connection, its output pin type is updated to match
2. The resolved type is then pushed to **every Usage** node's output pin in the Blueprint
3. Every node downstream of those Usage outputs is notified of the type change via `PinConnectionListChanged`

If the Declaration's input is disconnected and no Usage outputs are connected, all pins reset to `Wildcard`.

---

## Behavior Reference

| Event | Affects | What Happens |
|---|---|---|
| **Rename Declaration** | All Usages | Name is validated for uniqueness (numeric suffix appended if needed). All Usage nodes reconstruct to update their displayed title. The Blueprint action database refreshes so the renamed Declaration appears correctly in action menus. |
| **Recolor Declaration** | All Usages | All Usage nodes immediately notify their graph of a visual change, causing the title bar color to update in real time across every graph. |
| **Delete Declaration** | All Usages | All Usage nodes have their Declaration pointer cleared and reconstruct, leaving them in an **"Invalid Named Reroute"** state. They display a black title bar and remain in the graph until manually deleted or converted. |
| **Copy & Paste Declaration** | Pasted copy | The pasted Declaration receives a brand-new GUID, making it fully independent from the original. The name is also made unique. Co-pasted Usage nodes (pasted in the same operation) automatically adopt the new Declaration via their object reference — no manual re-linking required. |
| **Copy & Paste Usage only** | Pasted copy | The pasted Usage retains its `DeclarationGuid` and resolves back to the original Declaration on the next reconstruct. It becomes an additional Usage of the same Declaration. |
| **Undo / Redo** | Both | After any undo, Usage nodes re-resolve their Declaration from the stored GUID, reconnect the structural input pin, and propagate the pin type. Declaration nodes re-run type propagation to restore all Usage types. |
| **Blueprint Recompile** | Both | During compilation, Usage nodes are transparent: they trace upstream through the Declaration's input chain (through Knot nodes and chained Declarations) to find the first real source pin, then reconnect all consumers to that pin directly before removing themselves. |

---

## Action Menu Filtering

Usage node spawners only appear in a Blueprint's action menu if a matching Declaration (identified by GUID) exists somewhere in that Blueprint. This prevents stale entries from accumulating in the action panel after Declarations are deleted. The action database refreshes automatically whenever a Declaration is placed, renamed, or destroyed.

---

## Cross-Graph Usage

Usage nodes can be placed in any graph within the same Blueprint — event graphs, function graphs, macro graphs, and Animation Blueprints. The Declaration is found by searching all graphs in the owning Blueprint via `GetAllGraphs` when resolving by GUID.

> **Note:** Named Reroutes cannot span *across* different Blueprint assets. To share a value between Blueprints, use a Blueprint interface, function call, or variable.

---

## Compiler Expansion

During Blueprint compilation the Named Reroute system is fully transparent to the compiled output:

1. The Usage node's hidden structural input pin is disconnected
2. The compiler calls `TraceToRealInput()` on the Declaration, which walks upstream through Knot nodes and chained Declarations to find the first real (non-reroute) source pin
3. All consumers of the Usage's output pin are reconnected directly to that real source pin
4. The Usage node removes itself from the graph

This means Named Reroutes have **zero compiled overhead** — they exist only in the editor graph and leave no trace in the compiled Blueprint bytecode.

---

## Naming Rules

> Declaration names must be unique **per Blueprint**, not per graph. Two Declarations in the same Blueprint cannot share a name even if they live in different function graphs. If you paste a Declaration whose name already exists, a numeric suffix is appended automatically (e.g., `Name` → `Name1`).

---

## Orphaned Usage Nodes

If a Declaration is deleted and its Usages are left behind, each Usage enters an invalid state:

- Title bar turns **black**
- Title text reads **"Invalid Named Reroute"**
- The output pin resets to `Wildcard`
- The node remains functional as a graph element (can be selected, moved, deleted)

To recover:
- **Undo** the Declaration deletion to restore the pair
- **Right-click → Convert to Reroute** to replace the Usage with a standard Knot node (preserving its outgoing connections)
- **Delete** the orphaned Usage nodes if they are no longer needed

---

*Next: [Wire Animation](Settings-Wire-Animation)*