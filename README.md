# Omniverse XR Integration

Getting NVIDIA's XR scene-UI samples (`omni.kit.xr.samples.usd_scene_ui`) to load in a Kit SDK 110 application built from the Kit App Template, and a record of every problem met on the way.

The samples were released for Kit 106. The app here runs Kit SDK 110.0.0 with the XR extensions at 109.0.0, and between those versions NVIDIA renamed extensions, moved Python modules and changed constructor signatures. The samples therefore do not load unmodified. This repository holds the changes that make them load, and the investigation log.

Part of a set of three repositories:

| Repository | Content |
|---|---|
| [omniverse-kit-extensions](https://github.com/i-mohit-malik/omniverse-kit-extensions) | Kit extensions I created |
| **omniverse-xr-integration** (this one) | XR samples on Kit 110, with the full problem log |
| [omniverse-web-streaming](https://github.com/i-mohit-malik/omniverse-web-streaming) | Streaming a Kit USD viewer to a browser |

## Why

The goal was spatial UI: `omni.ui` widgets rendered at 3D positions in the viewport, as a base for showing live sensor data as panels anchored to equipment in a digital twin. The XR samples cover that API surface (`UiContainer`, `WidgetComponent`, `SpatialSource`) and work without a headset.

## What is in this repository

Only my own files and changes. NVIDIA's repositories are not copied here; you clone them yourself and apply the patches.

| Path | Content |
|---|---|
| [`XR_INTEGRATION_LOG.md`](XR_INTEGRATION_LOG.md) | The full log: approach, eight integration steps, seven errors with cause and fix, the unresolved state, and an API reference for Kit 110 / `xr_utils` 1.0.1 |
| [`apps/`](apps) | The two `.kit` application files (editor and USD Composer) with the XR sample folder and runtime enable list |
| [`patches/kit-app-template/`](patches/kit-app-template) | Registers the two apps and adds the samples folder to the precache step |
| [`patches/kit-xr-samples/0001-…`](patches/kit-xr-samples) | The port of the sample to Kit 110: renamed dependencies, new import paths, a replacement menu toggle, fixed teardown, new `UiContainer` calls |
| [`patches/kit-xr-samples/0002-…`](patches/kit-xr-samples) | Follow-up experiment that gives the prim-maker widget an explicit transform |

## Problems found and fixed

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | Build fails: extension not in any registry | A local extension listed under `[dependencies]` is validated against the online registry | Enable it at runtime through `settings.app.exts.enabled` |
| 2 | `omni.kit.xr.scene_view.core` / `.utils` not found | Extensions were renamed after Kit 108 | Use `omni.kit.scene_view.xr` and `omni.kit.scene_view.xr_utils` |
| 3 | `XREditorMenuToggleItem` got multiple values for `value` | Constructor signature changed in 109 | Superseded by fix 4 |
| 4 | Could not find action with a Python module path as extension ID | The toggle registers actions under `__module__`, which Kit 110 cannot resolve | Wrote `SimpleMenuToggle`, a replacement that calls back directly |
| 5 | `'NoneType' object has no attribute 'ticked_value'` after hot reload | Menu items were dropped without being destroyed | Call `.destroy()` before clearing the reference |
| 6 | `'WidgetComponent' object is not callable` | `UiContainer` now takes the scene-view class first, not a component instance | Pass `XRSceneView` and move the component to `initial_component=` |
| 7 | Second app fails precache with a dependency solver error | `${app}` resolves to a different folder during precache, and the new app had no version lock | Add the samples folder to `[repo_precache_exts]` in `repo.toml` |

Details, error text and code for each are in the [log](XR_INTEGRATION_LOG.md).

## Status

The sample extension loads without import or type errors. Rendering of the spatial widgets has **not** been confirmed at runtime: each example still has to be toggled from the Examples menu and checked. The most likely remaining fault is teardown, because `UiContainer.root.clear()` may not be the right call in the new API. Section 6 of the log lists what is left to verify.

## Reproducing

The two NVIDIA repositories must sit side by side, because the app files and `repo.toml` reach the samples through a relative path.

```
work/
├── kit-app-template/      NVIDIA-Omniverse/kit-app-template
└── kit-xr-samples/        NVIDIA-Omniverse/kit-xr-samples (release 106.0.2, commit fa0dfb6)
```

1. Clone both repositories into one folder.
2. In `kit-xr-samples`, apply the two patches in order with `git apply`.
3. Copy `apps/*.kit` into `kit-app-template/source/apps/`.
4. In `kit-app-template`, apply `patches/kit-app-template/0001-…`. It was made against commit `2204ecb`; if it does not apply cleanly, make the three small edits by hand (they are listed in section 7 of the log).
5. Build and launch:

   ```
   .\repo.bat build
   .\repo.bat launch -n my_company.my_editor.kit
   ```

`my_company.my_usd_composer.kit` depends on `my_company.my_usd_composer_setup_extension` from [omniverse-kit-extensions](https://github.com/i-mohit-malik/omniverse-kit-extensions). Copy that extension into `source/extensions/` before building the Composer app.

## Licence note

See [NOTICE.md](NOTICE.md). The patches and app files contain portions of NVIDIA's code and stay under NVIDIA's licence terms.
