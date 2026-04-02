<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wire Routing</h1>
<p>The <strong>Wire Routing</strong> module replaces Unreal's default spline connections with a fully orthogonal (right-angle) routing system. Wires are processed through an ordered pipeline of independent phases, each of which can be configured or disabled independently.</p>
<hr>
<h2>Routing Pipeline</h2>
<p>Every frame, each wire passes sequentially through the following phases. Phases operate on the wire's segment array in-place, allowing later phases to build on earlier corrections.</p>

Phase | Description
-- | --
Basic Path | Generate a 3-segment H-V-H orthogonal path from source to destination pins
U-Turn Resolution | Detect backward wires and convert to 5-segment U-turn paths
Wire Spacing | Offset parallel overlapping segments and convert eligible wires to U-turns
Node Avoidance | Reroute segments around unrelated nodes using Simple or Complex strategy
Corner Processing | Apply Fillet / Eased / Chamfer corners and handle tight-turn segments
Junction Phase | Detect T-intersections and insert visual Break / Jump / Ring / Disc markers


<hr>
<p><em>Back to <a href="https://claude.ai/chat/Home">Home</a></em></p></body></html><!--EndFragment-->
</body>
</html># Wire Routing

The **Wire Routing** module replaces Unreal's default spline connections with a fully orthogonal (right-angle) routing system. Wires are processed through an ordered pipeline of independent phases, each of which can be configured or disabled independently.

---

## Routing Pipeline

Every frame, each wire passes sequentially through the following phases. Phases operate on the wire's segment array in-place, allowing later phases to build on earlier corrections.

| Phase | Description |
|-------|-------------|
| **Basic Path** | Generate a 3-segment H-V-H orthogonal path from source to destination pins |
| **U-Turn Resolution** | Detect backward wires and convert to 5-segment U-turn paths |
| **Wire Spacing** | Offset parallel overlapping segments and convert eligible wires to U-turns |
| **Node Avoidance** | Reroute segments around unrelated nodes using Simple or Complex strategy |
| **Corner Processing** | Apply Fillet / Eased / Chamfer corners and handle tight-turn segments |
| **Junction Phase** | Detect T-intersections and insert visual Break / Jump / Ring / Disc markers |

> The factory class `FGridlineBlueprintConnectionDrawingPolicyFactory` injects into Unreal's `FEdGraphUtilities` pin connection registry, replacing the default blueprint connection drawing policy without modifying engine source.

---

## General Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Enable Plugin** | `bool` | `true` | Global on/off switch. Disabling this reverts all Blueprint graphs to Unreal's default spline rendering instantly. |
| **Enable for Blueprint Graphs** | `bool` | `true` | Apply orthogonal routing in Blueprint event graphs and function editors. |
| **Enable for Animation Graphs** | `bool` | `true` | Apply orthogonal routing in Animation Blueprint state machines and blend graphs. |

---

## Routing Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Wire Routing Bias** | `enum` (`Source`, `Destination`) | `Destination` | Determines which pin the vertical turn segment is anchored to. *Source* places the bend near the output pin; *Destination* places it near the input. |
| **Pin Length** | `int32` [12–64] | `28` | The horizontal stub length (in pixels) that exits the biased pin before the wire makes its first 90° turn. Automatically clamped to be ≥ Corner Size. |
| **Wire Thickness** | `float` [0.5–5.0] | `1.0` | Thickness multiplier for all wires. 1.0 matches Unreal's default weight. Also scales junction and animation element sizes. |
| **Hide Reroute Nodes** | `bool` | `false` | When enabled, reroute nodes become invisible along the wire. They reappear on hover so they remain interactive. |

---

## U-Turn Settings

A U-turn occurs when a wire's destination pin is to the *left* of its source pin (backward connection). The router generates a 5-segment path that exits the source, makes a detour above or below both nodes, and re-enters from the correct side.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Clearance Style** | `enum` (`Clear Closest`, `Clear Destination`, `Clear Source`) | `Clear Closest` | Controls how the U-turn bridge calculates vertical clearance when nodes partially overlap. *Clear Closest* automatically routes around whichever bound is nearest. |
| **Enable Grid Snapping** | `bool` | `true` | Snaps U-turn horizontal bridge lengths to the nearest blueprint grid unit (default 64px), ensuring wire corners land on grid positions. |

---

## Short Wire Settings

Very short wires — where source and destination pins are close together — benefit from a different routing strategy. Fully orthogonal paths can look awkward or produce very tight corners in this case.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Short Wire Threshold** | `int32` [0–500] | `120` | The pin-to-pin distance below which a wire uses Short Wire Style instead of full orthogonal routing. Set to 0 to disable. |
| **Short Wire Style** | `enum` (`Spline`, `Straight`, `Ortho`) | `Ortho` | *Spline*: smooth cubic Bézier. *Straight*: direct diagonal line. *Ortho*: standard orthogonal path using the shorter `ShortWirePinLength` stub. |
| **Short Wire Pin Length** | `int32` [0–64] | `12` | The horizontal stub length used specifically for short wires. Smaller than the standard Pin Length to avoid over-extending on compact connections. |

---

## Corner Settings

Corners replace the sharp right-angle bends of raw orthogonal routing with smoothed curves or cuts, applied during the *Corner Processing Phase*.

