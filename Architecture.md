# Architecture

A technical overview of how Gridline Blueprints integrates with the Unreal Editor graph system and how the wire routing pipeline is structured internally.

---

## Module Structure

The plugin is a single module: `GridlineBlueprints`, type `UncookedOnly`, loading phase `Default`.

| Class / Struct | Role |
|----------------|------|
| `FGridlineBlueprintsModule` | Top-level `IModuleInterface`. Registers the connection factory and node factory on startup; unregisters on shutdown. Also registers and unregisters Named Reroute context menu extensions via `UToolMenus`. |
| `FGridlineBlueprintsConnectionDrawingPolicyFactory` | `FGraphPanelPinConnectionFactory` subclass. Intercepts schema queries and returns the custom drawing policy for K2 and AnimGraph schemas; returns `nullptr` for all others. |
| `FGridlineBlueprintsConnectionDrawingPolicy` | `FKismetConnectionDrawingPolicy` subclass. Collects wire data each frame, runs the routing pipeline, and dispatches segment draw calls. |
| `UGridlineBlueprintsSettings` | `UDeveloperSettings` subclass. Config class stored in `EditorPerProjectUserSettings`. All phase behaviour is driven by this object. |
| `IWireRoutingPhase` | Abstract interface. Each routing stage is an independent implementation that receives and mutates the shared `TArray<FWireData>`. |
| `UK2Node_NamedRerouteDeclaration` | `UK2Node` subclass. The named reroute source node with `Name`, `NodeColor`, and `VariableGuid` properties. |
| `UK2Node_NamedRerouteUsage` | `UK2Node` subclass. The named reroute consumer node. Holds a pointer and GUID reference to its Declaration. |
| `FNamedRerouteNodeFactory` | `FGraphPanelNodeFactory` subclass. Returns custom Slate widgets (`SGraphNodeNamedRerouteDeclaration`, `SGraphNodeNamedRerouteUsage`) for named reroute nodes. |

---

## Wire Routing Pipeline

Each frame, `Draw()` calls the parent `FKismetConnectionDrawingPolicy::Draw()` to enumerate all pin connections. Each connection calls back to `DrawConnection()`. Short wires (below `ShortWireThreshold`) are handled immediately inline. All other wires are deferred into `PendingWires`. After enumeration, `ProcessAllWires()` runs the following phase sequence:

| # | Phase | Class | Responsibility |
|---|-------|-------|----------------|
| 1 | **Basic Path** | (inline) | Generates the initial 3-segment orthogonal path (H–V–H) for each wire based on routing bias and pin length. |
| 2 | **U-Turn Resolution** | `FUTurnResolutionPhase` | Detects wires whose vertical segment intersects the source or destination node bounds and rebuilds them as 5-segment U-turn paths. |
| 3 | **Wire Spacing** | `FWireSpacingPhase` | Groups overlapping parallel segments via union-find, sorts each group by source position, and applies progressive lateral offsets. |
| 4 | **U-Turn Bridge Correction** | `FUTurnBridgeCorrectionPhase` | Verifies that the horizontal bridge segment of each U-turn does not clip through the source or destination node after spacing has been applied. |
| 5 | **Post-Spacing U-Turn** | `FPostSpacingUTurnPhase` | Re-evaluates straight wires that were pushed by spacing into U-turn territory, converts them, and spaces any newly-created U-turns among themselves. |
| 6 | **Node Avoidance** | `FNodeAvoidancePhase` | Up to 5 avoidance passes per wire. Detects segment/obstacle intersections using axis-aligned line tests, then either shifts segments (Simple) or inserts detour geometry (Complex). |
| 7 | **Wire Spacing (2nd pass)** | `FWireSpacingPhase` | Re-spaces wires after node avoidance has potentially introduced new overlaps. |
| 8 | **U-Turn Bridge Correction (2nd pass)** | `FUTurnBridgeCorrectionPhase` | Re-validates U-turn bridge clearances after the second spacing pass. |
| 9 | **Corner Processing** | `FCornerProcessingPhase` | Replaces straight-line segment junctions with Bézier/fillet/chamfer arcs. Detects short vertical segments and replaces them with splines or straight diagonals per `TightTurnStyle`. |
| 10 | **Junction Processing** | `FJunctionPhase` | Detects horizontal/vertical wire crossings via spatial bucketing and inserts `FWireSegment::Junction` markers at intersection points on the horizontal wire. |

