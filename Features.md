# Features

Full reference for every setting in **Edit → Project Settings → Plugins → Gridline Blueprints**.

---

## General

Top-level toggles that govern whether the plugin is active at all.

| Setting | Default | Description |
|---------|---------|-------------|
| **Enable Plugin** | `true` | Master switch. Disabling this reverts all graphs to Unreal's default curved spline rendering without uninstalling the plugin. |
| **Enable for Blueprint Graphs** | `true` | Apply orthogonal routing in Blueprint event graphs, function graphs, and macro graphs. |
| **Enable for Animation Graphs** | `true` | Apply orthogonal routing in Animation Blueprint graphs (AnimGraph, state machines, etc.). |

---

## Routing

These settings control the fundamental shape of every wire — where the bend appears, how long the pin stubs are, and how short wires behave.

| Setting | Default | Description |
|---------|---------|-------------|
| **Wire Routing Bias** | `Destination` | Determines which pin the vertical segment is anchored to. `Source` bends near the output pin; `Destination` bends near the input pin. |
| **Pin Length** | `28 px` | Length of the horizontal stub that exits a pin before the wire turns vertically. Range: 14–64 px. Smaller values create tighter bends; larger values give more breathing room. |
| **U-Turn Clearance Style** | `Clear Closest` | Controls how U-turn wires calculate vertical clearance when the destination node partially overlaps the source. `Clear Closest` automatically routes around the nearest bound. `Clear Destination` and `Clear Source` force routing around a specific node. |
| **Short Wire Threshold** | `40 px` | Wires whose straight-line length is below this value use Short Wire Style instead of full orthogonal routing. Set to `0` to disable. Range: 0–500 px. |
| **Short Wire Style** | `Spline` | Rendering method for short wires. `Spline` draws a smooth curve between pin stubs. `Straight` draws a direct diagonal line. `Ortho` uses full right-angle segments even at short distances. |
| **Short Wire Pin Length** | `14 px` | Horizontal stub length specifically for short wires. Range: 0–64 px. |

### U-Turn Routing

A U-turn wire is produced when the destination node is positioned to the left of the source node, requiring the wire to double back on itself. The plugin automatically detects this condition and routes the wire cleanly above or below both nodes, using `U-Turn Clearance Style` to determine which boundary to route around.

The three `U-Turn Clearance Style` options:

| Option | Behaviour |
|--------|-----------|
| `Clear Closest` | Routes around whichever bound is nearest to the bridge: top of source when destination is fully above, top of destination when it overlaps the source top, bottom of destination when it overlaps the source bottom, bottom of source when destination is fully below. |
| `Clear Destination` | Routes around the destination node bounds when it partially overlaps the source. |
| `Clear Source` | Routes around the source node bounds when the destination partially overlaps it. |

---

## Appearance

Visual style of the wires — thickness, corner shape, and handling of tight vertical segments.

| Setting | Default | Description |
|---------|---------|-------------|
| **Wire Thickness** | `1.0` | Multiplier applied to all wire thicknesses. `1.0` is the Unreal default. Range: 0.5–5.0. |
| **Corner Size** | `8 px` | Radius of corners where wires change direction. `0` produces sharp right-angle bends. Range: 0–32 px. Cannot exceed Pin Length. |
| **Corner Style** | `Eased` | Shape of the corner curve when Corner Size > 0. `Eased` uses a Bézier arc. `Fillet` uses a precise quarter-circle. `Chamfer` cuts the corner with a straight diagonal line. |
| **Tight Turn Threshold** | `2.0×` | Vertical segments shorter than `Corner Size × this value` are treated as tight turns and rendered using Tight Turn Style. Range: 2–16×. |
| **Tight Turn Style** | `Spline` | How tight turns are rendered. `Spline` replaces the short vertical segment and its two corners with a single smooth cubic spline. `Straight` replaces them with a direct diagonal line. |
| **Hide Reroute Nodes** | `false` | When enabled, fully-connected Reroute (Knot) nodes are visually hidden along the wire. They reappear when the wire is hovered. |

### Corner Style Reference

| Style | Geometry | Character |
|-------|----------|-----------|
| `Eased` | Cubic Bézier arc | Smooth, weighted feel — most polished |
| `Fillet` | Quarter-circle arc | Geometrically precise |
| `Chamfer` | Straight diagonal cut | Industrial, sharp |

---

