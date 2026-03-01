# Compatibility

Supported graph types, engine versions, platforms, and third-party plugin interoperability.

---

## Graph Types

| Graph Type | Status | Notes |
|------------|--------|-------|
| Blueprint Event Graph | ✅ Supported | Full orthogonal routing and all features. |
| Blueprint Function Graph | ✅ Supported | Full orthogonal routing and all features. |
| Blueprint Macro Graph | ✅ Supported | Full orthogonal routing and all features. |
| Animation Blueprint (AnimGraph) | ✅ Supported | Can be toggled independently via **Enable for Animation Graphs**. |
| Material Graph | ❌ Not Supported | Uses `UMaterialGraphSchema` — the plugin's factory returns `nullptr` for this schema. |
| Niagara Graph | ❌ Not Supported | Uses a Niagara-specific schema — unaffected by this plugin. |
| PCG Graph | ❌ Not Supported | Uses a PCG-specific schema — unaffected by this plugin. |
| Control Rig Graph | ❌ Not Supported | Uses its own schema — unaffected by this plugin. |

The connection factory explicitly checks for `UEdGraphSchema_K2` and `UAnimationGraphSchema` and returns `nullptr` for all other schema types, ensuring complete isolation from unsupported editors.

---

## Engine Versions

| Version | Status | Notes |
|---------|--------|-------|
| UE 5.7 | ✅ Fully Supported | Full feature set including Slice Line API integration. |
| UE 5.6 | ✅ Supported | Full feature set. Slice Line conditional block is compiled out. |
| UE 5.5 and below | ❌ Not Supported | Not tested or distributed for these versions. |

### UE 5.7-Specific Features

The following behaviour is exclusive to UE 5.7 and is activated automatically via `#if ENGINE_MINOR_VERSION >= 7`:

- **Slice Line integration** — wires that intersect the slice line are registered in `ConnectionsIntersectingSliceLine` and rendered with Unreal's built-in de-emphasis alpha.

---

## Platforms

The plugin's `PlatformAllowList` in `GridlineBlueprints.uplugin` specifies editor-only platforms:

| Platform | Status |
|----------|--------|
| Windows 64-bit | ✅ Supported |
| macOS | ✅ Supported |
| Linux | ✅ Supported |
| Packaged / Shipped Build (any platform) | ✅ Excluded by design — zero footprint |

Because the module type is `UncookedOnly`, the plugin is **never compiled into a packaged build** regardless of target platform. There is no runtime component and no runtime performance cost.

---

## Third-Party Plugin Compatibility

### Blueprint Assist

**Status: Mostly Compatible**

Blueprint Assist and Gridline Blueprints operate at **different layers** of the editor graph system:

- **Blueprint Assist** operates at the *node layout layer* — it repositions and aligns nodes within the graph canvas.
- **Gridline Blueprints** operates at the *wire rendering layer* — it draws the connections between pins.

These systems do not share any code or conflict at the API level. Both can be used productively together.

**Known behaviour:** After Blueprint Assist reformats a graph (repositioning nodes), wire spacing may appear slightly misaligned until the graph re-renders. This resolves itself on the next draw pass — typically the next time you interact with the graph. There are no known hard conflicts or crashes.

### Standard Reroute Nodes

**Status: Fully Compatible**

Standard Reroute (Knot) nodes work exactly as expected with all orthogonal routing features including wire spacing, node avoidance, and hidden reroute rendering.

### Other Editor Plugins

Plugins that operate on node layout, Blueprint compilation, or Blueprint graph tooling are generally compatible because Gridline Blueprints only hooks into the **pin connection drawing factory** (`FGraphPanelPinConnectionFactory`) and the **node widget factory** (`FGraphPanelNodeFactory`). These are additive registration points that do not replace or interfere with other plugins using the same extension mechanisms, provided no other plugin registers a conflicting factory for the same schema types.

### Runtime Blueprint Plugins

Any plugin that affects Blueprint *runtime* behavior (execution, variable binding, networking, etc.) is completely unaffected. Gridline Blueprints has no runtime component.