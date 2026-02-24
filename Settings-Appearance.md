# Settings — Appearance

Controls the visual presentation of individual wires — thickness, corner size, and the style used to render direction changes.

> **Location:** Edit → Project Settings → Plugins → Gridline Blueprints → **Appearance**

---

## Wire Thickness

| | |
|---|---|
| **Type** | `float` |
| **Default** | `1.0` |
| **Range** | 0.5 – 5.0 |

A multiplier applied to the base wire thickness used by Unreal Engine's graph renderer. The base thickness varies by wire type (execution wires are naturally thicker than data wires), so this multiplier scales all types proportionally.

| Value | Effect |
|---|---|
| `0.5` | Half thickness — subtle, fine wires |
| `1.0` | Default engine thickness *(Default)* |
| `2.0` | Double thickness — bold, easy to trace |
| `5.0` | Maximum — very thick, high-contrast |

---

## Corner Size

| | |
|---|---|
| **Type** | `int32` |
| **Default** | `8` |
| **Range** | 0 – 32 |

The radius in pixels of the curved arc drawn where a wire changes direction. This controls how much the corner is "rounded off."

- **`0`** — Sharp 90° corners with no curve
- **`8`** — Subtle rounding *(Default)*
- **`32`** — Large, pronounced curves

> **Constraint:** Corner Size is automatically clamped to never exceed [Pin Length](Settings-Routing#pin-length). If Pin Length is 28 and you set Corner Size to 32, it will be reduced to 28. To use larger corners, increase Pin Length first.

---

## Corner Style

| | |
|---|---|
| **Type** | `ECornerStyle` (enum) |
| **Default** | `Smooth` |
| **Condition** | Only visible when *Corner Size* > 0 |

The geometric style used to render the corner curve. All three styles use the same Corner Size radius.

| Value | Description |
|---|---|
| `Smooth` | Standard cubic Bézier arc. A gentle, organic-feeling curve. Closest to the default spline aesthetic. *(Default)* |
| `Circular` | A geometrically precise quarter-circle arc. Produces a crisp, technical, schematic-diagram feel. |
| `Chamfer` | Cuts a straight diagonal line across the corner rather than curving. A sharp angled miter — industrial and clean. |

---

## Visual Comparison

```
Smooth          Circular        Chamfer (size 10)
   ╭──           ╭──              ╱──
   │             │               ╱
   │             │              │
```

*Chamfer style ignores the curve radius and instead cuts a diagonal equal to the Corner Size.*

---

*Next: [Wire Spacing](Settings-Wire-Spacing)*
