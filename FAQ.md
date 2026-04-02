# FAQ

---

### Does this plugin affect my packaged game performance?

No. Gridline Blueprints is an Editor-only plugin. It is never compiled into packaged builds. All modules are declared with `Editor` loading phase and will not appear in a shipping or development game build. Your runtime performance is completely unaffected.

---

### Can I use Gridline alongside Blueprint Assist?

Yes. Gridline Blueprints is designed to co-exist with Blueprint Assist. The two plugins use separate extension points — Gridline hooks the pin connection factory for wire rendering and uses its own keybind command for alignment, while Blueprint Assist operates through its own systems. There are no known conflicts. If you experience unexpected behavior with both enabled, try toggling each plugin's features to identify the interaction.

---

### Will my settings affect other developers on my team?

No. All settings use `EditorPerProjectUserSettings`, which stores values in a local `Saved/` directory that is typically excluded from source control. Each developer configures their own preferences independently. The plugin will work with its default settings for any team member who hasn't configured it yet.

---

### How do I revert to Unreal's default wire rendering?

Navigate to **Edit → Project Settings → Plugins → Gridline Wire Routing** and uncheck **Enable Plugin**. This immediately reverts all Blueprint graphs to Unreal's default cubic Bézier spline rendering. You do not need to restart the editor. Alternatively, you can disable specific features (node avoidance, corners, junctions, etc.) while keeping orthogonal routing active.

---

### Why does fuzzy search patch the keyword database rather than hooking the search UI?

Unreal's Blueprint context menu search operates directly on the `Keywords` field of each `UBlueprintNodeSpawner`. Hooking the search UI would require either modifying engine source or re-implementing the entire search pipeline. By pre-enriching keywords at startup, Gridline Fuzzy Search integrates with Unreal's existing search at zero per-keystroke cost — the engine's standard substring matching does the rest.

---

### Can I disable individual wire routing phases?

Yes. Wire Spacing, Node Avoidance, Junctions, and Flow Animation each have their own enable toggle. Corners can be disabled by setting Corner Size to 0. The U-turn system is always active when the plugin is enabled (it handles backward connections). Each phase operates independently — you can mix and match configurations freely.

---

### What happens to my Named Reroute nodes if I disable the plugin?

When you disable the plugin, you'll be prompted to convert all Named Reroute nodes into standard Reroute nodes. If you choose not to convert them, they will disappear while the plugin is disabled. As long as the Blueprint isn't saved during this time, the Named Reroute nodes will reappear once the plugin is re-enabled.

---

### Does node alignment work on partially selected graphs?

Yes. Pressing the Alignment Keybind (`F` by default) expands your selection through all connected execution and data pins before aligning — it effectively selects the full connected graph from your selection and processes it. The Selected-Only Keybind (`G`) aligns only the nodes you have explicitly selected, without expanding. This is useful for fine-tuning a portion of a larger graph without disturbing other nodes.

---

### Are there plans to support other graph editors (Material, Sound, etc.)?

Currently Gridline Blueprints targets Blueprint and Animation Blueprint graph editors. The architecture is designed with extensibility in mind — the `IsEnabledForCurrentGraph` check in the drawing policy could be extended for other graph types in future updates. Follow the FAB listing for update notes.

---

*Back to [Home](Home)*