# ⬡ Gridline Blueprints

> **Orthogonal wire routing for Blueprint and Animation graph editors. Cleaner graphs. Fewer crossings. Zero runtime cost.**

Gridline Blueprints is a purely editor-side Unreal Engine plugin that replaces the default curved splines in Blueprint and Animation graphs with precise orthogonal (right-angle) wires, and adds a full suite of visual quality-of-life features on top.

---

## Feature Overview

| Feature | Description |
|---------|-------------|
| **Orthogonal Routing** | All wires route with horizontal and vertical segments, matching the visual discipline of professional schematic and logic editors. |
| **Wire Spacing** | Overlapping parallel wires are automatically offset so every wire remains individually visible and selectable. |
| **Node Avoidance** | Wires detect and route around unrelated nodes using either a simple segment shift or a full complex detour. |
| **U-Turn Routing** | When a destination node sits to the left of its source, the plugin automatically generates a clean U-turn path above or below both nodes. |
| **Corner Styles** | Choose between Eased (Bézier), Fillet (quarter-circle), or Chamfer (diagonal cut) corner rendering. |
| **Junctions** | Visual indicators (Break, Jump, Ring, or Disc) appear wherever wires from different connections cross. |
| **Flow Animation** | Optional Dot or Pulse animations travel along wires to visualise data flow direction. |
| **Hidden Reroute Nodes** | Fully-connected Reroute nodes can be hidden along the wire and revealed on hover. |
| **Named Reroutes** | Declaration and Usage node pairs let you label a wire value once and reference it anywhere in the same Blueprint. |
| **Zero Runtime Impact** | The module type is `UncookedOnly`. It is stripped entirely from packaged builds. |

---

## Quick Links

- 📦 [Installation](Installation) — Install and enable the plugin
- 🚀 [Quick Start](Quick-Start) — Get up and running in two minutes
- 🎛️ [Features](Features) — Full settings reference
- 🏷️ [Named Reroutes](Named-Reroutes) — Declaration and Usage node documentation
- 🔧 [Architecture](Architecture) — Technical deep-dive
- ✅ [Compatibility](Compatibility) — Supported graph types, engine versions, and platforms
- ❓ [FAQ](FAQ) — Common questions and answers

---

## At a Glance

- **Plugin Type:** Editor Only (`UncookedOnly`)
- **Supported Engines:** UE 5.6, UE 5.7
- **Supported Platforms (Editor):** Win64, macOS, Linux
- **Settings Location:** Edit → Project Settings → Plugins → Gridline Blueprints
- **Created by:** HelixTheHare

---

## Acknowledgements
A huge thank you to gnat and RabbitBig for their invaluable help beta testing Gridline Blueprints. Your feedback and patience in tracking down bugs and suggesting new features made this plugin what it is.