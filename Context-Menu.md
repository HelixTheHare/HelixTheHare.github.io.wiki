# Context Menu

The **Context Menu** module upgrades the Blueprint node context menu with fuzzy search, category auto-expansion, resizable dimensions, and a recent-node cycling system. Each feature is a self-contained module that activates on engine init and responds to settings changes at runtime.

> Context menu features use `FSlateApplication::OnFocusChanging` to detect when the context menu window opens. A recursive widget walk locates the `SGraphActionMenu` inside the menu window, giving each feature a stable reference for the duration of the menu's lifetime.

---

## Fuzzy Search

Rather than replacing Unreal's built-in search, Fuzzy Search *pre-enriches* the keyword field of every `UBlueprintNodeSpawner` in the action database. This means the standard search pipeline picks up the generated terms automatically, with zero runtime overhead per keystroke.

### Keyword Generation

For each spawner, the system tokenizes the display name into lowercase alpha-numeric words and generates:

- **Spaceless concatenation** — e.g. `GetPlayerController` → `getplayercontroller`
- **Acronym** — e.g. `GetPlayerController` → `gpc`
- **Adjacent transpositions** — all single character swap variants
- **Single deletions** — all variants with one character removed (tolerates mistyped letters)

### Batch Processing

Patching is done in **batches of 200 spawners per tick** via a core ticker delegate, preventing any frame-rate impact at startup. New spawners registered via `FBlueprintActionDatabase::OnEntryUpdated` are patched immediately. When Fuzzy Search is disabled at runtime, all original keyword values are restored from a shared cache.

---

## Settings

### Search Features

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Enable Fuzzy Search** | `bool` | `true` | Enriches all Blueprint node spawner keywords with spaceless concatenations, acronyms, transposition variants, and deletion variants. Enables searching `gpc` to find `Get Player Controller`. |
| **Enable Auto-Expand Categories** | `bool` | `false` | Automatically expands all top-level categories when the context menu first opens, so the full action list is immediately visible without requiring extra clicks. |

### Menu Appearance

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Enable Menu Resize** | `bool` | `false` | Allows the Blueprint context menu width and height to be configured. When disabled, the menu uses Unreal's default dimensions. |
| **Menu Width** | `int32` [100–4000] | `400` | Width of the context menu in pixels. Automatically snapped to the nearest 10-pixel increment. Only shown when *Enable Menu Resize* is active. |
| **Menu Height** | `int32` [100–4000] | `400` | Height of the context menu in pixels. Automatically snapped to the nearest 10-pixel increment. Only shown when *Enable Menu Resize* is active. |

### Recent Nodes

The Recent Nodes feature listens to `UEdGraph::OnGraphChanged` across all open Blueprints and records node titles as they're placed. While the context menu is open, the Cycle Key inserts the most recent entry into the search field, cycling through the history with each press.

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| **Enable Recent Nodes** | `bool` | `false` | Tracks recently placed node names and displays a "Recently Used" section at the top of the context menu. |
| **Cycle Key** | `FKey` | `F1` | Key pressed while the context menu is open to cycle forward through recently placed nodes. Hold Shift to cycle backward. |
| **Cycle Key (Reverse)** | `FKey` | `F2` | Dedicated key for cycling backward through recent nodes, as an alternative to Shift + Cycle Key. Both work simultaneously. |
| **Max Recent Nodes** | `int32` [1–50] | `20` | Maximum number of node names retained in the recent history. Oldest entry is dropped when full. Duplicates are de-duplicated and moved to the front. |

---

## How Fuzzy Search Works Internally

> Unreal's Blueprint context menu search operates directly on the `Keywords` field of each `UBlueprintNodeSpawner`. Hooking the search UI would require either modifying engine source or re-implementing the entire search pipeline. By pre-enriching keywords at startup, Gridline Fuzzy Search integrates with Unreal's existing search at zero per-keystroke cost — the engine's standard substring matching does the rest.

---

*Back to [Home](Home)*