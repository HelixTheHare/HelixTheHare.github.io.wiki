# Architecture

An overview of how Gridline Blueprints is structured internally, intended for developers who want to understand, extend, or debug the plugin.

---

## Module Structure

Gridline Blueprints is a single Unreal Engine editor module.

```
GridlineBlueprints/
  GridlineBlueprints.uplugin
  Source/
    GridlineBlueprints/
      Public/
        GridlineBlueprints.h                          ← Module interface
        GridlineBlueprintsSettings.h                  ← UDeveloperSettings config class
        GridlineBlueprintsConnectionDrawingPolicy.h   ← Policy, factory, data types
      Private/
        GridlineBlueprints.cpp                        ← Module startup / factory registration
        GridlineBlueprintsConnectionDrawingPolicy.cpp ← All routing and drawing logic
  GridlineBlueprints.Build.cs
```

**Dependencies:** `Core`, `CoreUObject`, `Engine`, `Slate`, `SlateCore`, `UnrealEd`, `GraphEditor`, `BlueprintGraph`, `DeveloperSettings`, `AnimGraph`

---

## Entry Point — Factory Registration

On `StartupModule()`, the module creates and registers a `FGridlineBlueprintsConnectionDrawingPolicyFactory` with `FEdGraphUtilities`:

```cpp
ConnectionFactory = MakeShareable(new FGridlineBlueprintsConnectionDrawingPolicyFactory);
FEdGraphUtilities::RegisterVisualPinConnectionFactory(ConnectionFactory);
```

This factory intercepts all Blueprint and AnimGraph schema pin connection draw calls. When Unreal's graph panel asks for a drawing policy, the factory returns a `FGridlineBlueprintsConnectionDrawingPolicy` instance (which inherits from `FKismetConnectionDrawingPolicy`).

On `ShutdownModule()`, the factory is unregistered and released.

---

## Wire Data Model

All routing operates on arrays of two core structs:

### `FWireData`
Represents a single connection between two pins for one draw call. Contains:
- Start and end positions in panel space
- The `FConnectionParams` from Unreal (color, thickness, hover state, etc.)
- A `TArray<FWireSegment>` — the computed path
- Flags: `bIsUTurn`, `bWasNodeAvoided`, `bIsExecWire`, etc.

### `FWireSegment`
Represents one geometric segment within a wire's path. Typed by `EWireSegmentType`:

| Type | Used For |
|---|---|
| `Line` | Straight horizontal or vertical segment |
| `Corner` | A direction-change arc (Smooth, Circular, or Chamfer) |
| `Junction` | A crossing marker (Break, Jump, Ring, or Disc) |
| `Spline` | Spline fallback for short wires |

Each segment carries its own start/end positions, tangents (for curves), thickness, and color.

---

## Routing Pipeline

Each draw call runs collected wire data through a sequence of `IWireRoutingPhase` objects. Each phase implements:

```cpp
virtual void Execute(TArray<FWireData>& AllWires, const FPhaseContext& Context) = 0;
```

The `FPhaseContext` provides read access to settings, zoom factor, and the pre-built node bounds map.

### Phase Order

| # | Phase | Responsibility |
|---|---|---|
| 1 | **U-Turn Resolution** | Detect backwards connections (output right of input) and build U-shaped paths with calculated vertical offsets |
| 2 | **Wire Spacing** | Group parallel segments and apply perpendicular offsets to separate them |
| 3 | **U-Turn Bridge Correction** | Correct U-turn heights that were invalidated by spacing shifts |
| 4 | **Post-Spacing U-Turn** | Rebuild final U-turn geometry after all spacing corrections |
| 5 | **Node Avoidance** | Check wire paths against the node bounds map; reroute intersecting segments using Simple or Complex style |
| 6 | **Corner Processing** | Convert sharp direction-change points into the configured corner style using Bézier control points |
| 7 | **Junction Processing** | Detect segment intersections between different wires; insert `Junction` segments at crossing points |

---

## Draw Phases

After routing, `DrawSegments()` iterates each wire's segment array and dispatches to the appropriate draw method:

| Method | Handles |
|---|---|
| `DrawLine()` | `EWireSegmentType::Line` — straight Slate line |
| `DrawCorner()` | `EWireSegmentType::Corner` — Bézier spline arc |
| `DrawJunction()` | `EWireSegmentType::Junction` — crossing marker geometry |
| `DrawSpline()` | `EWireSegmentType::Spline` — standard Unreal spline for short wires |

Post-draw passes render the midpoint direction arrow and, if enabled, the flow animation (dot or pulse) via `DrawFlowAnimation()`.

---

## Settings Access

Settings are accessed via `GetDefault<UGridlineBlueprintsSettings>()` and cached in the drawing policy instance as a raw `const` pointer for the duration of each draw call. Because `UDeveloperSettings` values change immediately on edit, no invalidation or restart is needed.

---

## `FPathTraversal` Utility

A set of static helpers for sampling positions and directions along a completed wire's segment array. Used by the midpoint arrow and flow animation systems to place elements accurately at arbitrary distances along a routed (non-straight) path.

| Method | Purpose |
|---|---|
| `GetWireLength()` | Total arc length of all segments |
| `GetSegmentLength()` | Length of a single segment |
| `GetPositionAndSegmentAtDistance()` | Position + direction at a given distance from either end |
| `SampleSegment()` | Interpolate position and direction within a single segment at a given alpha |

---

*Next: [Compatibility](Compatibility)*
