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
        GridlineBlueprints.h                          ← Module interface + factory declarations
        GridlineBlueprintsSettings.h                  ← UDeveloperSettings config class
        GridlineBlueprintsConnectionDrawingPolicy.h   ← Wire policy, factory, routing data types
        UK2Node_NamedRerouteDeclaration.h             ← Declaration node class
        UK2Node_NamedRerouteUsage.h                   ← Usage node class
      Private/
        GridlineBlueprints.cpp                        ← Module startup / registration
        GridlineBlueprintsConnectionDrawingPolicy.cpp ← All routing and drawing logic
        GridlineBlueprintsNamedReroutes.cpp           ← Slate widgets, node factory, context menus
        UK2Node_NamedRerouteDeclaration.cpp           ← Declaration node implementation
        UK2Node_NamedRerouteUsage.cpp                 ← Usage node implementation
  GridlineBlueprints.Build.cs
```

**Dependencies:**

| Group | Modules |
|---|---|
| Engine fundamentals | `Core`, `CoreUObject`, `Engine` |
| Slate / UI | `Slate`, `SlateCore`, `InputCore` |
| Editor infrastructure | `UnrealEd`, `EditorFramework` |
| Graph / Blueprint | `GraphEditor`, `BlueprintGraph`, `KismetCompiler`, `Kismet` |
| Miscellaneous | `AnimGraph`, `DeveloperSettings`, `ToolMenus` |

---

## Module Startup

`StartupModule()` registers three independent systems in sequence. `ShutdownModule()` tears them down in reverse order.

```cpp
// 1. Orthogonal wire routing
ConnectionFactory = MakeShareable(new FGridlineBlueprintsConnectionDrawingPolicyFactory);
FEdGraphUtilities::RegisterVisualPinConnectionFactory(ConnectionFactory);

// 2. Named Reroute node Slate widgets
NodeFactory = CreateNamedRerouteNodeFactory();
FEdGraphUtilities::RegisterVisualNodeFactory(NodeFactory);

