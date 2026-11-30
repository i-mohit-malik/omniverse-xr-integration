# XR USD Scene UI Integration Log
**Project:** `omni.kit.xr.samples.usd_scene_ui` into Kit App Template (`my_company.my_editor`)
**Kit SDK Version:** 110.0.0
**XR Extensions Version:** 109.0.0 (installed locally)
**Date:** 2026-06-25

---

## 1. Overview

This document covers the end-to-end process of integrating the NVIDIA Omniverse XR USD Scene UI sample extension (`omni.kit.xr.samples.usd_scene_ui`) from the `kit-xr-samples` repository into a locally running Kit App Template. It includes the motivation, approach, every issue encountered, how each was resolved, and the final unresolved state.

---

## 2. Why — Motivation

The goal of this integration is to evaluate and demonstrate XR scene UI capabilities — specifically, the ability to render `omni.ui` widgets spatially within the 3D viewport. This serves as a foundation for:

- **Stage 1 of the streaming roadmap:** Building a local data bridge that visualizes incoming sensor data as 3D-anchored UI panels inside the viewport.
- Evaluating how spatial UI (world-space widgets, camera-facing text, prim-parented overlays) can be driven programmatically without requiring a dedicated XR device.
- Understanding the `UiContainer` / `WidgetComponent` / `SpatialSource` API stack for future custom extensions.

The kit-xr-samples repository provides four ready-made examples covering the full API surface. Integrating them into the local app template is faster than writing them from scratch and provides a known-good reference baseline.

---

## 3. Starting Point

| Item | Detail |
|---|---|
| App template | `kit-app-template` at `C:\NVIDIA\Omniverse\kit\kit-app-template` |
| App `.kit` file | `source/apps/my_company.my_editor.kit` (symlinked into `_build/windows-x86_64/release/apps/`) |
| XR samples source | `C:\NVIDIA\Omniverse\kit\kit-xr-samples\source\extensions\omni.kit.xr.samples.usd_scene_ui` |
| Kit SDK | 110.0.0 |
| Installed XR extensions | 109.0.0 (local cache, no NVIDIA cloud access needed) |

The `kit-xr-samples` repository was already cloned locally. No additional cloning was required. The extension just needed to be pointed at and enabled inside the app.

---

## 4. What Was Done — Step by Step

### Step 1: Expose the Extension Folder to the App

The Kit app discovers extensions through `exts.folders`. The `kit-xr-samples` extension directory was added by editing `my_company.my_editor.kit`:

```toml
[settings.app.exts]
folders.'++' = [
    "${app}/../exts",
    "${app}/../extscache/",
    "${app}/../../../../../kit-xr-samples/source/extensions"
]
```

`${app}` resolves to the directory of the running `.kit` file, which is `_build/windows-x86_64/release/apps/`. The relative path `../../../../../kit-xr-samples/source/extensions` navigates up to `C:\NVIDIA\Omniverse\kit\kit-xr-samples\source\extensions`.

### Step 2: Enable the Extension at Runtime

Instead of adding the extension to `[dependencies]` (which triggers build-time registry validation), it was added to the runtime enable list:

```toml
[settings.app.exts]
enabled.'++' = ["omni.kit.xr.samples.usd_scene_ui"]
```

This bypasses the online extension registry lookup and loads the extension directly from the local folder discovered in Step 1.

### Step 3: Fix Legacy Dependency Names in `extension.toml`

The sample's `extension.toml` referenced extension names from the Kit 106–108 era that were renamed by Kit 109–110:

| Old Name (legacy) | New Name (installed) |
|---|---|
| `omni.kit.xr.scene_view.core` | `omni.kit.scene_view.xr` |
| `omni.kit.xr.scene_view.utils` | `omni.kit.scene_view.xr_utils` |

Updated `extension.toml` `[dependencies]` section to use the current names.

### Step 4: Fix Python Import Paths

All Python files in the sample used the old module namespace. Updated every import across four files:

```python
# Before (Kit 106–108 era):
from omni.kit.xr.scene_view.utils import UiContainer, WidgetComponent
from omni.kit.xr.scene_view.utils.spatial_source import SpatialSource, RotationSpace

# After (Kit 109–110):
from omni.kit.scene_view.xr_utils import UiContainer, WidgetComponent
from omni.kit.scene_view.xr_utils.spatial_source import SpatialSource, RotationSpace
```

