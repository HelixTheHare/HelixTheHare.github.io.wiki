# Named Reroutes

The **Named Reroutes** module extends Unreal's built-in Named Reroute nodes to work cleanly within the orthogonal routing system, with hidden node rendering and seamless visual bridging.

---

## Named Reroute Bridging

When a Named Reroute Declaration and its Usage counterpart are both present in the graph, the drawing policy collects bridge information (input and output positions, connection parameters, layer IDs) per reroute node and draws a seamless wire across the gap — suppressing the node widget entirely while retaining full interactivity on hover. The named label is displayed **inline along the bridge wire**.

> **Implementation note:** `UK2Node_NamedRerouteDeclaration` nodes and their Usage counterparts are both detected. The bridge system stores per-node input/output position data accumulated during the initial `DrawConnection` pass, then resolved during the final segment draw.

---

## Flipped Reroute Detection

Part of the Wire Routing system. Reroute nodes placed between a forward and backward connection produce a geometric flip. The drawing policy maintains a `FlippedRerouteNodes` set to track which reroutes involve a directional reversal, and passes this into the `FWirePhaseContext` so the U-turn phase can correctly resolve clearance direction for bridged wires.

---

## Disabling the Plugin

When you disable the Gridline plugin, you'll be prompted to convert all Named Reroute nodes into standard Reroute nodes. If you choose not to convert them, they will disappear while the plugin is disabled. As long as the Blueprint isn't saved during this time, the Named Reroute nodes will reappear once the plugin is re-enabled.

---

*Back to [Home](Home)*