![Corner-Style](https://github.com/user-attachments/assets/ecbbb113-803c-409d-822f-69e7f210eada)

---

## Wire Spacing

<img align="right" src="https://github.com/user-attachments/assets/e595a0d0-3907-4b09-ab35-f4c830a893eb" alt="Wire-Spacing" width="340"/>

When multiple wires share the same axis and overlap spatially, Wire Spacing offsets them perpendicular to their direction so each wire remains individually visible.

| Setting | Default | Description |
|---------|---------|-------------|
| **Enable Wire Spacing** | `true` | Globally enable or disable the automatic parallel-wire offset pass. |
| **Wire Spacing** | `16 px` | Pixel distance between adjacent parallel wire segments after spacing is applied. Range: 8–64 px. |

### How Spacing Works

Spacing is applied in **two passes** — once after initial routing and once after node avoidance — so freshly rerouted wires are also spaced correctly. Wires are grouped using a union-find algorithm on overlapping segments. Within each group, sort order is determined by source position to keep the visual arrangement consistent.

Wires sharing the same destination pin are excluded from spacing relative to each other — they are intentionally converging and should not be offset apart.

<br clear="right"/>

---

## Node Avoidance

Node Avoidance detects when a wire's routable segments pass through an unrelated node's bounding rectangle and reroutes the wire around it.

| Setting | Default | Description |
|---------|---------|-------------|
| **Enable Node Avoidance** | `true` | Enable or disable the node avoidance pass entirely. |
| **Node Avoidance Style** | `Complex` | `Simple` shifts the vertical segment sideways to clear the obstacle. `Complex` inserts additional horizontal and vertical detour segments to route entirely around the node bounds. |
| **Node Avoidance Padding** | `16 px` | Minimum clearance in pixels between rerouted wire paths and node edges. Range: 0–64 px. |

### Notes

- **Comment nodes** are explicitly excluded from avoidance checks — wires may cross comment box borders freely.
- The avoidance phase runs up to **five passes per wire** to handle multiple stacked obstacles.
- The source and destination nodes of a wire are always excluded from that wire's own avoidance check.
- When many obstacles are stacked and generating very long detour paths, consider switching from `Complex` to `Simple` style, or reducing `Node Avoidance Padding`.

---

![Node-Avoidance](https://github.com/user-attachments/assets/abc7fdff-9b0d-428e-bb01-8e0f23088a34)

---

## Junctions

Where a horizontal wire crosses a vertical wire from a different connection, a junction indicator is drawn to make the crossing visually unambiguous.

| Setting | Default | Description |
|---------|---------|-------------|
| **Enable Junctions** | `true` | Draw visual crossing indicators at wire intersections. |
| **Junction Style** | `Jump` | Visual style of the crossing indicator (see table below). |
| **Junction Size** | `12 px` | Diameter of junction indicators in pixels. Range: 8–32 px. |

### Junction Style Reference

| Style | Description |
|-------|-------------|
| `Break` | A gap is cut in the crossing wire where it intersects, leaving the horizontal wire visually unbroken. |
| `Jump` | The crossing wire draws a small arc over the horizontal wire — similar to an electrical schematic bridge. |
| `Ring` | An open circle outline is drawn centered at the crossing point. |
| `Disc` | A filled circle is drawn centered at the crossing point. |

---

![Junction-Style](https://github.com/user-attachments/assets/ea6a50b3-620d-4353-8518-1acd02c7f87d)

---

## Flow Animation

Animated indicators travel along wires to show the direction of data flow. Flow animation is **disabled by default**.

| Setting | Default | Description |
|---------|---------|-------------|
| **Enable Flow Animation** | `false` | Master toggle for flow animation. |
| **Animation Style** | `Dot` | `Dot` draws repeating circular indicators that travel along the wire. `Pulse` draws traveling brightness waves using custom vertex geometry for a glow effect. |
| **Animated Wire Types** | `Execution Only` | Controls which wire categories are animated (see table below). |
| **Animation Spacing** | `64 px` | Distance between successive animated elements. For Pulse style, the pulse length is 60% of this value. Range: 16–256 px. |
| **Animation Speed** | `192 px/s` | Travel speed of animated elements in pixels per second at 1:1 zoom. Range: 32–512 px/s. |
| **Animation Size** | `0.2×` | Size of each animated element relative to the wire thickness. Range: 0.1–1.0. |
| **Pulse Brightness** | `1.5×` | Brightness multiplier for the Pulse style glow. Values above `1.0` create an overdriven glow effect. Only shown when Animation Style is `Pulse`. Range: 0.5–3.0. |

---

![Flow-Animation](https://github.com/user-attachments/assets/d31ef670-2b98-46b9-b07c-3ff21941fa6b)

---

### Animated Wire Types Reference

| Option | Behaviour |
|--------|-----------|
| `Execution Wires Only` | Only white execution (exec) wires animate. |
| `Data Wires Only` | Only typed data wires animate. |
| `All Wires` | Every wire in the graph animates. |
| `Selected Node Wires Only` | Only wires connected to currently selected nodes animate. |

### Performance Considerations

- The **Dot** style adds one `FSlateDrawElement::MakeBox` call per visible dot per wire — negligible overhead.
- The **Pulse** style generates custom vertex geometry (a quad strip) per pulse segment per frame. In graphs with many animated wires, consider limiting animation to `Selected Node Wires Only` or `Execution Wires Only`.