---

## Wire Data Model

Each connection is represented by `FWireData`, which flows through the pipeline and accumulates mutations from each phase:

```cpp
struct FWireData {
    int32             LayerId;
    FVector2f         Start, End;
    FConnectionParams Params;
    TArray<FWireSegment> Segments;  // mutated by each phase

    bool bIsUTurn;
    bool bWasNodeAvoided;
    bool bIsExecWire;
    bool bIsForcedNodeAvoided;
};
```

Each `FWireSegment` carries a type tag that determines how it is drawn:

```cpp
enum class EWireSegmentType : uint8 {
    Line,       // straight segment — drawn as a zero-tangent spline
    Corner,     // Bézier/fillet arc — drawn as a spline with tangents
    Junction,   // crossing indicator — dispatched to DrawJunction()
    Spline,     // tight-turn spline — drawn with full cubic tangents
};
```

After all phases complete, the segment array is consumed by the draw helpers:
- `DrawLine()` — uses `FSlateDrawElement::MakeDrawSpaceSpline` with zero tangents
- `DrawCorner()` — uses `FSlateDrawElement::MakeDrawSpaceSpline` with computed tangents
- `DrawSpline()` — uses `FSlateDrawElement::MakeDrawSpaceSpline` with cubic tangents
- `DrawJunction()` — renders Break (gap), Jump (arc), Ring (circle outline), or Disc (filled circle) depending on settings

---

## Phase Context

All phases receive a `FPhaseContext` struct that bundles read-only access to settings, the current zoom factor, and the pre-collected node bounds map:

```cpp
struct FPhaseContext {
    const UGridlineBlueprintsSettings*     Settings;
    float                                  ZoomFactor;
    const TMap<UEdGraphNode*, FSlateRect>& NodeBoundsMap;
};
```

Node bounds are collected once per frame at the start of `Draw()` by iterating `ArrangedChildren`. All pixel offsets in settings are multiplied by `ZoomFactor` before use so that behaviour is consistent across zoom levels.

---

## Hover and Spline Overlap Detection

The custom drawing policy overrides hover detection for both straight segments (`CheckLineSegmentHover`) and curved segments (`CheckCurvedSegmentHover`). These methods sample closest points against `LocalMousePosition` and update `SplineOverlapResult` — the standard Unreal mechanism for wire hover state — so that click-to-select and pin hover highlighting work correctly on orthogonal wires.

---

## FPathTraversal — Wire Sampling Utility

`FPathTraversal` is an inner struct that provides distance-based sampling of the wire's segment array. It is used by both the midpoint arrow and the flow animation system:

| Method | Purpose |
|--------|---------|
| `GetWireLength()` | Returns total arc length by summing all segment lengths. |
| `GetSegmentLength()` | Returns the length of a single segment (straight distance for lines; arc-sampled for curves). |
| `SampleSegment()` | Returns position and direction at a given alpha within a segment. |
| `GetPositionAndSegmentAtDistance()` | Traverses the segment array and returns the position and direction at a specific cumulative distance, supporting both forward and reverse traversal. |

---

## UE 5.7 Slice Line Support

The plugin includes conditional compilation blocks for the slice-line API introduced in UE 5.7:

```cpp
#if ENGINE_MAJOR_VERSION == 5 && ENGINE_MINOR_VERSION >= 7
```

When the slice line is active, any wire whose segments intersect it is registered in `ConnectionsIntersectingSliceLine`. This triggers Unreal's built-in de-emphasis alpha multiplier when drawing those wires. Intersection testing covers `Line`, `Corner`, and `Spline` segment types. On UE 5.6, this block is compiled out entirely.

---

## Named Reroute Hidden Structural Pin

The `UK2Node_NamedRerouteUsage` node maintains a hidden structural input pin (`StructuralInputPin`) that is linked to the Declaration's output pin. This pin:

- Is marked `bNotConnectable = true` so it is invisible and non-interactive in the editor
- Exists solely so the graph system can infer the wire's type by traversing the pin connection
- Is explicitly broken in `ExpandNode()` before compilation so it never appears in the intermediate graph