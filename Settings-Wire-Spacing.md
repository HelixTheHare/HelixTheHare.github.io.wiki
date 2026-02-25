# Settings — Wire Spacing

When multiple wires run parallel on the same axis, Wire Spacing automatically spreads them apart to prevent visual overlap.

> **Location:** Edit → Project Settings → Plugins → Gridline Blueprints → **Wire Spacing**

---

## Enable Wire Spacing

| | |
|---|---|
| **Type** | `bool` |
| **Default** | `true` |

Master toggle for automatic parallel wire separation. When disabled, wires that share the same path will overlap and stack on top of each other with no separation applied.

It is strongly recommended to keep this enabled for any graph with multiple connections between node chains.

---

## Spacing Distance

| | |
|---|---|
| **Type** | `int32` |
| **Default** | `16` |
| **Range** | 8 – 64 |
| **Condition** | Requires *Enable Wire Spacing* to be on |

The pixel distance maintained between adjacent parallel wire segments. Each additional wire in a parallel group is offset by this amount from its neighbor.

| Value | Effect |
|---|---|
| `8` | Tight spacing — wires stay close together |
| `16` | Default spacing — balanced clarity *(Default)* |
| `32` | Generous spacing — easy to trace individual wires |
| `64` | Maximum — wires spread very far apart |

---

## How Wire Spacing Works

The spacing system groups wire segments that:
1. Run along the same axis (both horizontal, or both vertical)
2. Overlap in the perpendicular axis (i.e., they would visually collide)
3. Are close enough to be considered "parallel" within the current layout

Each group is then assigned uniform offsets perpendicular to the wire direction, centered around the original shared position. The result is a "bundle" of evenly-spaced parallel wires instead of a stack.

```
Before spacing:        After spacing (16px):

───────────────        ────────────────────  ↑ 16px
───────────────   →    ────────────────────  ← center
───────────────        ────────────────────  ↓ 16px
```

---

## Tips

- **Wire spacing interacts with U-turn resolution.** Wires that need U-turns (backwards connections) have their spacing applied in a separate pass after U-turn heights are calculated.
- **If spacing produces unexpected results** near complex node clusters, try increasing [Node Avoidance Padding](Settings-Node-Avoidance#avoidance-padding) to give the routing system more room before spacing runs.
- Spacing is calculated **per draw call** and does not permanently modify wire data — changing the spacing value takes effect immediately on the next redraw.

---

## Visual Representation

![Wire-Spacing Full](https://github.com/user-attachments/assets/f2af0d08-81ca-47a0-a3c2-aacb1ffd53e1)

---

*Next: [Node Avoidance](Settings-Node-Avoidance)*
