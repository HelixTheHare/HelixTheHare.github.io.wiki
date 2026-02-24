# Settings — Reroute Nodes

Unreal Engine's built-in Reroute nodes allow you to manually redirect a wire through an intermediate waypoint. Gridline Blueprints extends this with an optional hidden mode that makes these nodes invisible during normal graph editing.

> **Location:** Edit → Project Settings → Plugins → Gridline Blueprints → **Reroute Nodes**

---

## Hide Reroute Nodes

| | |
|---|---|
| **Type** | `bool` |
| **Default** | `false` |

When enabled, reroute nodes become visually invisible in the graph. The wire that passes through them appears as a continuous, uninterrupted line — the reroute node looks and behaves like part of the wire itself.

Hovering over the wire near a hidden reroute node will **reveal** the node, making it selectable and movable. Moving your cursor away hides it again.

---

## Behavior Details

### Hidden State
- The reroute node widget is invisible (zero opacity)
- The wire renders as if the node weren't there — a seamless segment
- The node's position still influences wire routing

### Revealed State (on hover)
- The reroute node becomes visible when the cursor is over or near it
- Full interaction is available: select, drag, delete, connect additional wires
- Behavior is identical to a normal reroute node

### Selection
- Hidden reroute nodes **can still be box-selected** even while invisible — if a selection box encompasses their position, they will be selected
- To see all reroute nodes at once for selection purposes, temporarily disable **Hide Reroute Nodes**

---

## Use Cases

**Cleaner graph presentation**
When preparing a graph for documentation screenshots or video tutorials, hidden reroute nodes remove visual clutter and keep the focus on the logic rather than the wire infrastructure.

**Long-distance wiring**
Using multiple reroute nodes as invisible waypoints to route a wire cleanly across a large graph without visible knots or junction boxes.

---

## Tips

> **Tip:** If you're having trouble locating a reroute node, disable Hide Reroute Nodes temporarily. All reroute nodes will become visible immediately, allowing you to find, select, and reposition them.

> **Tip:** Reroute nodes added while Hide Reroute Nodes is enabled will be hidden as soon as they're placed. Reroute nodes added while the setting is disabled will become hidden when you enable the setting.

---

*Next: [Wire Animation](Settings-Wire-Animation)*
