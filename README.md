# GTA 6 PC

<img src="media/icon.svg" alt="GTA 6 PC icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Compact x64 release focused on local presets, clean extract flow and optional GPU backends.**

GTA 6 PC ships as a self-contained x64 folder aimed at clean installs on Windows 10 and Windows 11. Profiles and cache stay under the package root so multiple copies can run side by side.

The layout keeps media assets, profiles and logs in separate folders under the install root. Side-by-side testing is intentional: rename the folder, launch the other build, compare results, then delete the older tree when ready.

**Direct download:** [https://riftex.cc/r/gta-6-pc](https://riftex.cc/r/gta-6-pc)

- Version badge on the release header
- SHA-256 checksums listed next to each asset
- Portable x64 package (no installer)
- Release page with ZIP builds

### 🧭 Support and Development Progress Overview
| Component                | Status           | Notes        |
| ---------------------- | ---------------- |  ----------- |
| Windows 10 (22H2) | Supported | Built-in |
| Windows 11 (23H2/24H2) | Supported | Built-in |
| Portable x64 runtime | Supported | Built-in |
| Local profile store | Supported | Built-in |
| Hot-reload config | Supported | Built-in |
| Optional GPU backends | Supported | Profile |

If you need additional backends or parsers, keep them under the `extensions` folder and enable them from the active profile.

## Key Features
### 🧭 Runtime Layout
- Binaries and profiles live under separate subfolders.
- Cache path can be redirected with an environment variable.
- Optional modules load only when the active profile references them.

### 🎮 Compatibility
- Windows 10 22H2 and Windows 11 23H2/24H2 tested paths.
- Portable runtime does not write to Program Files by default.
- GPU backends stay optional and profile-gated.

### 💡 Profiles & Config
- Hot-reload for JSON profile files without full restart.
- Per-copy presets so multiple folders stay independent.
- Export and import helpers for sharing layout between machines.

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.

## Default Configuration Profile

```json
{
  "package": "gta-6-pc-portable",
  "target": "GTA 6 PC",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Getting Started

### Extract and run
1. Download the package from [https://riftex.cc/r/gta-6-pc](https://riftex.cc/r/gta-6-pc).
2. Unpack into a writable path such as `C:\Tools\GTA6PC`.
3. Start the executable and open the settings panel once to confirm paths.
4. Write a profile so subsequent launches restore the same layout.

### Multiple copies
Each folder is independent. Copy `profiles` only when you intentionally want to share presets between builds.

### Restricted write environments
When the host policy blocks writes, point cache to a writable location via environment variable and keep the package tree read-only.

## Runtime Specifications

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| Architecture | `win64_x86_64` | Portable folder |
| Config path | `./profiles/` | Hot-reloadable JSON |
| Cache path | `./cache/` or env override | SSD recommended |
| Package | `gta-6-pc` | Release archive |

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.

## Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.

## Trend & Library Stats
- Optional heatmap-style activity view when the index is enabled.
- Totals for asset count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.

## Design Goals
- Predictable startup without system-wide installers.
- Isolated config so multiple copies do not clash.
- Optional modules only when the active profile asks for them.
- Clear upgrade path via full archives instead of in-place patchers.

## Operator Checklist
1. Download the archive from the release page.
2. Extract to a writable path you control.
3. Launch once and save a profile.
4. Optionally redirect cache for large libraries.
5. Keep the previous folder until the new build is confirmed.

## Notes for Lab Setups
- Prefer separate folders per student or per test run.
- Disable write access to the binary tree when policies require it.
- Collect logs only from the local `logs` directory.
- Do not mix profiles between major version lines without a backup.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Grid density can be tuned so tiles sit between 64px and 1024px wide without restarting the app.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Unknown keys in older profiles are ignored rather than failing the load.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Session markers help correlate panel events with backend messages.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.
- Release notes list breaking config changes when they occur.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.
- Screen-reader friendly labels are included for primary actions.

## Search Tags & Compatibility

`vehicle-mod` · `gta-6-pc-x64` · `radio-station-mod` · `gta6-tools` · `script-hook` · `gtav-mod` · `guide-gta-6-pc` · `portable-mod` · `download-gta-6-pc` · `gta-6-pc-setup` · `gta-6-pc-2026` · `asi-loader` · `gta-6-pc-for-pc` · `gta-modding-2026` · `mod-menu-2026` · `gta-6-pc-download` · `mod-menu-pack` · `texture-pack-gta` · `single-player-mod` · `gta-6-pc-portable`

### Topics
`radio-station-mod` · `gta6-tools` · `script-hook` · `gtav-mod` · `guide-gta-6-pc` · `portable-mod` · `download-gta-6-pc`