### Step 5: Replace `XREditorMenuToggleItem` with `SimpleMenuToggle`

The samples used `XREditorMenuToggleItem` from `omni.kit.xr.core` to add checkable menu items. This class internally uses Kit's **action registry** (registers and dispatches via extension ID strings), which broke in Kit 110.

A drop-in replacement was written at `_menu_toggle.py` using `omni.kit.menu.utils.MenuItemDescription` with a direct `onclick_fn` callback — no action registry involved:

```python
class SimpleMenuToggle:
    def __init__(self, menu_location: str, callback: Callable[[bool], None], value: bool = False):
        ...
        self._menu_item = MenuItemDescription(
            name=item_name,
            ticked=True,
            ticked_value=value,
            onclick_fn=self._on_click,
        )
        omni.kit.menu.utils.add_menu_items(self._root_menu, self._menu_title)

    def destroy(self):
        omni.kit.menu.utils.remove_menu_items(self._root_menu, self._menu_title)
        self._root_menu = None
```

All four sample files were updated to import and use `SimpleMenuToggle`.

### Step 6: Fix Callback Signatures

`XREditorMenuToggleItem` called its callback with `(menu_path: str, should_show: bool)`. The sample callbacks were defined to match that signature. After switching to `SimpleMenuToggle`, callbacks were updated to `(should_show: bool)` only.

### Step 7: Fix `destroy()` Lifecycle in All Examples

On hot-reload, setting `self._example_menu_item = None` without calling `.destroy()` first left orphaned `SimpleMenuToggle` instances registered in the menu. When those fired, they referenced the old (now-dead) instance, causing `AttributeError: 'NoneType' object has no attribute 'ticked_value'`.

All `destroy()` methods were updated to explicitly call `.destroy()` before setting to `None`:

```python
def destroy(self):
    self._hide()
    if self._example_menu_item:
        self._example_menu_item.destroy()
    self._example_menu_item = None
```

### Step 8: Add `XRSceneView` Import and Update `UiContainer` Calls

`omni.kit.scene_view.xr_utils` version 1.0.1 (installed with Kit 109/110) changed the `UiContainer` constructor signature:

```python
# Old API (pre-1.0.1):
UiContainer(component_instance, space_stack=[...])

# New API (1.0.1+):
UiContainer(
    scene_view_type: type,        # CLASS, not instance
    initial_component=...,        # keyword arg
    space_stack=[...],
)
```

`XRSceneView` from `omni.kit.scene_view.xr` is the correct `scene_view_type` to pass:

```python
from omni.kit.scene_view.xr import XRSceneView

self._container = UiContainer(
    XRSceneView,
    initial_component=my_widget_component,
    space_stack=[...],
)
```

This import and update was applied to all three files that use `UiContainer`:
- `widget_gallery_example.py` — 6 calls
- `prim_maker_example.py` — 1 call
- `prim_transform_example.py` — 1 call

---

## 5. Issues Encountered and Resolutions

### Issue 1: Build Failure — Extension Not in Registry

**Error:**
```
Extension 'omni.kit.xr.samples.usd_scene_ui' not found in any registry
```

**Cause:** Adding the extension to `[dependencies]` in the `.kit` file causes the `precache_exts` build step to validate it against NVIDIA's online extension registry. The local sample extension doesn't exist there.

**Fix:** Moved the extension from `[dependencies]` to `settings.app.exts.enabled.'++' = [...]`. This is a runtime enable that bypasses registry validation.

---

### Issue 2: Missing Dependencies — Legacy Extension Names

**Error:**
```
omni.kit.xr.scene_view.core not found in any registry
omni.kit.xr.scene_view.utils not found in any registry
```

**Cause:** The sample's `extension.toml` used pre-Kit-109 dependency names that were renamed in the installed version.

**Fix:** Updated `extension.toml` to use `omni.kit.scene_view.xr` and `omni.kit.scene_view.xr_utils`.

---

### Issue 3: `XREditorMenuToggleItem` — Wrong Argument Count

**Error:**
```
TypeError: XREditorMenuToggleItem.__init__() got multiple values for argument 'value'
```