// 3. Named Reroute context menus (deferred until UToolMenus is ready)
UToolMenus::RegisterStartupCallback(/* RegisterContextMenuExtensions */);
```

### 1. Connection Drawing Policy Factory

`FGridlineBlueprintsConnectionDrawingPolicyFactory` is registered with `FEdGraphUtilities::RegisterVisualPinConnectionFactory`. It intercepts every Blueprint and AnimGraph schema pin connection draw call and returns a `FGridlineBlueprintsConnectionDrawingPolicy` instance (which inherits from `FKismetConnectionDrawingPolicy`). All orthogonal routing, corner drawing, junction markers, flow animation, and hidden reroute node handling live in this policy.

### 2. Node Widget Factory

`FNamedRerouteNodeFactory` (created in `GridlineBlueprintsNamedReroutes.cpp`) is registered with `FEdGraphUtilities::RegisterVisualNodeFactory`. It supplies custom Slate widgets for `UK2Node_NamedRerouteDeclaration` and `UK2Node_NamedRerouteUsage` nodes, providing the colored title bar and suppressed pin label rendering.

### 3. Context Menu Extensions

Context menu entries are registered against three `UToolMenus` paths via a startup callback:

| Menu Path | Node Type | Actions Added |
|---|---|---|
| `K2Node_Knot` | Standard Reroute (Knot) | Convert to Named Reroute |
| `K2Node_NamedRerouteDeclaration` | Declaration | Select Usages · Create Usage · Convert to Reroute |
| `K2Node_NamedRerouteUsage` | Usage | Select Declaration · Convert to Reroute |

The startup callback pattern ensures these menus are registered after `UToolMenus` itself is fully initialized, avoiding ordering issues during editor startup.

---

## Named Reroute Node System

The Named Reroute system is implemented across three files: `UK2Node_NamedRerouteDeclaration.cpp`, `UK2Node_NamedRerouteUsage.cpp`, and `GridlineBlueprintsNamedReroutes.cpp`.

### `UK2Node_NamedRerouteDeclaration`

Inherits from `UK2Node`. Key properties:

| Property | Type | Purpose |
|---|---|---|
| `Name` | `FName` | Display name, editable inline or via Details panel |
| `NodeColor` | `FLinearColor` | Title bar color, propagated to all linked Usages |
| `VariableGuid` | `FGuid` | Stable identity used by Usage nodes to locate this Declaration |

Has two pins: an input wildcard (`InputPin`) that captures the upstream value, and an output wildcard (`OutputPin`) that passes it through. Both resolve to a concrete type when a wire is connected.

`TraceToRealInput()` walks upstream through Knot nodes and chained Declarations using a cycle-detection set, returning the first real (non-reroute) source pin. This is called during `ExpandNode` on every linked Usage.

`PropagatePinType()` resolves the current type from connected pins and pushes it to the output pin and every linked Usage's output pin, notifying downstream nodes of the change.

### `UK2Node_NamedRerouteUsage`

Inherits from `UK2Node`. Key properties:

| Property | Type | Purpose |
|---|---|---|
| `Declaration` | `TObjectPtr<UK2Node_NamedRerouteDeclaration>` | Live pointer to the paired Declaration |
| `DeclarationGuid` | `FGuid` | Fallback identity for re-resolution after undo or load |

Has two pins: a hidden, non-connectable structural input pin (`StructuralInputPin`) that is wired directly to the Declaration's output pin as an editor-only bookkeeping link, and the visible output wildcard (`OutputPin`) that consumers connect to.

`FindDeclaration()` searches all graphs in the owning Blueprint for a Declaration matching `DeclarationGuid`. Called during `PostEditUndo`, `PostReconstructNode`, `PostPasteNode`, and `PostPlacedNewNode` to restore the `Declaration` pointer when it may have gone stale.

`ExpandNode()` breaks the structural link, calls `TraceToRealInput()` on the Declaration, and reconnects all consumers of the Usage's output directly to the real source pin before removing itself from the graph.

`IsActionFilteredOut()` prevents Usage spawners from appearing in a Blueprint's action menu unless a Declaration with the matching GUID exists somewhere in that Blueprint.

### `GridlineBlueprintsNamedReroutes.cpp`

Contains everything that doesn't belong in either node class:

- **`CreateNamedRerouteNodeFactory()`** — constructs the `FGraphPanelNodeFactory` that maps node classes to custom Slate widgets
- **`RegisterNamedRerouteContextMenuExtensions()`** — builds all three `UToolMenus` extensions, with closures that capture the context node and dispatch the correct action
- Slate widget implementations for Declaration and Usage nodes, handling colored title bars and hidden structural pin rendering

---

## Wire Data Model

All routing operates on two core structs built up during each draw call.

### `FWireData`

Represents a single connection between two pins for one draw call. Contains:

- Start and end positions in panel space
- The `FConnectionParams` from Unreal (color, thickness, hover state, etc.)
- A `TArray<FWireSegment>` — the computed path built by the routing pipeline
- Flags: `bIsUTurn`, `bWasNodeAvoided`, `bIsExecWire`, `bIsForcedNodeAvoided`

### `FWireSegment`

Represents one geometric element within a wire's path. Typed by `EWireSegmentType`:

| Type | Used For |
|---|---|
| `Line` | Straight horizontal or vertical segment |
| `Corner` | A direction-change arc (Eased, Fillet, or Chamfer) |
| `Junction` | A crossing marker (Break, Jump, Ring, or Disc) |
| `Spline` | Spline fallback for short wires below the Spline Threshold |

Each segment carries its own start/end positions, tangents (for curves), thickness, and color.

---

## Routing Pipeline

Each draw call runs collected `FWireData` through a sequence of `IWireRoutingPhase` objects. Each phase implements:

```cpp
virtual void Execute(TArray<FWireData>& AllWires, const FPhaseContext& Context) = 0;
```

`FPhaseContext` provides read access to the current settings, zoom factor, and the pre-built node bounds map (populated before the pipeline runs from the arranged widget geometry).

### Phase Order

| # | Phase | Responsibility |
|---|---|---|
| 1 | **U-Turn Resolution** | Detect backwards connections (output right of input) and build U-shaped paths with calculated vertical offsets to avoid collisions |
| 2 | **Wire Spacing** | Group parallel segments and apply perpendicular offsets to separate them by the configured spacing distance |
| 3 | **U-Turn Bridge Correction** | Correct U-turn heights that were invalidated when spacing shifted wire positions |
| 4 | **Post-Spacing U-Turn** | Rebuild final U-turn geometry after all spacing corrections are applied |
| 5 | **Node Avoidance** | Check wire paths against the node bounds map; reroute intersecting segments using Simple or Complex style |
| 6 | **Corner Processing** | Convert sharp direction-change points into Eased, Fillet, or Chamfer arcs using Bézier control points |
| 7 | **Junction Processing** | Detect segment intersections between different wires; insert `Junction` segments at crossing points |

---

## Draw Dispatch

After routing, `DrawSegments()` iterates each wire's segment array and dispatches to the appropriate draw method:

| Method | Segment Type | Output |
|---|---|---|
| `DrawLine()` | `Line` | Straight Slate line primitive |
| `DrawCorner()` | `Corner` | Bézier spline arc between two directions |
| `DrawJunction()` | `Junction` | Gap, arc, ring, or disc geometry at a crossing |
| `DrawSpline()` | `Spline` | Standard Unreal cubic spline for short-wire fallback |

Post-draw passes render:
- **Midpoint arrow** via `DrawMidpointArrow()` — uses `FPathTraversal` to find the true midpoint of the routed path
- **Flow animation** via `DrawFlowAnimation()` — dispatches to `DrawDotAnimation()` or `DrawPulseAnimation()` depending on the configured style

---

## Settings Access

Settings are accessed via `GetDefault<UGridlineBlueprintsSettings>()` and cached in the drawing policy instance as a raw `const` pointer for the duration of each draw call. Because `UDeveloperSettings` values are applied immediately on edit (no restart required), no cache invalidation is needed — each draw call fetches the latest values fresh.

---

## `FPathTraversal` Utility

A nested struct of static helpers for sampling positions and directions along a completed wire's segment array. Used by the midpoint arrow and flow animation systems to place elements at arbitrary arc-length distances along a routed (non-straight) path.

| Method | Purpose |
|---|---|
| `GetWireLength()` | Total arc length summed across all segments |
| `GetSegmentLength()` | Arc length of a single segment (accounts for Bézier curve length) |
| `GetPositionAndSegmentAtDistance()` | World position + flow direction at a given distance from either end, with segment index output |
| `SampleSegment()` | Interpolate position and tangent direction within a single segment at a given 0–1 alpha |

---

*Next: [Compatibility](Compatibility)*