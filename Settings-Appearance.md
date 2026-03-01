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
| **Default** | `Eased` |
| **Condition** | Only visible when *Corner Size* > 0 |

The geometric style used to render the corner curve. All three styles use the same Corner Size radius.

| Value | Description |
|---|---|
| `Eased` | Standard cubic Bézier arc. A gentle, organic-feeling curve. Closest to the default spline aesthetic. *(Default)* |
| `Fillet` | A geometrically precise quarter-circle arc. Produces a crisp, technical, schematic-diagram feel. |
| `Chamfer` | Cuts a straight diagonal line across the corner rather than curving. A sharp angled miter — industrial and clean. |

---

## Tight Turn Threshold

| | |
|---|---|
| **Type** | `float` |
| **Default** | `2.0` |
| **Range** | 2-16 |
| **Condition** | Only visible when *Corner Size* > 0 |

A multiplier that determines when a vertical segment is considered too short for normal corner rendering. If a vertical segment's length is less than **Corner Size × this value**, the entire segment — both corners included — is replaced with the style set in **Short Vertical Style** instead.

For example, with a Corner Size of 8 and a threshold of 2.0, any vertical segment shorter than 16 px is treated as a tight turn.

| Value | Effect |
|---|---|
| `2.0` | Triggers on segments shorter than Corner Size × 2 *(Default)* |
| `4.0` | More aggressive — catches longer vertical segments |
| `16.0` | Maximum — nearly all short vertical segments are replaced |

> **Why this exists:** When a vertical segment is very short, both corners compete for the same space and overlap. Rather than rendering corrupt or clipped geometry, Gridline Blueprints replaces the segment entirely with a cleaner alternative.

---

## Short Vertical Style
| | |
|---|---|
| **Type** | `ETightTurnStyle` (enum) |
| **Default** | `Spline` |
| **Condition** | Only visible when *Corner Size* > 0 |

The rendering style used when a vertical segment falls below the **Short Vertical Threshold**.

- **`Spline`** — Replaces the tight turn with a smooth cubic Bézier spline between the two horizontal stubs. Blends naturally with the rest of the wire. *(Default)*
- **`Straight`** — Replaces the tight turn with a single direct diagonal line between the two horizontal stubs. Clean and minimal; more angular in appearance.

---

## Visual Comparison

![Corner-Style](https://github.com/user-attachments/assets/91880813-7641-4ece-b5ae-49660ce4d0c8)

---

*Next: [Wire Spacing](Settings-Wire-Spacing)*