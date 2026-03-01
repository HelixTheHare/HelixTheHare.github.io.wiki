# Named Reroutes

Named Reroutes let you label a wire value once — the **Declaration** — and consume it from any number of **Usage** nodes anywhere in the same Blueprint, eliminating long wires that span large graph areas.

---

## Overview

A standard Reroute (Knot) node is a passthrough: it simply bends a wire. A **Named Reroute** pair goes further — the Declaration captures the value at the source and gives it a name; Usage nodes re-emit that value from anywhere in the Blueprint without any physical wire connecting them.

This is especially useful for:
- Values that are consumed in many places across a large graph
- Keeping function graphs and event graphs readable when passing results between them
- Replacing long diagonal wires that cross many unrelated nodes

Named Reroutes are **scoped to a single Blueprint** — they cannot be referenced across Blueprint assets.

---

## Declaration Node

A `UK2Node_NamedRerouteDeclaration` node has one input pin and one output pin, identical in layout to a standard Reroute node, distinguished by a colored title bar bearing the reroute's name.

### Properties

| Property | Description |
|----------|-------------|
| **Name** | Displayed on the node title bar and used to identify the reroute in Usage node spawners. Names are enforced to be unique within the Blueprint — a numeric suffix is appended automatically if a conflict is detected. |
| **Node Color** | The color of the title bar. Both the Declaration and all its Usage nodes share this color for visual grouping. |

### Type Inference

The Declaration's input pin drives type resolution for the entire reroute group:

1. If the input is connected to a typed pin, that type is propagated to the output pin and to all Usage nodes.
2. If the input is unconnected but a Usage's output is connected to a typed consumer, the type propagates back to the Declaration.
3. If no type information is available anywhere, all pins reset to `Wildcard`.

### Jump to Definition

Double-clicking a Declaration (or using **Jump to Definition** from the context menu) opens the **Find Results** panel filtered to all Usage nodes of that name within the Blueprint.

---

## Usage Node

A `UK2Node_NamedRerouteUsage` node has one visible output pin and one hidden structural input pin. The structural pin links the Usage to the Declaration's output for type inference and is never shown in the graph.

### Placing a Usage Node

Right-click anywhere in the graph and search for the Declaration's name. It will appear under the **Named Reroutes** category. The action is only visible within Blueprints that contain a matching Declaration.

### Multiple Usages

Multiple Usage nodes referencing the same Declaration are fully supported. Each Usage independently re-emits the Declaration's value.

### Orphaned Usages

If the Declaration is deleted, Usage nodes become orphaned. They display:
- A **black title bar**
- The label **"Invalid Named Reroute"**

An orphaned Usage node will produce a **compile error** when the Blueprint is compiled. See [Recovery Options](#recovering-from-an-orphaned-usage) below.

### Jump to Definition

Double-clicking a Usage navigates to and selects the corresponding Declaration node, zooming the view to it — even if the Declaration is in a different graph within the same Blueprint.

---

## Context Menu Actions

### On a Reroute (Knot) Node

| Action | Effect |
|--------|--------|
| **Convert to Named Reroute** | Replaces the standard Reroute node with a Declaration node (and optionally a Usage node if the reroute had outgoing connections), preserving all upstream and downstream connections. |

### On a Declaration Node

| Action | Effect |
|--------|--------|
| **Select Named Reroute Usages** | Opens the Find Results panel filtered to all Usage nodes for this Declaration within the Blueprint. |
| **Create Reroute Usage** | Spawns a new Usage node positioned adjacent to the Declaration. |
| **Convert to Reroute** | Replaces this Declaration and all its Usage nodes with a single standard Reroute node, reconnecting all downstream consumers. |

### On a Usage Node

| Action | Effect |
|--------|--------|
| **Select Named Reroute Declaration** | Navigates to and selects the corresponding Declaration node, even if it is in a different graph. |
| **Convert to Reroute** | Converts the entire Declaration and all its Usages to a standard Reroute node. |

---

## Compilation Behaviour

Named Reroute nodes are transparent to the Blueprint compiler. The compiler sees the original source pin, not the reroute pair. This is achieved through `ExpandNode`:

1. The Declaration traces its input chain **upstream** through Knots and other chained Declarations to find the first real source pin (`TraceToRealInput`).
2. All consumers — whether connected directly to the Declaration's output or via Usage nodes — are **reconnected directly to that source pin** in the intermediate compilation graph.
3. The structural input pin on each Usage node (the hidden link to the Declaration's output) is broken before compilation and never appears in the compiled result.
4. If the input chain contains a **cycle**, compilation emits a warning and leaves those consumers disconnected.
5. If a Declaration has execution pins connected, a passthrough `UK2Node_Knot` is inserted for the exec flow.

---

## Recovering from an Orphaned Usage

If you accidentally deleted a Declaration:

1. **Undo** (`Ctrl+Z`) the deletion to restore the Declaration and all connections.
2. **Right-click** each orphaned Usage and choose **Convert to Reroute** to replace it individually with a standard Reroute node that preserves its downstream connections.
3. **Delete** the orphaned Usage nodes if that wire path is no longer needed.

---

## Scope and Cross-Graph Usage

Named Reroutes are scoped to a single Blueprint asset. Within that Blueprint, they work across **all graphs** — a Declaration in a function graph can have Usage nodes in the event graph, and vice versa. The Declaration search calls `Blueprint->GetAllGraphs()` which covers every graph in the asset.

They **cannot** be referenced from a different Blueprint asset. For cross-Blueprint value sharing, use Blueprint Interfaces, event dispatchers, or standard function calls.