![Corner-Style](https://github.com/user-attachments/assets/8f3467cf-926b-44e5-a6c1-7b7b052fc598)

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Corner Size** | `int32` [0–32] | `8` | The radius (in pixels) of corner smoothing. 0 produces perfectly sharp right angles. Automatically clamped to be ≤ Pin Length. |
| **Corner Style** | `enum` (`Eased`, `Fillet`, `Chamfer`) | `Fillet` | *Eased*: cubic Bézier arc approximating a circular arc. *Fillet*: true quarter-circle arc. *Chamfer*: a straight diagonal cut — angular, engineering-style. |
| **Enable Tight Turn Handling** | `bool` | `false` | Activates special rendering for vertical segments too short to fit standard corners at both ends. |
| **Tight Turn Threshold** | `float` [2–16] | `2.0` | Vertical segments shorter than `Corner Size × Threshold` are treated as tight turns. |
| **Tight Turn Style** | `enum` (`Spline`, `Straight`) | `Spline` | *Spline*: smooth cubic Bézier for the tight segment. *Straight*: direct diagonal line. |
| **Tight Turn Offset** | `float` [0–2] | `2.0` | How far (in corner-radius units) the segment after a tight turn is pushed back to make room for the spline or diagonal. |

---

## Wire Spacing Settings

<img align="right" width="380" src="https://github.com/user-attachments/assets/5051f00e-2687-4510-afd3-17d5b249e64e" alt="Wire-Spacing-Full"/>

When multiple wires travel in parallel along the same axis, they naturally overlap and become indistinguishable. Wire Spacing detects these overlapping segments and offsets them so each wire is individually visible. This phase also converts eligible standard paths to U-turn paths when spacing pushes them out of range.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Enable Wire Spacing** | `bool` | `true` | Enables the wire spacing phase. Disabling this allows wires to fully overlap on parallel runs. |
| **Wire Spacing** | `int32` [8–64] | `16` | The pixel distance between adjacent parallel wire segments. 16px is a good balance at 1:1 zoom. |
| **Space Shared Source Wires** | `bool` | `false` | When enabled, wires that share the same output pin are spaced apart. |
| **Space Shared Destination Wires** | `bool` | `false` | When enabled, wires that share the same input pin are spaced apart. |

<br clear="right"/>

---

## Node Avoidance Settings

Node Avoidance detects when a wire segment passes through an unrelated node's bounds and reroutes it around the obstacle. Source and destination nodes are always allowed to be crossed. Comment nodes are also excluded.

![Node-Avoidance](https://github.com/user-attachments/assets/4144eada-b4a6-4559-a69a-ebba9f86a739)

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Enable Node Avoidance** | `bool` | `true` | Enables automatic rerouting around unrelated nodes. |
| **Node Avoidance Style** | `enum` (`Simple`, `Complex`) | `Complex` | *Simple*: shifts the vertical segment sideways — fast but only handles single-obstacle scenarios. *Complex*: iteratively inserts detour segments around each obstacle, handling multiple stacked or offset nodes. |
| **Node Avoidance Padding** | `int32` [0–64] | `16` | Minimum pixel clearance maintained between the rerouted wire and the edges of any obstacle node. |

---

## Junction Settings

When a horizontal wire crosses a vertical wire from a different connection, the Junction phase draws a visual indicator at the intersection. Junctions are never drawn for wires that share a pin. The phase uses spatial bucketing (64px buckets) for efficient O(n) intersection detection.

![Junction-Style](https://github.com/user-attachments/assets/16010416-2ee4-462f-93e0-9c8e5246044c)

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Enable Junctions** | `bool` | `true` | Enables junction indicators at wire crossing points. Without this, crossing wires are visually ambiguous. |
| **Junction Style** | `enum` (`Break`, `Jump`, `Ring`, `Disc`) | `Jump` | *Break*: a gap in the horizontal wire — classic PCB style. *Jump*: a small arc over the crossing — schematic style. *Ring*: a circle outline at the intersection. *Disc*: a filled circle — highest visibility. |
| **Junction Size** | `int32` [8–32] | `12` | Diameter in pixels of the junction indicator. 12px is clearly visible at 1:1 zoom without being overwhelming. |

---

## Flow Animation Settings

Flow animation renders moving indicators along wires to show data flow direction — useful when presenting graphs or debugging complex wiring.

![Flow-Animation](https://github.com/user-attachments/assets/6e184439-b873-410f-9471-ae446eb7c3c7)

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Enable Flow Animation** | `bool` | `false` | Enables animated flow indicators along wires. Disabled by default for performance. |
| **Animation Style** | `enum` (`Dot`, `Pulse`) | `Dot` | *Dot*: discrete circular dots travel along the wire. *Pulse*: a traveling brightness wave that brightens the wire along its length. |
| **Animated Wire Types** | `enum` (`Exec Only`, `Data Only`, `All Wires`, `Selected Only`) | `Execution Only` | Limits animation to execution (white) wires, data (colored) wires, all wires, or only wires connected to currently selected nodes. |
| **Animation Spacing** | `int32` [16–256] | `64` | Distance between consecutive animated elements. For Pulse style, the pulse length is 60% of this value. |
| **Animation Speed** | `int32` [32–512] | `64` | Travel speed in pixels per second. 64px/s feels comfortable for most graph sizes. |
| **Animation Size** | `float` [0.1–1.0] | `0.2` | Size of each dot element relative to wire thickness. 0.2 produces a subtle indicator; 1.0 fills the full wire width. |
| **Pulse Brightness** | `float` [0.5–3.0] | `1.5` | Brightness multiplier for the Pulse style peak. Only active when Animation Style is set to Pulse. |

---

*Back to [[Home](https://claude.ai/chat/Home)](Home)*