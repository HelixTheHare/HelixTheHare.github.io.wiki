# Gridline Blueprints

> **Orthogonal wire routing for Unreal Engine's Blueprint editor.**
> Cleaner graphs, smarter connections — built for the way engineers think.

---

| | |
|---|---|
| **Type** | Editor-Only Plugin |
| **Graph Support** | Blueprint · AnimGraph |
| **Copyright** | © 2025 HelixTheHare |

---

## Overview

Gridline Blueprints replaces Unreal Engine's default spline wire renderer in Blueprint and AnimGraph editors with a fully orthogonal routing system. Wires travel in horizontal and vertical segments only — like a professional schematic — making complex graphs dramatically easier to read and navigate.

---

## Features

### ◈ Orthogonal Routing
All wires snap to right-angle paths. Vertical and horizontal segments are routed intelligently based on pin positions. No more diagonal spaghetti crossing the graph.

### ⟺ Wire Spacing
Parallel wires running on the same axis are automatically spread apart to eliminate visual overlap and make individual wires easy to trace.

### ⬚ Node Avoidance
Wires automatically detect and route around nodes that sit in their path. Both **Simple** (horizontal segment shift) and **Complex** (full multi-segment reroute) avoidance styles are available.

### ✕ Junction Markers
Where two wires cross without connecting, a clear visual indicator is drawn. Choose from **Break** (gap), **Jump** (arc), **Ring** (outline circle), or **Disc** (filled circle).

### ⤷ Hidden Reroute Nodes
Reroute nodes can be made visually invisible, integrating seamlessly into the wire path. They reappear on hover for selection and manipulation.

### ◉ Flow Animation
Animated **Dot** or **Pulse** indicators travel along wires to visualize data flow direction. Configurable for execution wires, data wires, all wires, or selected-node wires only.

---

## Quick Navigation

| I want to… | Go to… |
|---|---|
| Install the plugin | [Installation](Installation) |
| Open settings for the first time | [Quick Start](Quick-Start) |
| Change how wires bend | [Routing Settings](Settings-Routing) |
| Make wires look different | [Appearance Settings](Settings-Appearance) |
| Stop wires overlapping | [Wire Spacing](Settings-Wire-Spacing) |
| Route wires around nodes | [Node Avoidance](Settings-Node-Avoidance) |
| Change crossing wire style | [Junctions](Settings-Junctions) |
| Hide reroute nodes | [Reroute Nodes](Settings-Reroute-Nodes) |
| Use named, cross-graph wire taps | [Named Reroutes](Named-Reroutes) |
| Add animated flow indicators | [Wire Animation](Settings-Wire-Animation) |
| Understand how it works internally | [Architecture](Architecture) |
| Troubleshoot a problem | [FAQ](FAQ) |

---

## Acknowledgements
A huge thank you to gnat and RabbitBig for their invaluable help beta testing Gridline Blueprints. Your feedback and patience in tracking down bugs and suggesting new features made this plugin what it is.

---

*Gridline Blueprints is an Editor-only module and has zero impact on packaged builds or runtime performance.*