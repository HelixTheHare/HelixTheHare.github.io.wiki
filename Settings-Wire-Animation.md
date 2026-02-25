# Settings — Wire Animation

Flow animation draws moving indicators along wires to visualize the direction of data or execution flow. Useful when reviewing logic, presenting graphs to others, or creating documentation material.

> **Location:** Edit → Project Settings → Plugins → Gridline Blueprints → **Wire Animation**

---

## Show Flow Animation

| | |
|---|---|
| **Type** | `bool` |
| **Default** | `false` |

Master toggle for wire flow animation. When disabled, all other animation settings have no effect and no additional per-frame rendering occurs.

> **Performance note:** Enabling flow animation forces a redraw on every tick for all animated wires. See [Animated Wire Types](#animated-wire-types) for how to limit which wires animate.

---

## Animation Style

| | |
|---|---|
| **Type** | `EFlowAnimationStyle` (enum) |
| **Default** | `Dot` |
| **Condition** | Requires *Show Flow Animation* to be on |

The visual style of each animated element moving along the wire.

| Value | Description |
|---|---|
| `Dot` | Small circular indicators that travel along the wire at a fixed size. Clean and subtle. *(Default)* |
| `Pulse` | An expanding brightness wave that propagates along the wire. More dramatic and visible. Pulse length is 60% of the Animation Spacing value. |

---

## Animated Wire Types

| | |
|---|---|
| **Type** | `EFlowAnimationWireTypes` (enum) |
| **Default** | `ExecutionOnly` |
| **Condition** | Requires *Show Flow Animation* to be on |

Controls which wires display flow animation. Limiting animation to fewer wires significantly reduces per-frame rendering overhead in large graphs.

| Value | Description |
|---|---|
| `ExecutionOnly` | Animation only on white execution (flow-of-control) wires. *(Default)* |
| `DataWiresOnly` | Animation only on colored data-carrying wires (int, float, bool, object references, etc.). |
| `AllWires` | Animation on every wire regardless of type. |
| `SelectedOnly` | Animation only on wires connected to the currently selected node(s). Recommended for large graphs — greatly reduces rendering overhead. |

---

## Animation Spacing

| | |
|---|---|
| **Type** | `int32` |
| **Default** | `64` |
| **Range** | 16 – 256 |
| **Condition** | Requires *Show Flow Animation* to be on |

Pixel distance between animated elements along the wire. For the **Dot** style, this is the gap between consecutive dots. For the **Pulse** style, this is the distance between pulse peaks (the pulse body length is 60% of this value).

| Value | Effect |
|---|---|
| `16` | Very dense — many dots/pulses packed close together |
| `64` | Default — a few visible elements per wire *(Default)* |
| `128` | Sparse — widely spaced, slower apparent density |
| `256` | Maximum — very few elements on any given wire at once |

---

## Animation Speed

| | |
|---|---|
| **Type** | `int32` |
| **Default** | `192` |
| **Range** | 32 – 512 |
| **Condition** | Requires *Show Flow Animation* to be on |

Speed of animated elements in **pixels per second**. Higher values make the flow appear faster.

| Value | Feel |
|---|---|
| `32` | Very slow drift |
| `192` | Moderate, readable flow *(Default)* |
| `384` | Fast, energetic movement |
| `512` | Maximum — rapid flow |

---

## Animation Size

| | |
|---|---|
| **Type** | `float` |
| **Default** | `0.2` |
| **Range** | 0.1 – 1.0 |
| **Condition** | Requires *Show Flow Animation* to be on |

Size of animated elements expressed as a fraction of the wire's thickness. A value of `1.0` makes the dots or pulse the same width as the wire itself. `0.2` (the default) produces compact indicators that don't visually dominate the wire.

---

## Pulse Brightness

| | |
|---|---|
| **Type** | `float` |
| **Default** | `1.5` |
| **Range** | 0.5 – 3.0 |
| **Condition** | Requires *Show Flow Animation* to be on **and** *Animation Style* = `Pulse` |

A brightness multiplier applied to the wire color at the peak of each pulse. Values above `1.0` produce a glow effect. Values below `1.0` produce a dimming pulse (inverse effect).

| Value | Effect |
|---|---|
| `0.5` | Subtle dim pulse — wire darkens at each wave |
| `1.0` | No brightness change — pulse is visible only by shape |
| `1.5` | Gentle glow *(Default)* |
| `3.0` | Intense glow — bright flash at each pulse peak |

---

## Visual Comparison

![Flow-Animation](https://github.com/user-attachments/assets/9d88e741-9d6c-468e-97f3-b6a8e9fe082a)

---

*Next: [Architecture](Architecture)*
