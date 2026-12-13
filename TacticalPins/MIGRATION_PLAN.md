# TacticalPins SPT 5.0 Migration Plan

## Inspected environment

- The requested SPT installation is `F:\SPT-5.0-BE`. It has
  `BepInEx\interop` and `BepInEx\core` assemblies, and its log reports IL2CPP
  on .NET 10.0.12.
- TacticalPins is a standalone .NET 10 / SPT 5.0 IL2CPP plugin. It has no
  runtime dependency on another mod, browser, or external UI framework.

## Migration steps

1. **Create a focused TacticalPins project.** Target `net10.0`, default
   `SptPath` to `F:\SPT-5.0-BE`, and reference only the required SPT 5.0
   assemblies from `BepInEx\core` and `BepInEx\interop`, with runtime
   assemblies marked non-copy-local.
2. **Implement target discovery.** Scan active world-positioned quest
   objectives, quest items, and the player's eligible extracts. Keep unrelated
   features and browser/UI frameworks out of the mod.
3. **Migrate plugin initialization to IL2CPP.** Use BepInEx's IL2CPP
   `BasePlugin.Load()` entry point. Drive marker updates from Unity's
   `Application.onBeforeRender` callback and register the native HUD component
   through IL2CPP interop.
4. **Build native world and screen markers.** Raise extraction markers above
   their scanned points and render colored vertical beams; keep quest
   objectives at their scanned heights. Draw compact pins and bracketed
   distances with Unity's native `OnGUI` path using the active camera's
   viewport projection. Clamp and distribute off-screen indicators, avoid
   overlapping labels, limit quest markers, and include eligible extracts.
5. **Add configurable controls.** Bind one keyboard shortcut through the
   IL2CPP-compatible BepInEx configuration API. Configure marker duration,
   screen-icon range, size, opacity, colors, and optional screen icons and
   world beams. A double press temporarily reveals target names.
6. **Document and verify.** Document installation, the default/configurable
   key, supported target types, and limitations. Build against the installed
   SPT 5.0 assemblies, check warnings and output packaging, and run
   `git diff --check` where the work is version-controlled. In-game behavior
   still requires a raid test.

## Workspace decision

The project builds against the user's SPT 5.0 installation and packages the
plugin in the standard `BepInEx\plugins\TacticalPins` layout. Attribution for
the adapted quest-target scanning logic is documented in the README.
