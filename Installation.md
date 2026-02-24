# Installation

---

## From Fab Marketplace

**1. Purchase and download**
After purchasing Gridline Blueprints on Fab, it will appear in your Epic Games Library under the **Vault** section.

**2. Add to your project**
Click **"Add to Project"** next to the plugin entry in your Library. Select your target project and the engine version you're using.

**3. Enable the plugin**
Inside your project, navigate to **Edit → Plugins**, search for **Gridline Blueprints**, and ensure the checkbox is enabled.

**4. Restart the editor**
When prompted, restart the editor. The plugin activates automatically on startup — no additional configuration is required.

---

## Manual Installation

**1. Copy the plugin folder**
Copy the `GridlineBlueprints/` directory into your project's `Plugins/` folder. Create the `Plugins/` directory at your project root if it doesn't already exist.

```
YourProject/
  Plugins/
    GridlineBlueprints/       ← place it here
      GridlineBlueprints.uplugin
      Source/
        ...
```

**2. Regenerate project files**
Right-click your `.uproject` file and select **"Generate Visual Studio project files"** (Windows) or the equivalent for your IDE.

**3. Build and launch**
Open the solution and build. The plugin will compile automatically as part of the editor build.

**4. Enable if needed**
If the plugin isn't active after launching, go to **Edit → Plugins → Gridline Blueprints** and enable it there.

---

## Notes

> **Editor-Only Module**
> Gridline Blueprints is an Editor-only module. It does not add any runtime overhead, is stripped automatically from shipping builds, and will never affect your packaged game's performance or behavior.

> **Settings Location**
> Plugin settings are stored per-project in `Config/DefaultEditorPerProjectUserSettings.ini`. They are user-local by default and will not affect teammates' setups unless that file is committed to source control.

---

*Next: [Quick Start](Quick-Start)*
