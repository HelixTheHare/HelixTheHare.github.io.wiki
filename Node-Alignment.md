# Node Alignment

The **Node Alignment** module is a graph-aware layout engine that arranges selected nodes into a clean, readable structure. It traverses the execution graph, places data chains, resolves overlaps, straightens wires, and aligns branches — all in one keypress.

---

## How It Works

When triggered, the alignment system performs a **flood-fill** across the selected nodes using execution pin connections, discovering all independent execution graphs. Each graph is processed separately so disconnected subgraphs don't interfere with each other.

An **anchor node** is identified for each graph (typically the leftmost or highest-priority execution root). The anchor is snapped to the blueprint grid, then the recursive layout begins.

The engine uses a `ClaimedGridCells` set to prevent node overlap. Each node claims its grid cells after placement, and subsequent placements are pushed downward or rightward to avoid already-claimed space.

### Execution Layout

Each execution node is placed right of its predecessor. Its output execution pins are sorted by pin index, then branches are laid out top-to-bottom with Y-tracking to prevent stacking. Recursion continues depth-first through the execution chain.

### Data Chain Layout

For each data input pin on an execution node, the system traverses backward through connected data nodes (those without execution pins), placing them in a "data rib" to the left of the execution node. Child data chains cascade recursively.

---

## Keybinds

| Key | Action |
|-----|--------|
| `F` (default) | **Full Alignment** — expands selection through all connected execution and data pins, then aligns the full connected graph |
| `G` (default) | **Selected-Only Alignment** — aligns only the explicitly selected nodes without expanding the selection |

---

## Settings

### General

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Enable Plugin** | `bool` | `true` | Global toggle for all Gridline Nodes features. Disabling this suppresses all keybinds and processing. |
| **Enable for Blueprint Graphs** | `bool` | `true` | Restrict node alignment to Blueprint event graphs and function editors only. |
| **Enable for Animation Graphs** | `bool` | `true` | Allow node alignment to run in Animation Blueprint graphs as well. |

### Node Alignment

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Enable Node Alignment** | `bool` | `true` | Enables the alignment keybind and processing pipeline. When disabled, the keybind has no effect. |
| **Alignment Keybind** | `FInputChord` | `F` | Key combination to trigger full alignment. Expands the selection outward through all execution and data connections before aligning. |
| **Selected-Only Alignment Keybind** | `FInputChord` | `G` | Aligns only the currently selected nodes without expanding to their full connected execution graph. |
| **Straighten Execution Wires** | `bool` | `true` | When placing the first output execution node, aligns it vertically so its input execution pin matches the Y-position of the predecessor's output — producing a perfectly straight horizontal wire. |
| **Group Alignment Mode** | `enum` (`Right of Predecessor`, `Left with Predecessor`) | `Right of Predecessor` | *Right of Predecessor*: places the node group strictly to the right of the preceding execution node. *Left with Predecessor*: aligns the left edge with the predecessor's left edge, shifting right only as needed. Results in a more compact vertical layout. |

---

## Partial Selection

Pressing the **Alignment Keybind** (`F` by default) expands your selection through all connected execution and data pins before aligning — it effectively selects the full connected graph from your starting selection and processes it.

The **Selected-Only Keybind** (`G`) aligns only the nodes you have explicitly selected, without expanding. This is useful for fine-tuning a portion of a larger graph without disturbing other nodes.

---

*Back to [Home](Home)*