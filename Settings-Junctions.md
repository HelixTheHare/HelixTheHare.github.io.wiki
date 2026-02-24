# Settings — Junctions

Junctions are visual markers drawn at points where two wires cross each other without forming a connection. They make it immediately clear that a crossing is *not* an electrical connection — an essential readability feature in dense graphs.

> **Location:** Edit → Project Settings → Plugins → Gridline Blueprints → **Junctions**

---

## Enable Junctions

| | |
|---|---|
| **Type** | `bool` |
| **Default** | `true` |

Master toggle for junction rendering. When disabled, wires that cross over each other are drawn with no visual differentiation at the crossing point — the reader must infer from context whether two wires connect or merely cross.

---

## Junction Style

| | |
|---|---|
| **Type** | `EJunctionStyle` (enum) |
| **Default** | `Jump` |
| **Condition** | Requires *Enable Junctions* to be on |

The visual treatment applied at wire crossing points.

| Value | Description | Best For |
|---|---|---|
| `Break` | Leaves a **gap** in the wire that passes *under* the crossing. The upper wire is uninterrupted. | Classic PCB / schematic style. Very legible at small sizes. |
| `Jump` | Draws a small **arc** over the crossing wire, as if the wire literally hops over it. *(Default)* | Intuitive, mimics hand-drawn schematics. |
| `Ring` | Draws a small **circle outline** centered on the crossing point. | Clean and minimal. Works well with thicker wires. |
| `Disc` | Draws a small **filled circle** at the crossing. | Most visible at very small junction sizes or low zoom. |

---

## Junction Size

| | |
|---|---|
| **Type** | `int32` |
| **Default** | `12` |
| **Range** | 8 – 32 |
| **Condition** | Requires *Enable Junctions* to be on |

Size in pixels of the junction visual indicator. Larger values are easier to see at low zoom levels but may visually dominate the wire in zoomed-in views.

| Value | Notes |
|---|---|
| `8` | Subtle — may be hard to see when zoomed out |
| `12` | Default — balanced visibility *(Default)* |
| `20` | Prominent — clearly visible at most zoom levels |
| `32` | Maximum — very large, high contrast |

---

## Which Wire Gets the Marker?

For `Break` and `Jump` styles, the "passing under" wire receives the treatment (gap or arc is drawn *on* the wire that passes beneath). The determination of which wire is "under" is based on draw order — wires drawn earlier in the frame are treated as the lower layer.

`Ring` and `Disc` styles draw centered on the crossing point and are not directional — they appear the same regardless of which wire is above or below.

---

## Visual Reference

```
Break           Jump            Ring            Disc

──  ──          ──╭──           ──○──           ──●──
  |               |               |               |
  |               |               |               |
```

---

*Next: [Reroute Nodes](Settings-Reroute-Nodes)*
