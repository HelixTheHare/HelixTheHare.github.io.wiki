# Installation

This page covers how to install and enable Gridline Blueprints in your Unreal Engine project.

---

## Step 1 — Acquire the Plugin

Purchase and download Gridline Blueprints from **Fab** via the Epic Games Launcher. Once purchased, the plugin will appear in your Fab Library inside the launcher.

---

## Step 2 — Install to Engine or Project

**Option A — Engine Install (Recommended)**

In the Epic Games Launcher, open your Fab Library, locate Gridline Blueprints, and click **Install to Engine**. Select your target engine version (5.6 or 5.7).

**Option B — Project-Local Install**

Copy the `GridlineBlueprints` folder directly into your project's `Plugins/` directory. This makes the plugin available only to that project and keeps it under source control alongside your project files.

---

## Step 3 — Enable the Plugin

1. Open your project in the Unreal Editor.
2. Go to **Edit → Plugins**.
3. Search for **Gridline Blueprints** under the Blueprint category.
4. Check the **Enable** checkbox.

> **Note:** The editor will prompt you to restart. Save your work and click **Restart Now**.

---

## Step 4 — Verify the Plugin is Active

After the restart, open any Blueprint. Wires should now route orthogonally with right-angle bends. If they still appear as curved splines, check the following:

- Confirm **Enable Plugin** is checked in **Edit → Project Settings → Plugins → Gridline Blueprints**.
- Ensure you installed the plugin version that matches your engine (5.6 vs 5.7).
- Try a full editor restart if you only toggled the setting without restarting.

See the [FAQ](FAQ) for additional troubleshooting.

---

## Step 5 — Configure Settings

All plugin settings are located at:

```
Edit → Project Settings → Plugins → Gridline Blueprints
```

Settings are stored in `EditorPerProjectUserSettings` and are saved per-user. They are **not** committed to source control by default, so each team member can configure their own preferences independently.

See the [Features](Features) page for a full reference of every available setting.