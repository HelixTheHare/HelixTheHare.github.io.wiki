<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Settings — Routing</h1>
<p>Controls how wire paths are calculated — where bends occur, how far pin stubs extend, and how short wires are handled when orthogonal routing would produce an awkward result.</p>
<blockquote>
<p><strong>Location:</strong> Edit → Project Settings → Plugins → Gridline Blueprints → <strong>Routing</strong></p>
</blockquote>
<hr>
<h2>Bend Position (<code>WirePathBias</code>)</h2>

  |  
-- | --
Type | EWirePathBias (enum)
Default | Destination
Determines where the wire's vertical segment is anchored. This is the most visually impactful routing setting. |  
Value | Behavior
--- | ---
Source | The horizontal stub extends from the output pin. The vertical drop happens near the source node, followed by a long horizontal run to the destination. Produces a left-heavy wire shape.
Destination | The long horizontal run travels toward the input pin first. The vertical drop happens near the destination node. Produces more balanced, symmetric layouts. (Default)
Which should I use? |  
Destination works well for most graphs. Source can be preferable when your output nodes have many connections fanning out — it keeps the divergence point close to the source. |  


<hr>
<p><em>Next: <a href="https://claude.ai/chat/Settings-Appearance">Appearance Settings</a></em></p></body></html><!--EndFragment-->
</body>
</html># Settings — Routing
Controls how wire paths are calculated — where bends occur, how far pin stubs extend, and how short wires are handled when orthogonal routing would produce an awkward result.
> **Location:** Edit → Project Settings → Plugins → Gridline Blueprints → **Routing**
---
## Bend Position (`WirePathBias`)
| | |
|---|---|
| **Type** | `EWirePathBias` (enum) |
| **Default** | `Destination` |
Determines where the wire's vertical segment is anchored. This is the most visually impactful routing setting.
| Value | Behavior |
|---|---|
| `Source` | The horizontal stub extends from the **output pin**. The vertical drop happens near the source node, followed by a long horizontal run to the destination. Produces a left-heavy wire shape. |
| `Destination` | The long horizontal run travels toward the **input pin** first. The vertical drop happens near the destination node. Produces more balanced, symmetric layouts. *(Default)* |
**Which should I use?**
`Destination` works well for most graphs. `Source` can be preferable when your output nodes have many connections fanning out — it keeps the divergence point close to the source.
## Visual Comparison
![Wire-Bias](https://github.com/user-attachments/assets/3f63c986-17ea-4bff-a46d-bcbe5cbf3852)
---
## Pin Length
| | |
|---|---|
| **Type** | `int32` |
| **Default** | `28` |
| **Range** | 14 – 64 |
Length in pixels of the horizontal stub that extends from the anchor pin (as set by Bend Position) before the wire makes its first turn. Increasing this value creates more visual separation between the pin and the corner, reducing visual crowding around densely-connected nodes.
> **Note:** Corner Size is clamped to never exceed Pin Length. Increasing Pin Length also allows larger Corner Sizes.
---
## Short Wire Threshold
| | |
|---|---|
| **Type** | `int32` |
| **Default** | `40` |
| **Range** | 0 – 500 |
When the straight-line distance between two connected pins is shorter than this value (in pixels), the wire uses the **Short Wire Style** instead of orthogonal gridline routing. Short connections at right-angles can look awkward with hard corners, so this fallback produces a more natural result.

Set to **`0`** to always use orthogonal routing regardless of wire length.
---
## Short Wire Style
| | |
|---|---|
| **Type** | `EShortWireStyle` (enum) |
| **Default** | `Spline` |
| **Condition** | Only applies when *Short Wire Threshold* > 0 |
The routing style used for wires that fall below Short Wire Threshold.
| Value | Behavior |
|---|---|
| `Spline` | Uses a standard Bézier spline between the two pins — the same curved style as Unreal's default wire renderer. Produces a natural, smooth look for tight connections. *(Default)* |
| `Straight` | Draws a single direct line between the output and input pins. Minimal and precise; best suited for adjacent nodes where there is no visual ambiguity. |
---
## Short Wire Pin Length
| | |
|---|---|
| **Type** | `int32` |
| **Default** | `14` |
| **Range** | 0 – 64 |
| **Condition** | Only applies when *Short Wire Threshold* > 0 |
The pin stub length used when the Short Wire fallback is active. Typically set shorter than the main Pin Length since short wires need less visual breathing room.
---
*Next: [[Appearance Settings](https://claude.ai/chat/Settings-Appearance)](Settings-Appearance)*