# Settings — Node Avoidance

Node Avoidance detects when a wire's path would travel through a node it isn't connected to and reroutes it around that node automatically.

> **Location:** Edit → Project Settings → Plugins → Gridline Blueprints → **Node Avoidance**

---

## Enable Node Avoidance

| | |
|---|---|
| **Type** | `bool` |
| **Default** | `true` |

Master toggle for the node avoidance system. When disabled, wires route directly along their calculated path and may pass visually through unconnected nodes.

---

## Avoidance Style

| | |
|---|---|
| **Type** | `ENodeAvoidanceStyle` (enum) |
| **Default** | `Complex` |
| **Condition** | Requires *Enable Node Avoidance* to be on |

Determines the algorithm used to route around a blocking node.

| Value | Description |
|---|---|
| `Simple` | Shifts the wire's vertical segment **horizontally** to move it past the blocking node. Efficient and produces clean results for most standard graph layouts. |
| `Complex` | Adds **additional segments** to fully route the wire above or below a blocking node, even if doing so requires extra turns. Handles tall nodes, tightly packed graphs, and cases where simple horizontal shifting isn't sufficient. *(Default)* |

**Which should I use?**

Start with `Complex`. It handles the widest range of cases correctly. If you notice wires taking unexpectedly long routes or the graph is very large and you want better rendering performance, switch to `Simple`.

---

## Avoidance Padding

| | |
|---|---|
| **Type** | `int32` |
| **Default** | `16` |
| **Range** | 0 – 64 |
| **Condition** | Requires *Enable Node Avoidance* to be on |

The minimum pixel clearance kept between a routed wire and the edge of any node it routes around. Higher values prevent wires from hugging node edges too tightly.

| Value | Effect |
|---|---|
| `0` | Wires route flush against node boundaries |
| `16` | Default clearance — wires stay comfortably clear *(Default)* |
| `64` | Wide berth — wires route well away from all node edges |

---

## How Node Avoidance Works

Each frame, before wires are drawn, the routing system:

1. **Builds a bounds map** of all nodes visible in the current graph, using their actual widget geometry
2. **Checks each wire's path** against every node in the map
3. **Detects intersections** between wire segments and node bounding rectangles (plus padding)
4. **Reroutes intersecting segments** using the configured avoidance style

The avoidance check runs after [Wire Spacing](Settings-Wire-Spacing) so that spacing-adjusted positions are used for the intersection tests.

---

## Performance Note

> Node Avoidance performs a bounds check against every node in the graph for every wire drawn. In very large graphs with hundreds of nodes and many connections, this can become noticeable. If editor responsiveness is affected in large graphs, switching to **Simple** avoidance style or temporarily disabling node avoidance will help.

---

## Visual Comparison

![Node-Avoidance](https://github.com/user-attachments/assets/f5df817e-5554-4e87-95c3-91f07b3e3337)

---

*Next: [Junctions](Settings-Junctions)*
