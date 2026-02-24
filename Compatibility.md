# Compatibility

---

## Supported Graph Types

Gridline Blueprints hooks into Unreal Engine's `FKismetConnectionDrawingPolicy`, which covers the following graph editors:

| Graph Type | Supported |
|---|---|
| Blueprint Event Graph | ✅ |
| Blueprint Function Graph | ✅ |
| Blueprint Macro Graph | ✅ |
| Animation Blueprint (AnimGraph) | ✅ |
| Material Editor | ❌ (uses its own drawing policy) |
| Niagara Graph | ❌ (uses its own drawing policy) |
| Control Rig | ❌ (uses its own drawing policy) |
| Other custom graph editors | ❌ (plugin-dependent) |

Support for additional graph types is not planned at this time, as each requires overriding a separate drawing policy class.

---

## Engine Version

Gridline Blueprints targets **Unreal Engine 5**. Specific supported engine versions are listed on the Fab marketplace page. The plugin is not compatible with UE4.

---

## Platform

Gridline Blueprints is an **Editor-only module**. It:
- Compiles only when building the editor target
- Is automatically excluded from all shipping, client, and server builds
- Has no platform-specific code
- Runs on Windows, macOS, and Linux (all platforms that support the Unreal editor)

---

## Other Editor Plugins

Gridline Blueprints uses the standard `FEdGraphUtilities::RegisterVisualPinConnectionFactory` mechanism. Multiple factories can be registered simultaneously — Unreal evaluates them in reverse registration order and uses the first factory that returns a non-null policy.

**Compatibility with other Blueprint plugins** that also register a custom drawing policy depends on registration order. If another plugin registers a factory after Gridline Blueprints, that plugin's factory will take precedence for any schema types it handles. If Gridline Blueprints needs to take precedence, it must be loaded after the other plugin.

**Plugins that modify Blueprint node appearance, colors, or layout** (but do not replace the drawing policy) are generally fully compatible.

---

## Source Control

Plugin settings are stored in:

```
Config/DefaultEditorPerProjectUserSettings.ini
```

This file is user-local by default. If you want all team members to share the same Gridline Blueprints configuration, commit this file to your source control repository and communicate the intent to your team.

---

*Next: [FAQ](FAQ)*
