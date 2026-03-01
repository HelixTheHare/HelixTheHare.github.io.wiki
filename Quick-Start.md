# Quick Start Guide

Get up and running with the most impactful settings in under two minutes. This guide assumes you have already [installed and enabled](Installation) the plugin.

---

## Step 1 — Open a Blueprint

Open any Blueprint asset. Wires will immediately route orthogonally using the default settings:

- **Routing Bias:** Destination
- **Pin Length:** 28 px
- **Corner Style:** Eased
- **Wire Spacing:** Enabled at 16 px
- **Node Avoidance:** Enabled, Complex style

---

## Step 2 — Choose Your Routing Bias

In **Project Settings → Gridline Blueprints → Routing**, set **Wire Routing Bias**:

| Option | Bend Location | Best For |
|--------|--------------|----------|
| `Destination` | Near the input pin | Left-to-right flow graphs (default) |
| `Source` | Near the output pin | Graphs with many fan-out connections |

---

## Step 3 — Adjust Corner Style

Under **Appearance → Corner Style**, pick the look you prefer:

| Style | Description |
|-------|-------------|
| `Eased` | Smooth Bézier arc — polished, default |
| `Fillet` | Precise quarter-circle arc |
| `Chamfer` | Sharp diagonal cut — industrial look |

Increase **Corner Size** (0–32 px) to control how large the curve radius is. A value of `0` produces sharp 90° bends.

---

## Step 4 — Try Wire Spacing

Wire Spacing is enabled by default at **16 px**. If you have many parallel wires:

- Increase to **20–24 px** so each wire is clearly distinguishable.
- Decrease toward **8 px** for denser graphs where you want wires closer together.

---

## Step 5 — Enable Flow Animation (Optional)

Flow animation is **disabled by default**. To turn it on:

1. Go to **Project Settings → Gridline Blueprints → Flow Animation**.
2. Check **Enable Flow Animation**.
3. Choose **Animation Style**: `Dot` (lightweight) or `Pulse` (glowing wave).
4. Set **Animated Wire Types** to control which wires animate — start with `Execution Wires Only` for minimal overhead.

---

## Step 6 — Place Your First Named Reroute

Named Reroutes eliminate long wires that span large graph areas:

1. Right-click any **Reroute node** in your Blueprint.
2. Select **Convert to Named Reroute**.
3. Give the Declaration a descriptive name in the node's properties.
4. Right-click anywhere in the graph and search for that name under the **Named Reroutes** category.
5. Place a **Usage node** — it re-emits the Declaration's value with no wire connecting them.

See the [Named Reroutes](Named-Reroutes) page for the full feature reference.