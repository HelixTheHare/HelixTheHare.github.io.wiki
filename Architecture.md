# Architecture

Gridline Blueprints is structured as four independent Unreal Engine modules, each with a focused responsibility. Modules communicate only through shared interfaces and Unreal's settings infrastructure.

> No engine source modification is required. Gridline Blueprints hooks into Unreal using only public extension APIs: `FEdGraphUtilities::RegisterVisualPinConnectionFactory`, `FSlateApplication::OnFocusChanging`, `FBlueprintActionDatabase::OnEntryUpdated`, and `UDeveloperSettings`. This makes the plugin forward-compatible with future engine updates.

---

## Modules

### GridlineWireRouting
**Type:** Editor Module

Owns the `FGridlineBlueprintConnectionDrawingPolicy` and its factory. Registers the policy via `FEdGraphUtilities::RegisterVisualPinConnectionFactory` on startup. Manages all six wire phases as `IWireRoutingPhase` instances stored on the drawing policy object. Settings live in `UGridlineWireRoutingSettings`.

---

### GridlineNodes
**Type:** Editor Module

Owns `FGridlineBlueprintNodeProcessingPolicy` and the keybind registration. The policy stores a list of `INodeLayoutPhase` instances (currently `FNodeAlignmentPhase`). Layout is triggered by a custom graph editor command handler. Settings live in `UGridlineNodesSettings`.

---

### GridlineContextMenu
**Type:** Editor Module

Manages a list of `IGridlineFeature` instances, each activated by its own `IsEnabled` predicate read from `UGridlineContextMenuSettings`. Features are registered in `FGridlineContextMenuModule::InitializeContextMenuFeatures` and respond to live settings changes via `FOnGridlineContextMenuSettingsChanged`.

---

### GridlineBlueprints (Root)
**Type:** Plugin Descriptor

The `.uplugin` descriptor that declares all sub-modules, author metadata, version information, and marketplace categorization. Contains no runtime code — all functionality lives in the child modules.

---

## Interfaces

### IWireRoutingPhase

Pure virtual interface with a single `Execute(TArray<FWireData>&, const FWirePhaseContext&)` method. Each concrete phase (`UTurnResolution`, `WireSpacing`, `NodeAvoidance`, `CornerProcessing`, `JunctionPhase`) implements this interface and operates exclusively on the `FWireData` array.

### INodeLayoutPhase

Pure virtual interface with a single `Execute(FNodePhaseContext&)` method. The `FNodePhaseContext` carries the selected node set, anchor node, grid size, graph panel reference, and claimed-cell tracking. The processing policy iterates all phases in sequence per graph.

---

*Back to [Home](Home)*