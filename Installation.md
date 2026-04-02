# Installation

Gridline Blueprints is a FAB marketplace plugin. All four modules install together and can be individually toggled from Project Settings.

---

## Steps

### 1. Purchase & Download

Add Gridline Blueprints to your FAB library. In the Epic Games Launcher, open the **FAB** tab, locate the plugin, and click **Install to Engine** for your Unreal Engine version (5.6 or 5.7).

### 2. Enable the Plugin

Open your project in Unreal Engine, navigate to **Edit → Plugins**, search for **Gridline**, and enable all four plugin entries. Restart when prompted.

### 3. Configure Settings

All settings live under **Edit → Project Settings → Plugins**. Four independent categories are available:

```
Edit → Project Settings → Plugins → Gridline Wire Routing
Edit → Project Settings → Plugins → Gridline Nodes
Edit → Project Settings → Plugins → Gridline Context Menu
```

Settings are saved per-project and per-user.

### 4. Open a Blueprint

Open any Blueprint or Animation Blueprint. Orthogonal routing, fuzzy search, and alignment activate immediately. Press `F` in any graph editor to trigger node alignment on selected nodes.

---

## Settings Storage

> Settings are stored in `EditorPerProjectUserSettings`, meaning they are **per-user and per-project**. They will not affect other developers on your team unless they configure them individually. The plugin works with its defaults for any team member who hasn't configured it yet.

---

## Disabling the Plugin

To revert to Unreal's default wire rendering at any time, navigate to **Edit → Project Settings → Plugins → Gridline Wire Routing** and uncheck **Enable Plugin**. This immediately reverts all Blueprint graphs to Unreal's default cubic Bézier spline rendering. No editor restart is required.

---

*Back to [Home](Home)*