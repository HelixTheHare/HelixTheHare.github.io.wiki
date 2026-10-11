# Compatibility

Gridline Blueprints is an **Editor-only plugin**. It does not affect packaged game builds and has zero runtime overhead in shipped products.

> Gridline Blueprints is an **Editor Module** only, it is never compiled into packaged builds. Your game's runtime performance is completely unaffected.

---

## Graph Support

| Graph Type | Supported |
|-----------|-----------|
| Blueprint event graphs | ✓ |
| Animation Blueprint graphs | ✓ |
| Material Blueprint graphs | ✓ |

All three Gridline modules (Wire Routing, Node Alignment, Context Menu) work in both Blueprint and Animation Blueprint editors.

---

## Engine Versions

| Version | Status |
|---------|--------|
| Unreal Engine 5.6 | ✓ |
| Unreal Engine 5.7 | ✓ |
| Unreal Engine 5.8 | ✓ |


---

## Platforms

| Platform | Status |
|----------|--------|
| Windows | ✓ |
| macOS | ✓ |
| Linux | ✓ |

---

## Plugin Compatibility

### Blueprint Assist

Gridline Blueprints is designed to co-exist with the **Blueprint Assist** plugin. The two plugins use separate extension points, Gridline hooks the pin connection factory for wire rendering and uses its own keybind command for alignment, while Blueprint Assist operates through its own systems. There are no known conflicts.

If you experience unexpected behavior with both enabled, try toggling each plugin's features to identify the interaction.

---

## Future Graph Editor Support

Currently, Gridline Blueprints targets Blueprint and Animation Blueprint graph editors. The architecture is designed with extensibility in mind, the `IsEnabledForCurrentGraph` check in the drawing policy could be extended for other graph types (Material, Sound, etc.) in future updates.

---

*Back to [Home](Home)*