**Cause:** The installed v109.0.0 version of `XREditorMenuToggleItem` changed its signature. The samples were written for an older version that accepted `(ext_id, menu_path, callback, value=False)`.

**Fix:** Updated to the new positional signature `(menu_location, callback, value)` — and then replaced entirely with `SimpleMenuToggle` (see Issue 4).

---

### Issue 4: Action Registry Failure in Kit 110

**Error:**
```
Could not find action with extensionId='omni.kit.xr.core.scripts.xr_editor_menu_util.xr_editor_menu_util'
```

**Cause:** `XREditorMenuToggleItem` registers menu actions using `self.__module__` (a Python dotted module path) as the extension ID. Kit 110's action dispatch cannot resolve Python module paths as extension IDs — it expects a Kit extension ID string like `omni.some.extension-1.0.0`.

**Fix:** Replaced all uses of `XREditorMenuToggleItem` with the custom `SimpleMenuToggle` class that uses `onclick_fn` directly (no action registry).

---

### Issue 5: Orphaned Menu Items on Hot-Reload

**Error:**
```
AttributeError: 'NoneType' object has no attribute 'ticked_value'
```

**Cause:** `destroy()` set `self._example_menu_item = None` without first calling `.destroy()` on the `SimpleMenuToggle`. The menu item stayed registered and fired on the now-dead old instance when clicked.

**Fix:** Added explicit `.destroy()` call inside each example's `destroy()` method before nulling the reference.

---

### Issue 6: `UiContainer` API Change — `WidgetComponent` Not Callable

**Error:**
```
TypeError: 'WidgetComponent' object is not callable
  At: sceneview_manager.py(257): __create_scene_view_in_viewport
      ui_container.py(63): __init__
      widget_gallery_example.py(157): _show
```

**Cause:** `omni.kit.scene_view.xr_utils` v1.0.1 changed `UiContainer.__init__` to accept a **class** (`scene_view_type: type[_TSceneView]`) as its first argument instead of a component instance. Internally it calls `self.__scene_view_type(**scene_view_args)` — passing a `WidgetComponent` *instance* caused the `TypeError` because instances are not callable.

**Fix:** Updated all `UiContainer(...)` calls to pass `XRSceneView` (the class) as the first argument and moved the component instance to `initial_component=`:

```python
# Before:
UiContainer(widget_component, space_stack=[...])

# After:
UiContainer(XRSceneView, initial_component=widget_component, space_stack=[...])
```

---

### Issue 7: Precache Build Failure for Second Kit App (`my_company.my_usd_composer.kit`)

**Error:**
```
No versions of omni.kit.xr.samples.usd_scene_ui that satisfies: [enable list]
  - Available packages for omni.kit.xr.samples.usd_scene_ui version *:
    (none found)
Failed to resolve extension dependencies.
Exiting app because of dependency solver failure... (exit code 55)
```

**Context:** After creating `source/apps/my_company.my_usd_composer.kit` with the same XR integration settings as `my_company.my_editor.kit`, the `./repo.bat build` step failed during `precache_exts` for the new kit file, even though the same settings worked for the editor kit.

**Root Cause — Two compounding factors:**

1. **`${app}` resolves differently during precache.** The `.kit` file's `folders.'++' = ["${app}/../../../../../kit-xr-samples/source/extensions"]` is designed for runtime, where `${app}` = `_build/windows-x86_64/release/apps/`. Going up 5 levels from there correctly reaches `C:\NVIDIA\Omniverse\kit\`. But during precache, `kit.exe` is passed the source path (`source/apps/my_company.my_usd_composer.kit`), so `${app}` = `source/apps/`. Going up 5 levels from there lands at `C:\NVIDIA\` — missing `Omniverse\kit\` — so the kit-xr-samples folder is never found.

2. **No pre-existing version lock.** `my_company.my_editor.kit` had already generated a version lock (the `# BEGIN GENERATED PART` block). When precache regenerates an existing lock with `--/app/extensions/generateVersionLockSkipLocalExts=1`, it skips local extensions cleanly. `my_company.my_usd_composer.kit` had no lock, so the solver tried to resolve all enabled extensions from scratch — including `omni.kit.xr.samples.usd_scene_ui` — and couldn't find it.

