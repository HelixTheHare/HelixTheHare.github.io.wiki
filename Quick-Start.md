# Quick Start

After installation, Gridline Blueprints is active immediately. Open any Blueprint and your wires will already use orthogonal routing with the default settings.

---

## Accessing Settings

**1.** Navigate to **Edit → Project Settings**

**2.** Under the **Plugins** category in the left panel, click **Gridline Blueprints**

**3.** All settings take effect **immediately** — no editor restart or graph refresh is needed

> **Tip:** You can also reach settings via **Edit → Editor Preferences → Plugins → Gridline Blueprints** if you prefer user-local settings that don't affect the project config file.

---

## Recommended First Steps

If you're new to the plugin, here's a suggested order for exploring settings:

| Step | Setting | Why |
|---|---|---|
| 1 | [Bend Position](Settings-Routing#bend-position-wirepathbias) | Sets the overall wire layout style — try both Source and Destination |
| 2 | [Corner Size + Style](Settings-Appearance#corner-size--style) | Smooth corners or sharp? Set your preference here |
| 3 | [Wire Spacing](Settings-Wire-Spacing) | Keep enabled — prevents wire overlap in most graphs |
| 4 | [Junction Style](Settings-Junctions#junction-style) | Pick the crossing indicator that reads best to you |
| 5 | [Node Avoidance Style](Settings-Node-Avoidance#avoidance-style) | Try Complex first; switch to Simple if you see odd paths |

---

## Disabling for a Specific Graph Type

If you want to use Gridline Blueprints in AnimGraph only but keep default routing in Blueprint event graphs (or vice versa), use the **Enable for Blueprint Graphs** and **Enable for Animation Graphs** toggle in [General Settings](Settings-General).

To disable the plugin entirely without uninstalling it, use the **Enable Plugin** master toggle.

---

## Default Configuration At a Glance

| Setting | Default |
|---|---|
| Routing Style | Orthogonal (gridline) |
| Bend Position | Destination |
| Pin Length | 28 px |
| Spline Threshold | 40 px |
| Wire Thickness | 1.0× |
| Corner Size | 8 px |
| Corner Style | Smooth |
| Wire Spacing | Enabled, 16 px |
| Node Avoidance | Enabled, Complex, 16 px padding |
| Junctions | Enabled, Jump style, 12 px |
| Hide Reroute Nodes | Disabled |
| Flow Animation | Disabled |

---

*Next: [Settings Reference — General](Settings-General)*