**Fix:** Added the kit-xr-samples extension folder directly to `[repo_precache_exts]` in `repo.toml`. This adds it as an explicit `--ext-folder` command-line argument to the precache command, bypassing the `${app}`-relative path issue entirely.

```toml
# repo.toml — [repo_precache_exts] section
ext_folders = [
    "${root}/source/extensions",
    "${root}/source/apps",
    "${root}/../kit-xr-samples/source/extensions",   # <-- added
]
```

`${root}` in `repo.toml` is the kit-app-template root. `${root}/../kit-xr-samples/source/extensions` resolves to `C:\NVIDIA\Omniverse\kit\kit-xr-samples\source\extensions` — always correct regardless of precache context.

---

## 6. Final State / Unresolved

At the time of writing, all code changes described above have been applied. The extension loads without import errors or `TypeError`. However, **runtime validation of the spatial widget rendering has not been confirmed** — the app needs to be relaunched (or the extension hot-reloaded) and each example toggled via the `Examples` menu to verify:

- Widgets appear in the 3D viewport at the correct world-space positions.
- `UiContainer.root.clear()` correctly destroys the scene view when toggling off.
- The prim-parented widget (Widget Gallery example #4) correctly follows a cube prim when moved.
- The `ActionGraph No Code UI` example loads the USD scene without errors.

The `_hide()` methods call `self._container.root.clear()` — in the new `UiContainer` API, `.root` returns an `omni.ui.scene.Transform` node (not the old container type). If `.root.clear()` is not the correct teardown call for the new API, the widgets may persist after toggling off. This is the most likely remaining failure point.

---

## 7. Files Modified

| File | Change |
|---|---|
| `repo.toml` | Added `ext_folders` to `[repo_precache_exts]` to include kit-xr-samples path for precache build step |
| `source/apps/my_company.my_editor.kit` | Added XR samples ext folder path; enabled extension via `settings.app.exts` |
| `source/apps/my_company.my_usd_composer.kit` | Same XR integration as editor kit |
| `omni.kit.xr.samples.usd_scene_ui/config/extension.toml` | Updated dependency names to Kit 109/110 equivalents |
| `usd_scene_ui/_menu_toggle.py` | **New file** — `SimpleMenuToggle` replacing broken `XREditorMenuToggleItem` |
| `usd_scene_ui/widget_gallery_example.py` | Updated imports; replaced menu toggle class; fixed callback sig; updated 6 `UiContainer` calls; added `XRSceneView` import |
| `usd_scene_ui/prim_maker_example.py` | Updated imports; replaced menu toggle; fixed callback sig; updated 1 `UiContainer` call; added `XRSceneView` import |
| `usd_scene_ui/prim_transform_example.py` | Updated imports; replaced menu toggle; fixed callback sig; updated 1 `UiContainer` call; added `XRSceneView` import |
| `usd_scene_ui/actiongraph_no_code_ui_example.py` | Updated imports; replaced menu toggle; fixed callback sig; fixed `destroy()` |
| `usd_scene_ui/extension.py` | Fixed `on_shutdown()` to call `destroy()` on all examples before nulling references |

---

## 8. Key API Reference (Kit 110 / xr_utils 1.0.1)

```python
# Correct import paths:
from omni.kit.scene_view.xr import XRSceneView
from omni.kit.scene_view.xr_utils import UiContainer, WidgetComponent
from omni.kit.scene_view.xr_utils.spatial_source import SpatialSource, RotationSpace

# UiContainer constructor:
UiContainer(
    scene_view_type=XRSceneView,        # required: the SceneView class
    initial_component=widget_component, # optional: first ManipulatorComponent
    space_stack=[...],                  # optional: list of SpatialSource
    scene_view_args={},                 # optional: kwargs forwarded to XRSceneView()
    attach_mode=SceneViewAttachMode.ATTACH_TO_MAIN_VIEWPORT,  # default
)

# SpatialSource factory methods:
SpatialSource.new_translation_source(Gf.Vec3d(x, y, z))
SpatialSource.new_rotation_source(Gf.Vec3d(pitch, yaw, roll))
SpatialSource.new_look_at_camera_source()
SpatialSource.new_prim_path_source("/path/to/prim")
```
